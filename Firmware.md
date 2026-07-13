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
`RAW_GPS`, `ANALOG`, and `ALTITUDE`.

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
- `GET /api/msp/telemetry` returns attitude, GPS, analog battery, and altitude.
- `POST /api/msp/reboot-bootloader` sends `MSP_REBOOT` with the bootloader
  selector so the board drops into DFU mode for flashing.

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
