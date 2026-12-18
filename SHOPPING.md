# Shopping list (Prototype v1)

Specific, beginner-friendly parts available in Germany. No soldering needed for v1.
Prices are approximate (checked 2026-12-16) and change often. Search terms are given so you can compare shops.

**Status (2026-12-18):** batch 1 mostly ordered from AliExpress on 2026-12-17. Smart plug still to buy. Expected arrival: 1 to 3 weeks.

## Ordered (AliExpress, 2026-12-17)

| # | Part | Shop | Order total € (incl. shipping) | Status |
|---|---|---|---|---|
| 1 | ESP32-32D development board, USB-C, **"KIT A" with GPIO screw-terminal expansion board** | NEVER GIVE UP Store | 15.45 | Processing |
| 2 | DS18B20 waterproof probe, 6 x 50 mm stainless steel tip, silicone cable, 1 m | Funny Bunny's Instruments Store | 15.43 | Shipped, awaiting delivery |
| 3 | DS18B20 adapter module (green screw terminal, built-in resistor) plus jumper cable | AGUHAJSU Global purchase Store | 7.64 | Processing |

**Ordered so far: about €38.50**

## Still to buy

| # | Part | Why | Where | Approx. € | Status |
|---|---|---|---|---|---|
| 4 | NOUS A1T smart plug, single, Tasmota pre-installed | The only part that switches 230 V. Certified, 16 A, local Wi-Fi, starts OFF after a power cut. Must be bought in Germany (CE-certified), not AliExpress | Amazon.de (single "1st" option) | 18 | To buy |
| 5 | ELEGOO jumper wires (set with female-to-female) | Spare wires to link the adapter module to the ESP32 | Amazon.de (B01EV70C78) | 7 | **Hold:** the adapter kit already includes a jumper cable. Decide when parts arrive |

## Order later (at step 13)

| # | Part | Why | Approx. € | Status |
|---|---|---|---|---|
| 6 | Severin KP 1091 hot plate, 1,500 W, thermostat knob | Restarts heating when power returns; knob is the backup thermostat | 25 | Later |
| 7 | Stainless steel saucepan 18/10, 1.5 to 2 L | Food-safe pot for the 18.5 cm plate | 18 | Later (check if you have one) |

## Already owned

- USB-C cable that carries data, and a 5 V USB phone charger.

**Running total: €38.50 spent, about €56 with the smart plug, about €99 with the hot plate and pot.**

## Note on the adapter module (2026-12-18)

The screw-terminal board in the ESP32 kit and the DS18B20 adapter are **not** the same thing, so the adapter is still useful:
- The **screw-terminal board** is a "docking station" for the ESP32: every pin gets a screw clamp, so wires can't fall out.
- The **adapter module** holds the probe's wires and contains a small resistor that the DS18B20 needs to talk reliably. Without it, you would have to add that resistor by hand.

## History of earlier picks (before ordering)

### Links Irfan sent (checked 2026-12-16)

| Link | What it is | Verdict |
|---|---|---|
| Seeed XIAO ESP32C3 (B0B94JZ2YF) | Tiny ESP32-C3 board | No: pins usually come unsoldered, needs soldering |
| Hailege ESP-WROOM-32 (B07Z7SPR34) | ESP32 board with battery socket | No: pin headers come loose in the box, needs soldering |
| DS18B20 TO-92, 5 pcs (B07VB25GS5) | Bare sensor chips, not a probe | No: not waterproof, cannot go in a pot |
| Stainless 304 thermowell G1/2 (B0CSS98VBT) | Threaded sleeve for tank walls | Not now: the probe already has a steel tip |
| DS18B20 probe, 5 pcs, 2 m (B0H8YYH1M3) | Waterproof probe | No: cable material not stated, so likely PVC (not for boiling) |
| ELEGOO jumper wires 3 sets (B01EV70C78) | Includes female-to-female | **Yes** |

### Smart plug alternative

- NOUS A1T (Tasmota pre-installed): 16 A / 3,680 W, local Wi-Fi control, has the same safety features (start OFF after power cut, auto-off timer). About €17 to €24 single, cheaper per plug in 4-packs. A fine swap if cheaper on the day.

### What changed after the deep check (2026-12-16)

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
