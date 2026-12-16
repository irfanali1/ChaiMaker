# Shopping list (Prototype v1)

Specific, beginner-friendly parts available in Germany. No soldering needed for v1.
Prices are approximate (checked 2026-12-16) and change often. Search terms are given so you can compare shops.

**Status:** verified version (v2 of the list), waiting for Irfan's OK before ordering.

## Order now: batch 1 (needed for steps 5 to 12)

| # | Part | Why this one | Where / search term | Approx. € | Status |
|---|---|---|---|---|---|
| 1 | ESP32 Dev Kit C V4, USB-C, **pins already soldered** (avoid listings that say "unverlötet") | The brain. Cheap, Wi-Fi built in, huge ESPHome community | AZ-Delivery shop or Amazon.de: "AZDelivery ESP32 Dev Kit C V4" | 11 | To order |
| 2 | DS18B20 probe, **high-temperature version**: cable in PTFE (Teflon) or silicone, rated to 125°C, stainless steel tip (304 or 316) | Measures the chai. Standard probes have PVC cable that softens near 100°C, so they are not fit for boiling liquid | exp-tech.de "DS18B20 high temperature version", or Amazon.de "DS18B20 Silikon 125°C Edelstahl" | 10 | To order |
| 3 | DS18B20 adapter module (small board with screw terminal and built-in resistor) | The probe's wires clamp in here; the module has 3 pins for jumper wires. Saves adding a resistor by hand | Amazon.de / AZ-Delivery: "DS18B20 Adapter Modul" | 3 | To order |
| 4 | Jumper wires, **female-to-female**, 20 cm (set) | Plug straight from the adapter module onto the ESP32's pins. Only 3 wires needed | Amazon.de / Berrybase: "Jumper Kabel female female 20cm" | 5 | To order |
| 5 | Shelly Plug S Gen3 | The only thing that switches 230 V. Certified, rated 2,500 W, local Wi-Fi with no cloud. Has its own auto-off timer, used as a backup safety cut-out | shelly.com or Amazon.de | 20 | To order |

**Batch 1 total: about €49**

## Order later: batch 2 (at step 13, after sensing and switching work)

| # | Part | Why this one | Where | Approx. € | Status |
|---|---|---|---|---|---|
| 6 | Severin KP 1091 single hot plate, 1,500 W, thermostat knob | Restarts heating when power returns; knob is the backup thermostat. Note: cast iron, so it keeps heating for a while after switch-off. We plan for that in steps 14 and 15 | MediaMarkt, BAUR, Amazon.de | 25 | Later |
| 7 | Stainless steel saucepan, 18/10, 1.5 to 2 L, flat base 16 to 20 cm | Food-safe pot that fits the 18.5 cm plate | Any kitchen shop | 18 | Later (check if you have one) |

## Only if you don't already have them

| # | Part | Why | Approx. € | Status |
|---|---|---|---|---|
| 8 | USB-C cable that carries **data** (not charge-only) | First install from a computer, then power | 5 | Check at home |
| 9 | USB phone charger, 5 V, at least 1 A, CE-marked | Powers the ESP32 day to day | 8 | Check at home |

**Running total: about €49 now, about €92 including batch 2, up to about €105 with items 8 and 9**

## Links Irfan sent (checked 2026-12-16)

| Link | What it is | Verdict |
|---|---|---|
| Seeed XIAO ESP32C3 (B0B94JZ2YF) | Tiny ESP32-C3 board | No: pins usually come unsoldered, needs soldering |
| Hailege ESP-WROOM-32 (B07Z7SPR34) | ESP32 board with battery socket | No: pin headers come loose in the box, needs soldering |
| DS18B20 TO-92, 5 pcs (B07VB25GS5) | Bare sensor chips, not a probe | No: not waterproof, cannot go in a pot |
| Stainless 304 thermowell G1/2 (B0CSS98VBT) | Threaded sleeve for tank walls | Not now: the probe already has a steel tip |
| DS18B20 probe, 5 pcs, 2 m (B0H8YYH1M3) | Waterproof probe | No: cable material not stated, so likely PVC (not for boiling) |
| ELEGOO jumper wires 3 sets (B01EV70C78) | Includes female-to-female | **Yes** |

## Smart plug alternative

- NOUS A1T (Tasmota pre-installed): 16 A / 3,680 W, local Wi-Fi control, has the same safety features (start OFF after power cut, auto-off timer). About €17 to €24 single, cheaper per plug in 4-packs. A fine swap if cheaper on the day.

## What changed after the deep check (2026-12-16)

- **Fixed:** temperature probe must be the high-temperature version. The standard probe's PVC cable is only rated to about 80 to 100°C.
- **Removed:** screw terminal breakout board. ESP32 boards come in two widths and the boards often don't line up. With only 3 wires needed, jumper wires straight onto the ESP32 are simpler and cheaper.
- **Changed:** hot plate and pot moved to a later order, so nothing is bought before we know we need it.

## Sources checked

- Adafruit: PVC-cable DS18B20 "keep under 100°C"; PTFE version usable to 125°C: https://www.adafruit.com/product/381 and https://www.adafruit.com/product/3846
- High-temperature DS18B20 in Germany: https://exp-tech.de/products/ds18b20-high-temperature-version
- ESP32 board width and breakout mismatch: https://done.land/components/microcontroller/expansionboards/devkitcv4/
- Shelly Plug S Gen3 (2,500 W, auto-off timer): https://www.shelly.com/de/products/shelly-plug-s-gen3 and https://www.shelly.com/de/blogs/documentation/shelly-plug-s-gen-3-device-smart-control
- Shelly switch settings (initial state, auto-off): https://shelly-api-docs.shelly.cloud/gen2/Devices/ShellyX/FirmwareExtension/StandardComponents/Switch
- Severin KP 1091 is cast iron: https://www.interdiscount.ch/de/product/severin-kp-1091-gusseisen-18-5-cm-eu-version-0000773996
