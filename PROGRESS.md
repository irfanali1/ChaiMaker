# Progress tracker

Where we are on the way to Prototype v1. Claude updates this after every session.

**Status key:** Not started · In progress · Done · Blocked

## Checklist to Prototype v1

| # | Phase | Task | What I learn | Status | Date | Notes |
|---|---|---|---|---|---|---|
| 1 | Foundations | Create the tracker files in the repository and confirm the GitHub and Claude setup works | How the project is stored and how we work together | Done | 2026-12-14 | Files and folders created; Irfan confirmed they show on GitHub. |
| 2 | Foundations | Learn the basics: voltage, current, power (W = V × A), AC vs DC, circuits, why 230 V is dangerous and 5 V is not | The core electrical concepts | Done | 2026-12-14 | All 3 checks answered well. Kettle 1,850 W = about 8 A. |
| 3 | Foundations | Map my kitchen circuits: which sockets share a fuse, fuse rating, what else runs on them | Staying within my apartment's limits | Done | 2026-12-16 | Worktop sockets are fuse 19 (B16); dishwasher, fridge, microwave, stove on own fuses. Socket test skipped: we assume all worktop sockets share fuse 19 (decision D4). See docs/kitchen-circuits.md. |
| 4 | Parts | Agree the v1 shopping list and budget, then order | What each part does | In progress | 2026-12-16 | List re-checked after Irfan's challenge: probe fixed, breakout board removed, ordering split in 2 batches (about €49 now). Waiting for OK. |
| 5 | Build pipeline | Set up GitHub Actions so every change produces a firmware file automatically | Compiling, automated builds | Not started | | |
| 6 | First install | Plug the ESP32 into any computer with Chrome once and install starter firmware (blinking LED plus Wi-Fi setup) | USB, drivers, flashing | Not started | | |
| 7 | Connectivity | Enter my Wi-Fi details through the device's setup hotspot, open its web page and logs on my phone | Networks, IP addresses, logs | Not started | | |
| 8 | Updates | Change the blink speed in GitHub and install it over Wi-Fi with the Update button | Over-the-air updates | Not started | | |
| 9 | Sensing | Wire the temperature probe on a breadboard and read it on my phone | Breadboards, pins, sensors | Not started | | |
| 10 | Sensing | Calibrate the probe in ice water (0°C) and boiling water (~100°C) | Accuracy and calibration | Not started | | |
| 11 | Switching | Set up the smart plug and switch a desk lamp from the ESP32 | Remote control of mains, safely | Not started | | |
| 12 | Safety | Build and test every safety rule (max time, max temperature, sensor failure, Wi-Fi loss, no update during a brew, heater OFF after restart) | Failure modes, fail-safe design | Not started | | |
| 13 | Heat control | Hot plate and pot with water only: detect the boil | Feedback control | Not started | | |
| 14 | Heat control | Simmer control with water by pulsing the plate | On/off control, hysteresis | Not started | | |
| 15 | Heat control | Milk test: prevent boil-over, tune thresholds | Tuning a control loop | Not started | | |
| 16 | Brew logic | Full brew sequence as a state machine: heat, brew, add milk, reboil, simmer, done | State machines | Not started | | |
| 17 | App | Phone controls: cups, strength, Start/Stop, live status, "Chai ready" notification | User interface basics | Not started | | |
| 18 | Build | Enclosure, cable management, drip tray | Physical safety and layout | Not started | | |
| 19 | Acceptance | Safety acceptance test: 10 supervised runs, each logged | Verification and validation | Not started | | |
| 20 | Launch | First full chai, taste test, tune recipe settings | Iterating on a product | Not started | | |

## Session notes

### 2026-12-14: Session 1
- Created PROGRESS.md, DECISIONS.md, GLOSSARY.md, SHOPPING.md and the folders firmware/, .github/workflows/, docs/wiring/.
- Explained the overall plan.
- Step 1 done: Irfan confirmed the files show on GitHub.
- Step 2 done: answered all checks (small slip: 1,850 ÷ 230 is about 8.0 A, not 8.5).
- Started step 3 (kitchen circuits).

### 2026-12-16: Session 2
- Step 3 part A done: fuse box photographed and read. Map saved in docs/kitchen-circuits.md.
- Part B (socket test) skipped by choice; assume all worktop sockets are on fuse 19 (D4). Step 3 done.
- Foundations quiz passed (both answers correct).
- Step 4 started: shopping list proposed.
- Irfan challenged the depth of research. Deep check found 2 real problems (probe cable temperature, breakout board fit). List fixed and split into 2 batches. Next: Irfan approves batch 1, then orders.
