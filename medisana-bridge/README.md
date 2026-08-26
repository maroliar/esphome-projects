# Medisana BW360 Connect → ESPHome BLE Bridge

A dedicated ESP32 acting as a BLE client for a **Medisana BW360 Connect** blood
pressure monitor, publishing readings straight to Home Assistant as native
ESPHome entities.

## The problem

I tried two existing community integrations to read the device through Home
Assistant. The first one was unstable connecting through a BLE proxy (it didn't
use the reconnection library recommended for that scenario). I switched to a
second one, which used the right approach, but had its own bugs in the code —
I fixed all three and got the correct data showing up in Home Assistant at
least once.

Even so, it wasn't reliable: the ESP32 I had set up as a "dedicated" Bluetooth
proxy was, in practice, shared with other devices in the house, and Home
Assistant's Bluetooth manager sometimes wouldn't even pick that proxy to
attempt the connection. Since the device is only connectable for a very short
window, that radio contention alone was enough to miss the reading. The fix was
a genuinely dedicated ESP32, running the whole BLE connection locally — with no
shared manager in the loop.

## The protocol

The device exposes the standard BLE *Blood Pressure* service (`0x1810`/`0x2A35`)
and *Battery* service (`0x180F`/`0x2A19`). On connect, it dumps up to ~25 stored
measurements in a burst before disconnecting on its own. The payload follows the
standard GATT format, but systolic/diastolic/pulse can be read as plain
little-endian `uint16` values without decoding the full IEEE-11073 SFLOAT (this
device's exponent is always 0).

<details>
<summary>Full byte layout</summary>

| Bytes | Field |
|---|---|
| 1-2 | systolic (`data[2]*256 + data[1]`, mmHg) |
| 3-4 | diastolic (`data[4]*256 + data[3]`, mmHg) |
| 7-12 | timestamp (year/month/day/hour/minute) |
| 14-15 | pulse (`data[15]*256 + data[14]`, bpm) |
| 16 | user id (0 = User 1, 1 = User 2, confirmed empirically) |

</details>

## Two problems that only showed up testing against the real device

- **Sensors flashed the right value, then reverted to "unavailable".** ESPHome's
  `ble_client` component forces every one of its sensors to NaN on each
  disconnect — and this device disconnects after every measurement, by design.
  Fixed by parsing in an `internal` (hidden) sensor and mirroring the real value
  into `template` sensors, which don't get reset.
- **Battery never showed up.** Even with `notify` enabled, the battery
  characteristic never sends a spontaneous notification. Switching to an
  explicit read (`notify: false`) triggers an automatic READ right after service
  discovery — that fixed it.

## Status

Working: connecting within the short window, systolic/diastolic/pulse,
measurement timestamp, battery, user profile.

## Usage

Set `bw360_mac_address` in your `secrets.yaml` to your own device's MAC — find
it with nRF Connect or a similar BLE scanner app. Adjust `esp32.board` if your
hardware isn't a generic ESP32.

## Dashboard

`lovelace/dashboard-example.yaml` has a Lovelace example: a row of
`tile` cards for the latest reading, plus a systolic/diastolic trend line
using [ApexCharts Card](https://github.com/RomRider/apexcharts-card) (install
via HACS — it's not a built-in Home Assistant card). Entity IDs in the example
will likely need adjusting to match your own instance.

<p align="center">
  <img src="lovelace/dashboard-preview.svg" alt="Dashboard preview" width="60%">
</p>
