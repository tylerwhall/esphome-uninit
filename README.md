# esphome-uninit

Credential-free ESPHome firmware for devices you are not using yet. Flash a batch,
put them in a drawer, and reach or adopt any of them later without a password.

Nothing is baked into these images and nothing is needed to reach them: no
`secrets.yaml`, no API key, no OTA or web password. Each boot the device opens an
open access point and waits. They are a starting point, not a finished config.

## Devices

| Device | File | Board |
| --- | --- | --- |
| Sonoff S31 (ESP8266) | [`s31.yaml`](s31.yaml) | `esp12e` |

Requires **ESPHome 2025.10.0 or newer** (declared as `min_version`, so older
installs fail with a clear message instead of a schema error).

## Flash

```bash
esphome run s31.yaml              # serial or OTA
esphome compile s31.yaml          # or upload the .bin to http://<ip>/update
```

Getting the *first* image onto a stock Sonoff is not covered here; that depends on
which firmware it ships with and usually means serial or the vendor's own exploit
path. Everything after that is over the network.

## What you get

| | |
| --- | --- |
| Hotspot | `s31-uninit`, open, up **immediately** on power-up (AP-only configs skip the 90 s fallback timer) |
| Web UI | `http://<ip>/`, no login. Also accepts `POST /update` for firmware uploads |
| OTA | port `8266`, no password — `esphome upload --device <ip>` |
| API | port `6053`, no key baked in. The first client to pair installs its own key into flash; mDNS advertises `api_provisioning` so Home Assistant and the dashboard offer to do it |
| Logs | in the web UI (serial logging is off because the UART drives the power-monitoring chip) |

## Adopt

Either:

- **Just want it on your WiFi:** join the hotspot, the captive portal opens, enter
  credentials. No rebuild. The device then shows up in Home Assistant on its own and
  installs an API key when it pairs.
- **Want to own the config:** in the ESPHome dashboard the device appears with an
  **Import** action. That writes this YAML into your config directory under the name you
  choose. From then on, firmware updates are a re-install from this repo rather than
  writing a config from scratch — edit your copy to add WiFi credentials, web/OTA auth,
  and the `restore_mode` you actually want.

Commission **one unit at a time**: every unadopted unit advertises the same hotspot and
hostname, so with several on the bench tell them apart by IP address. Each also
advertises its MAC over mDNS and reports it in the API `DeviceInfo` if you need a
permanent identifier.

Home Assistant can see the project name/version and can tell you an update exists,
but only an ESPHome dashboard can build and upload firmware.

## Factory reset

Unplug and replug the device **three times**, each within 10 seconds of the last —
or hold its button for **5 seconds**. Both wipe all preferences, which includes WiFi
credentials *and* any paired API key, then reboot into the open hotspot. This is the
point of the credential-free design: a device you have lost the plot on is always
recoverable, because there was never anything to lose.

## Keeping these images up to date

Each file declares `esphome.project.version` and a `dashboard_import` URL pinned to
a ref. Bump the version when you change an image so dashboards report an update.
The published import URL is a permanent API — the file paths here should be treated
as stable, and refs should be added rather than moved.

`esphome.project.name` is only an identity string (it is what Home Assistant reports
as the firmware, via mDNS and the API); `dashboard_import.package_import_url` is the
mechanism that actually fetches the config. They are independent, so if you fork this
repo change both.

## Security

These are deliberately open: anyone within range of the hotspot, or on the same
LAN, can change the device's network or re-flash it. That is the whole point of a
staging image, and the reason they are not suitable as a final config. Replace them
once the device is paired.
