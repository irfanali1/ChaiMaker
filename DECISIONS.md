# Decision log

Every important choice, why we made it, and what we said no to.
Newest at the bottom. Format: what, why, alternative rejected, date.

| # | Date | Decision | Why | Main alternative rejected, and why |
|---|---|---|---|---|
| D1 | 2026-12-14 | GitHub repository is the single home for all files, code and trackers | Works from a phone or any browser, keeps full history of every change, and later builds the firmware for us automatically | Files on a laptop: needs the laptop on, easy to lose, no automatic builds |
| D2 | 2026-12-14 | Claude commits changes straight to the main branch, with short plain-English messages | Keeps things simple for a beginner: one version of the project, nothing to merge | Separate branches plus pull requests for review: safer for teams, but extra steps that add little for a one-person hobby project. We can switch later if we want a review step. |
| D3 | 2026-12-14 | Empty folders each contain a short README.md | Git cannot store an empty folder, and the README explains what will go there | A hidden blank ".gitkeep" file: works, but tells you nothing |
| D4 | 2026-12-16 | Skip the socket-by-socket test; treat every kitchen worktop socket as being on fuse 19 | The fuse box label already says so, and the safe rule (no kettle or toaster on the worktop while the machine heats) works either way. Worst case if wrong: a breaker trips, which is harmless. | Testing each socket with fuse 19 off: more precise, but extra effort that does not change the rule |
| D5 | 2026-12-16 | Screw terminal breakout board instead of a breadboard | Wires are clamped and cannot fall out; still no soldering | Breadboard: common for experiments, but wires work loose, which is risky near heat |
| D6 | 2026-12-16 | DS18B20 probe with adapter module | Resistor and screw terminal already built in, so fewer parts to wire | Bare probe plus a separate resistor: cheaper by €2, but more fiddly |
| D7 | 2026-12-16 | Shelly Plug S Gen3 switches the hot plate | Certified, rated 2,500 W, controlled over local Wi-Fi, keeps 230 V away from us | Relay module wired to 230 V: cheaper, but breaks safety rule 1 |
| D8 | 2026-12-16 | Severin KP 1091 hot plate (1,500 W) | Mechanical thermostat, resumes heating when power returns, about 6.5 A | Induction hob: faster, but most need a button press after a power cut |
| D9 | 2026-12-16 | **Replaces D5:** no breakout board; female jumper wires go straight onto the ESP32's pins | Only 3 wires are needed for v1. ESP32 boards come in two widths and breakout boards often don't fit or line up | Screw terminal breakout board: sturdier, but a real risk of buying one that doesn't fit. We can secure wires in the enclosure at step 18 |
| D10 | 2026-12-16 | **Replaces D6:** high-temperature DS18B20 (PTFE or silicone cable, 125°C) plus a separate adapter module | Standard probes have PVC cable rated only to about 80 to 100°C, too close to boiling | Standard PVC probe: cheaper, but could soften or fail at the boil |
| D11 | 2026-12-16 | Order in two batches: electronics now, hot plate and pot at step 13 | Nothing is bought before we know we need it | One big order: simpler, but risks wasted money if a choice changes |
| D12 | 2026-12-16 | Food-contact steel may be 304 or 316 (proposed change to safety rule 9) | 316 is also food-grade and even more corrosion-resistant; many high-temperature probes use it | 304 only: would rule out good probes for no safety gain |
| D13 | 2026-12-16 | Use the Shelly's own auto-off timer as a backup: the ESP32 must keep re-confirming "stay on", or the plug switches itself off | Heater turns off even if the ESP32 crashes or Wi-Fi drops (safety rule 6) | Rely only on the ESP32: one failure point |
| D14 | 2026-12-16 | Smart plug: Shelly Plug S Gen3 or NOUS A1T, whichever is cheaper | Both are certified, local (no cloud), start OFF after power loss and have an auto-off timer for the safety backup | Relay module: cheaper, but means wiring 230 V (safety rule 1) |
