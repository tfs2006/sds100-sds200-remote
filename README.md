# SDS100 and SDS200 Community Remote

Control your Uniden SDS100 or SDS200 scanner from your browser over USB. Free and open source, from Boy and a Scanner.

This is the companion to the [SDS150 Community Remote](https://github.com/tfs2006/sds150-community-remote), which works over Bluetooth. The SDS100 and SDS200 have no Bluetooth, so this version uses a USB cable instead.

## What it does

- Live display mirror: see what the radio screen shows, in your browser.
- Full keypad: SYSTEM, DEPT, CHANNEL, MENU, SCAN, HOLD, AVOID, REPLAY, ZIP, FUNC, ROT, numbers, and the scroll knob arrows, just like the real radio.
- Volume and squelch sliders that set the radio directly (volume 0 to 29, squelch 0 to 19).
- Demo mode: try the whole app without a radio. The demo screens are simulated, not captures from a real radio.

## Requirements

- Chrome, Edge, or Opera on a desktop computer. The page uses the Web Serial API, which Firefox, Safari, and phones do not have.
- A USB cable from the radio to the computer.
- Does NOT work on iPhone.

## How to connect

1. Plug your radio into the computer with its USB cable.
2. When the radio asks, choose Serial Port mode, not Mass Storage.
3. Open index.html in Chrome, Edge, or Opera and click Connect to radio.
4. Pick the Uniden port from the popup.

If the port list is empty, the radio is probably in Mass Storage mode. Unplug it, plug it back in, choose Serial Port mode when it asks, then try again.

## Honest limits

- USB cable only. The SDS100 and SDS200 have no Bluetooth, so the wireless remote from the SDS150 cannot work here.
- No audio. USB serial carries commands and status only, so this page cannot play the radio's audio, draw a waterfall, or record. The sound comes from the radio itself.
- No iPhone. Apple does not expose Web Serial.
- SDS200 Ethernet remote is not in this build. The SDS200 has an Ethernet port, but a browser page cannot talk raw TCP to it. A network version would need a bridge server, and that is out of scope here. ProScan and SDS Remote already cover the SDS200 over Ethernet.
- Backlight is not mapped. There is no backlight key in the Uniden serial spec.
- Live testing on a real SDS100 and a real SDS200 is still owed. The commands are the shared Uniden serial set, and ScanPilot's Live Control uses the same code, but this page has not been tested on real hardware yet.

## How it works

The radio talks USB serial at 115200 baud. The page sends the shared Uniden SDS series commands: MDL for the model, VER for firmware, STS for the display snapshot, VOL and SQL to set volume and squelch, and KEY with one letter per key press.

Key codes, from the Uniden key table and the SDS150 capture: SYSTEM=A, DEPT=B, CHANNEL=C, REPLAY=Y, ZIP=Z, FUNCTION=F, ROT (rotary push)=^, MENU=M, E, digits 0-9, decimal point, AVOID=L, SCAN=S, HOLD=H, knob left and right are < and >. V is the volume knob push and Q is the squelch knob push, not level setters, so they are never used here.

The display mirror is sized from the radio's panel. The SDS200 screen is 480x320, the same as the SDS150, so its mirror is 30 columns wide. The SDS100 screen is 240x320, half as wide, so its mirror is 15 columns wide and long names wrap.

## License

GNU Affero General Public License v3. See LICENSE.

Built by Boy and a Scanner. https://www.boyandascanner.com/
