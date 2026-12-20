<p align="center"><img src="icon-128.png" width="96" alt="LinkJig"></p>

<h1 align="center">LinkJig</h1>

<p align="center"><b>A serial tool built for repeatable device testing, not just a terminal.</b></p>

<p align="center">Windows · Android</p>

LinkJig talks to your hardware over a serial port, USB HID, Bluetooth Low Energy or TCP, all in one
terminal. It is made for embedded developers, hardware testers and makers who send the same commands
again and again: turn them into a scenario once, then run it on every board and get PASS or FAIL.

| Connect | Byte preview |
|---|---|
| ![Devices](docs/img/devices.png) | ![Live TX/RX with byte preview](docs/img/byte-frame.png) |
| **Scenario PASS/FAIL** | **One pack, desktop and phone** |
| ![Scenario](docs/img/scenario.png) | ![Project pack](docs/img/pack.png) |

<sub>Screenshots taken with the built-in demo device.</sub>

## Features

- One terminal for serial (USB-UART), USB HID (Windows), Bluetooth LE and TCP; joins a module's own Wi-Fi first
- Live byte preview before sending, with checksum and CRC bytes highlighted
- Send ASCII with escape sequences, HEX, decimal or binary, with your own line ending
- Automatic baud-rate finder and modem line LEDs (DTR, RTS, CTS, DSR, RI)
- Ready BLE UART profiles (Nordic UART, HM-10, Microchip) and a GATT explorer
- Built-in demo device: try everything without hardware
- Macros, highlight rules, search, timestamps, response time after each send
- Scenarios: repeatable PASS/FAIL tests with expected replies, checksum checks and run history
- Triggers: automatic replies to incoming packets
- Modules: ready-made commands, tasks and a health check for your device, starting with ESP8266
- Logs and export, session sharing, one project pack that opens on desktop and phone
- Interface in English, Turkish, German, Spanish and Portuguese

Pro (free, see [Pricing](#pricing)) adds scenarios and triggers on real devices, periodic and file
send, automatic logging, rich export, more profiles and, on Android, more macros and highlight rules.

## Download

- **Windows:** [Microsoft Store](https://apps.microsoft.com/detail/9P1LHTD4C96V)
- **Android:** [Google Play](https://play.google.com/store/apps/details?id=io.github.linkjig)

See it in action: [find a baud rate from your phone](https://youtube.com/shorts/VMpsSFUgMRc) (43-second video).

## Quick start

1. Open **Devices** and pick a link type (or **Demo** if you have no hardware yet).
2. Connect, then type in the send bar; the preview shows the exact bytes.
3. Save the commands you repeat as macros or as a scenario and run it on every board.

## Pricing

- **Windows:** free. No ads, no purchases.
- **Android:** the tool itself has no ads. An optional mini game (Start Bit) shows ads. Pro is free:
  reach level 15 in the game, or watch short videos.
- Pro on Windows is unlocked with a free code from the Android app.

## Known limitations

- No iOS, macOS or Linux version.
- Android: no classic Bluetooth (SPP) and no USB HID yet.
- Tested on real hardware so far: CP2102 and CH340 USB-UART (Windows, Android OTG), ESP32 (serial and BLE),
  ESP-01S and ESP-12E (Wi-Fi TCP, AT), Nuvoton M467 (USB HID).
- FTDI adapters are built in but not yet tested on hardware.

## Privacy and support

- [Privacy policy](https://linkjig.github.io/privacy.html) · [FAQ](https://linkjig.github.io/faq.html)
- Bugs and requests: [Issues](../../issues/new/choose) · Questions and ideas: [Discussions](../../discussions)
- E-mail: linkjig.app@gmail.com

This repository holds the website, the in-app pack library and these documents. The app itself is
closed source.

## Guides

- [Garbled serial output? Find the baud rate from your phone](https://linkjig.github.io/posts/find-baud-rate.html)
- [Modbus CRC added for you, on your phone](https://linkjig.github.io/posts/modbus-crc.html)
- [USB serial cable slipped? It reconnects itself](https://linkjig.github.io/posts/serial-auto-reconnect.html)
- [No board at hand? Try the serial terminal anyway](https://linkjig.github.io/posts/serial-demo-device.html)
- [Serial terminal on a phone: one tap, full log](https://linkjig.github.io/posts/serial-full-terminal.html)
- [Serial data in HEX: see every line ending](https://linkjig.github.io/posts/serial-hex-view.html)
- [Macros for your serial device, one tap each](https://linkjig.github.io/posts/serial-macros.html)
- [Serial log as a text file, two taps on a phone](https://linkjig.github.io/posts/serial-save-log.html)
- [Search the serial log: jump to the reply you need](https://linkjig.github.io/posts/serial-search-log.html)
- [Serial device test in one tap: pass or fail](https://linkjig.github.io/posts/serial-test-scenario.html)
- [Serial auto-reply with triggers, no typing](https://linkjig.github.io/posts/serial-triggers.html)
- [Join Wi-Fi with an ESP8266, from your phone](https://linkjig.github.io/posts/esp-join-wifi.html)
- [Is your ESP8266 alive? Check it from your phone](https://linkjig.github.io/posts/esp-module-check.html)
- [ESP8266 address changes every boot? Fix it](https://linkjig.github.io/posts/esp-static-ip.html)
- [TCP client to an ESP8266, from your phone](https://linkjig.github.io/posts/esp-tcp-client.html)
- [Open a TCP server on an ESP8266, from your phone](https://linkjig.github.io/posts/esp-tcp-server.html)
- [ESP8266 not answering? Five fixes in the app](https://linkjig.github.io/posts/esp-troubleshooting.html)
- [Make an ESP module broadcast its own Wi-Fi network, from your phone](https://linkjig.github.io/posts/esp-wifi-network.html)
- [Scan Wi-Fi with an ESP8266, from your phone](https://linkjig.github.io/posts/esp-wifi-scan.html)
- [HC-05 not answering? Find the baud, then check it](https://linkjig.github.io/posts/hc05-find-baud-check.html)
- [HM-10 adds extra lines? Here is why](https://linkjig.github.io/posts/hm10-tx-lines.html)
