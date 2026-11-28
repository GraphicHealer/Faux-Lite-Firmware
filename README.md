<p align="center"><img src="icon.png" width="400" alt="Faux-Lite"></p>

# Faux-Lite Firmware

WiFi-to-serial bridge firmware for **Pro-Lite ASCII-Series LED signs**
(protocol v6.00), running on an ESP32.

Flash it, pick your WiFi in the captive portal, and you have a sign:
`http://faux-lite.local` serves a web UI + REST API for messages,
looping message queues, custom graphics, schedules, and OTA updates.

## Flashing

1. Plug the ESP32 in over USB (tested on a Lolin S2 Mini).
2. Open the **[web flasher](https://graphichealer.com/Faux-Lite-Firmware/flasher/)**
   in Chrome/Edge → Connect → Install. No toolchain needed.
3. On first boot the board starts an open AP **`Faux-Lite_XXXX`** —
   join it, pick your WiFi in the portal, Connect.
4. The sign shows a custom WiFi icon + SSID, then its IP. Browse to
   `http://<ip>` (or `http://faux-lite.local`) and you're in.

The flasher always installs the latest release. Already running
Faux-Lite? Update in place from **Settings → GitHub Update**, or let it
auto-update daily at a time you pick (default midnight, off by default).

### Manual

```bash
pio run --target upload   # requires PlatformIO
```

## Wiring

```
ESP32          Pro-Lite Display
─────────────  ────────────────
GPIO 18 (TX) → RX
GPIO 21 (RX) → TX
GND          → GND
```

📖 New to building hardware projects? See the
[Complete Build Guide](docs/BUILD_GUIDE.md).

## What it does

- **Web UI** — main page for one-shot messages + raw protocol commands,
  with a built-in protocol cheat sheet
- **Queues** (`/messages`) — up to 100 named queues stored on the ESP32's
  flash; a queue is compiled onto sign page A only when run, so sign
  memory stays free. Messages are sequenced and looped by the sign
  itself — per-message pause via `<FP>` tags, run a queue N times then
  chain into another, scheduled start times (NTP), run-on-boot
- **Graphics builder** (`/graphics`) — paint an 18×7 bitmap in the
  browser (B/R/G/Y), upload it to any graphic block live, import/export
  the raw 126-char format
- **Settings** (`/settings`) — sign ID, baud rate, timezone, AP-only
  mode, start-blank, OTA upload, GitHub update + auto-update schedule,
  WiFi reset
- **Time sync** — pulls NTP at boot and sets the sign's internal clock;
  falls back to the ESP32's own clock when offline

## API sketch

```
POST /api/send                 {"command":"<PA><CH><SA>Hello"}
GET/POST /api/messages         queues + schedules (see below)
POST /api/loop/start?queue=0   run a queue   ·   /api/loop/stop
GET/POST /api/graphics         list / upload graphic blocks
POST /api/time                 sync sign clock — NTP, or {"time": "YYYY-MM-DD HH:MM:SS"}
POST /api/update/check         is a newer GitHub release out?
POST /api/update/github        download + flash it, reboot
POST /api/settings  /api/ota  /api/reboot  /api/wipe-sign
GET  /api/info                 device, version, network info
```

A queue message's `command` is a *segment* — function/color/font tags +
text, no `<Px>` page tag. `duration` becomes `<FP>` pauses (~2s each).
`days` is a bitmask, bit 0 = Sunday … bit 6 = Saturday.

```bash
curl -X POST http://<device-ip>/api/messages \
  -H "Content-Type: application/json" \
  -d '{"queues":[{"name":"Show","runTimes":0,"nextQueue":-1,"messages":[{"command":"<FB><CC><SJ>Hello World","duration":0},{"command":"<FS><CG>Scrolling Text","duration":2}]}],"schedules":[{"queue":0,"hour":18,"minute":0,"days":127,"enabled":true}],"bootQueue":0}'
```

## Pro-Lite protocol in 10 seconds

Commands are wrapped in an ID tag: `<ID01><PA><CH><SA>Hello` writes
"Hello" to page A in bright yellow, normal font. Pages A–Z hold
messages; `<RPx>` runs one. A single page can chain multiple messages —
each `<F?>` tag starts a new segment and the sign sequences through
them:

```
<ID01><PA><FB><CC><SJ>Hello World<FP><FS><CC>Scrolling Text<FP>
```

The full **TruColor II v6.00 protocol PDF** ships in
[docs/](docs/Protocols_TruColorII_6.0.pdf) and the same reference is
built into the web UI.

## Releases & self-update

Every GitHub release builds `firmware.bin` (OTA) and a merged
`faux-lite-installer.bin` (offset-0 image for the web flasher). The
firmware can check `releases/latest` itself and stream the new bin
straight into flash — one click in settings, or on a daily schedule.

## Home Assistant

There's a dedicated [Faux-Lite HACS
integration](https://github.com/GraphicHealer/Faux-Lite-Addon) with
entities, service calls, and automations.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Won't join WiFi | Reset WiFi in settings; needs 2.4GHz (no 5GHz on ESP32) |
| Display ignores commands | Check TX/RX wiring, baud rate (default 9600), sign ID |
| OTA upload fails | Stable WiFi, power cycle, retry |

## Credits

Built with [PlatformIO](https://platformio.org/),
[WiFiManager](https://github.com/tzapu/WiFiManager),
[ESP32Async's ESPAsyncWebServer](https://github.com/ESP32Async/ESPAsyncWebServer),
and [ArduinoJson](https://arduinojson.org/). Web flasher is
[esp-web-tools](https://esphome.github.io/esp-web-tools/).

## License

MIT — see [LICENSE](LICENSE).
