# Firmware

The Firmware tab (`/firmware`) flashes flight controllers across all four
stacks. It detects a connected Betaflight or INAV board over the MultiWii
Serial Protocol (MSP), reads its firmware and telemetry, browses the
Betaflight, INAV, ArduPilot, and PX4 catalogs, and flashes each: Betaflight
and INAV over USB DFU, ArduPilot and PX4 over the autopilot's serial
bootloader.

## MSP protocol

`src/lib/msp.ts` frames and parses MSP, the request/response protocol
Betaflight and INAV speak over serial. It supports both wire versions:

- **MSP v1**: `$M` plus a direction byte, an 8-bit size, an 8-bit command, the
  payload, and an XOR checksum over the size, command, and payload.
- **MSP v2**: `$X` plus a direction byte, a flag, a 16-bit little-endian
  command, a 16-bit little-endian size, the payload, and a `crc8_dvb_s2`
  checksum over the flag through the last payload byte.

`MspParser.feed()` takes arbitrary byte chunks, reassembles frames that span
chunk boundaries, resynchronizes past noise or a bad checksum, and surfaces
both response (`>`) and error (`!`) frames. Decoders cover the identity and
telemetry commands: `FC_VARIANT`, `FC_VERSION`, `API_VERSION`, `ATTITUDE`,
`RAW_GPS`, `ANALOG`, `ALTITUDE`, and `STATUS` (whose flight-mode flags carry the
arm bit).

## Flight controller link

`src/lib/server/msp.ts` opens the board's serial link and runs MSP as a
request/response client. MSP has no sequence numbers, so requests run one at a
time through a queue, each resolving on the matching response or an error
frame, and an idle timer closes the link so a plugged-and-forgotten board does
not hold the port. The link is opt-in through `MSP_SERIAL_PATH` (with
`MSP_BAUD`, default 115200) so it never collides with the MAVLink autopilot
serial; unset, the FC panel shows as not configured.

- `GET /api/msp/status` reports whether a link is configured.
- `GET /api/msp/detect` returns the firmware (Betaflight, INAV, Cleanflight, or
  Unknown from the `FC_VARIANT` code), the version, and the MSP API version.
- `GET /api/msp/telemetry` returns attitude, GPS, analog battery, altitude, and
  arm status; a sensor the board lacks (GPS on a bench board) reads back null
  instead of failing the whole poll.
- `POST /api/msp/reboot-bootloader` sends `MSP_REBOOT` with the bootloader
  selector so the board drops into DFU mode for flashing.

## Dashboard on an MSP board

When the station connects to a Betaflight or INAV board with no MAVLink
autopilot, the layout poll detects the board and drives the dashboard from MSP
telemetry: autopilot model, board type, attitude, heading, GPS position and
satellites, altitude, battery, and arm state feed the same stores the MAVLink
path uses. A board with no battery sensor reports 0 V, which shows as no reading
rather than an empty-battery 0%.

The parameters page shows a note in place of the table because Betaflight and
INAV expose their settings over MSP and the Configurator CLI, not the MAVLink
parameter protocol. The dashboard's takeoff, land, and mission-run buttons speak
MAVLink and apply to ArduPilot and PX4; the takeoff/land control offers takeoff
whenever the vehicle is disarmed or in standby and landing only once it is armed.

## INAV missions

INAV, unlike Betaflight, flies autonomous waypoint missions, and the mission
uploads over MSP rather than MAVLink. `uploadMissionMsp` in
`src/lib/server/msp.ts` converts a plan into INAV waypoints and sends each as an
`MSP_SET_WP` (209) frame the board acknowledges before the next: a packed 21-byte
struct of waypoint number, action, latitude and longitude (degrees times 1e7),
altitude (cm), three parameters, and a flag that is `0xA5` on the final
waypoint. `inavActionForType` in `src/lib/msp.ts` maps each stored command to an
INAV action (`NAV_WAYPOINT`/`NAV_SPLINE_WAYPOINT` to WAYPOINT, `NAV_RETURN_TO_LAUNCH`
to RTH, `NAV_LAND` to LAND, loiters to POSHOLD); takeoff, servo, and condition
commands have no INAV waypoint and are skipped. `MSP_WP_GETINFO` (20) reports the
board's waypoint capacity so an oversized mission is refused, and a best-effort
`MSP_WP_MISSION_SAVE` (19) persists the uploaded mission to onboard storage.

The mission planner's **Save & Load Mission** routes to `POST /api/msp/load_mission`
when an INAV board is connected and to the MAVLink upload otherwise. INAV holds
the uploaded mission in RAM and flies it once the vehicle is armed and in NAV WP
mode.

## Companion guidance (Betaflight)

Betaflight has no onboard waypoint navigation; its own GPS autonomy is GPS Rescue
(return to home). To fly a plan on a Betaflight craft the station runs the
navigation loop itself and steers the board over MSP RC override, using
Betaflight as the inner-loop stabilizer. `src/lib/msp-guidance.ts` holds the pure
control law: `computeGuidance` drives the GPS velocity vector toward the next
waypoint and expresses the error as body-frame lean, mapped to roll, pitch, and
yaw stick microseconds, while throttle stays centered so a Betaflight altitude
hold governs height; `buildRcFrame` assembles the AETR channel frame with the arm
aux channel.

`src/lib/server/msp-guidance.ts` runs the loop at 10 Hz next to the MSP link:
each cycle it reads position with `readNavState`, computes the sticks, and sends
them with `MSP_SET_RAW_RC` (200). Two conditions release the override, which
hands the craft to Betaflight's own RX failsafe rather than flying it blind: a
deadman heartbeat the browser must refresh each second, and a GPS fix lost for
more than three seconds. The routes are `POST /api/msp/guidance_start` (waypoints
and optional gains), `guidance_stop`, `guidance_heartbeat`, and
`GET /api/msp/guidance_status`.

`BetaflightGuidance.svelte` drives it from the mission planner: it appears only
for a connected Betaflight board, gates start behind a bench-test acknowledgment,
streams the heartbeat while running, shows the active waypoint and range, and
carries a prominent stop. Guidance takes over an already-airborne craft that is
armed and in Angle plus Altitude Hold; the transmitter stays the kill switch, and
the channel directions in the config are defaulted to the common Betaflight AETR
setup and must be bench-tested per airframe. INAV is the alternative when onboard
navigation is preferred: same hardware, waypoint-capable firmware, missions
uploaded over MSP.

## Firmware catalogs

`src/lib/server/firmware.ts` proxies the upstream catalogs, cached for ten
minutes so browsing the tab does not hammer them:

- **Betaflight**: targets and releases from `build.betaflight.com`. Betaflight
  builds firmware in the cloud, so `betaflightBuildHex` posts a build request
  for the chosen release and target, polls the build, and downloads the hex
  when it is ready (an identical build is cached upstream and returns in
  seconds).
- **INAV**: releases from the GitHub releases API, each carrying the list of
  per-target hex assets (`inav_<version>_<target>.hex`). Picking a release and
  target resolves the direct asset URL, downloads it, and flashes it in place.
- **ArduPilot**: the `manifest.json.gz` firmware index, reduced to the latest
  stable `.apj` per board for each flyable vehicle type.
- **PX4**: recent GitHub releases, each with its per-board `.px4` images.

## DFU flashing (Betaflight, INAV)

STM32-based Betaflight and INAV boards flash over USB DFU. `flashHex` writes
the Intel HEX to a temp file, lifts it to a raw image with
`objcopy -I ihex -O binary`, and writes it with
`dfu-util -a 0 -d 0483:df11 -s 0x08000000:leave`, the STM32 ROM-bootloader
USB id and the chip's flash base, leaving DFU so the board boots the new
firmware. Both tools ship in the production image (`Dockerfile.prod`). The
board must be in DFU mode first, by the tab's reboot-to-bootloader action or
its boot pad, and connected to the host running the server.

## Serial-bootloader flashing (ArduPilot, PX4)

ArduPilot `.apj` and PX4 `.px4` files are one container: a JSON document whose
image field is the zlib-compressed, base64-encoded firmware and whose
`board_id` names the board it was built for (`src/lib/server/apj.ts`).
`src/lib/server/px-uploader.ts` speaks the PX4/ArduPilot serial bootloader
protocol, the same one Mission Planner and QGroundControl use: it syncs,
reads the board id and flash size, refuses a mismatched image, erases,
programs in 252-byte chunks, verifies the whole-flash CRC32, and reboots.
`flashAutopilot` asks a live MAVLink autopilot to reboot into its bootloader
(`PREFLIGHT_REBOOT_SHUTDOWN` with the bootloader parameter), releases the
MAVLink link for the upload, and reconnects afterward, so the flash runs over
the same serial device the station normally talks MAVLink on.

The tab flashes from five sources: an INAV target, a Betaflight cloud build,
an ArduPilot board, a PX4 board, or any Intel HEX file. Each confirms before
writing and streams the tool output to a flash log.
