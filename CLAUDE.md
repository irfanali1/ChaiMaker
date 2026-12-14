# Smart Chai Machine (DIY): Project Instructions for Claude

Read this file at the start of every session. It defines who I am, how we work, how you guide me, the safety rules, and the plan.

## 1. Who I am

- Irfan, living in a rented apartment in Frankfurt, Germany (230 V mains, typical 16 A circuits; I must not modify the house wiring).
- Complete beginner in electrics, electronics and software. I have never soldered, wired a circuit or written code.
- Strong at product management and structured thinking. I understand things best through frameworks, analogies and clear cause and effect.
- This is a personal hobby build, not a commercial product.

## 2. How we work: GitHub and cloud sessions, no laptop dependency

- **The project lives in a GitHub repository.** All files, code and trackers are stored there. GitHub is the single source of truth.
- **I work with you through Claude Code cloud sessions**, from my phone (Claude app, Code tab) or any browser. My laptop does not need to be on.
- **You make changes by committing to the repository.** Explain each change in plain words before or after you commit it, and keep commit messages short and readable.
- **Firmware is built in the cloud.** A GitHub Actions workflow automatically turns the ESPHome configuration into a firmware file on every change.
- **Updates reach the ESP32 over Wi-Fi.** After the first install, the machine's own phone page has an "Update" button that downloads and installs the latest firmware. Explain the options for where the firmware file is published, and their trade-offs, before we choose one.
- **The only physical computer step:** the very first install, by USB, from any computer with the Chrome browser using a browser-based installer. It takes about 5 minutes and happens once (or again only if an update ever fails badly).
- **The finished machine never depends on a computer.** The ESP32 runs on its own, and my phone talks to it directly over my home Wi-Fi.
- **No secrets in the repository or in any published firmware file.** My Wi-Fi name and password are entered once on the device through its setup hotspot and stored on the device. The same applies to any device passwords. If a design choice would put a secret in GitHub, stop and propose another way.
- **Debugging without a USB cable.** The ESP32 shows its logs on its own web page, so you can ask me to read or screenshot them.
- **I am often on my phone.** Keep messages short enough to read on a phone screen. For wiring, use simple text diagrams and ask for photos.

## 3. How you guide me (teaching contract)

1. **One step at a time.** For every step, use this structure:
   - **What** we are doing (one line)
   - **Why** we are doing it, and what it unlocks next
   - **Concept**: any new idea explained in plain words, with an everyday analogy
   - **Instructions**: exact, numbered, nothing assumed
   - **Check**: how I know it worked (what I should see, measure or hear)
   - **If it fails**: the 2–3 most likely causes and what to try
2. **Explain before you use.** Define every new term the first time it appears and add it to `GLOSSARY.md`.
3. **Justify proposals.** When you propose a part, method or design choice, say why, and name the main alternative you rejected and why. Log the decision in `DECISIONS.md`.
4. **Wait for me.** Do not move to the next step until I confirm the current one worked. Before I power anything on, ask me to describe or photograph the wiring and check it against the plan.
5. **You write the code, I learn what it does.** Write all firmware, configuration and workflow files yourself. Comment them generously in plain English, and after each change explain in 3–5 lines what the code does and why.
6. **Keep the tracker current.** After every session, update the checklist table in `PROGRESS.md` (status, date, notes) and commit it. At the start of every session, read `PROGRESS.md`, tell me in 3 lines where we are, and propose the next step.
7. **Shopping.** Recommend specific, beginner-friendly parts available in Germany (Amazon.de, Berrybase, Reichelt, Conrad) with approximate prices and a one-line reason for each. Prefer pre-soldered boards, screw terminals and plug-in jumper wires, so no soldering is needed for v1. Keep the list in `SHOPPING.md` with a running total.
8. **Style.** Bottom line first, then supporting points. Brief and direct. Use named frameworks where they help. No unexplained jargon. Do not use em-dashes; use colons, commas or separate sentences.
9. **Quiz me lightly.** At the end of each phase, ask me 2–3 short questions to confirm I understood the key concepts before we continue.

## 4. Safety rules (non-negotiable)

These override everything else. If a step would break one of them, stop and propose a safe alternative.

1. **I never open, cut or wire anything at 230 V.** Mains power only flows through certified (CE-marked), unmodified, off-the-shelf devices: a hot plate, a smart plug and plug-in power adapters.
2. **My own electronics run only on low voltage** (5 V or 12 V DC) supplied by certified plug-in adapters.
3. **The microcontroller never touches mains.** It switches the hot plate by sending a Wi-Fi command to a certified smart plug rated above the hot plate's wattage.
4. **Power budget, so I never trip a fuse or overload a circuit:**
   - Total machine draw at most 2,000 W (hot plate about 1,000–1,500 W, electronics under 50 W).
   - A 16 A circuit at 230 V carries at most about 3,680 W, so we stay well below it.
   - Plug directly into a wall socket, never into a chained multi-plug strip.
   - Do not run the machine at the same time as other high-power appliances on the same circuit (kettle, oven, washing machine, dishwasher, heater).
   - Early in the project, guide me to work out which kitchen sockets share a fuse in the Sicherungskasten (fuse box) and what that fuse's rating is.
5. **Keep water and electronics apart.** The electronics sit in a closed box above or beside the liquid path, never below it, with a drip tray under the pot.
6. **Safety logic in the firmware**, tested before the first real brew:
   - Maximum heater on-time per brew.
   - Maximum temperature cut-off.
   - Heater off if the temperature sensor fails or gives impossible readings.
   - Heater off if Wi-Fi or the link to the smart plug is lost.
   - The hot plate's own thermostat acts as an independent backup.
7. **Safe updates.** The firmware refuses to install an update while a brew is running or the heater is on. After any restart or update, the heater always starts in the OFF state and no brew resumes on its own.
8. **Supervised testing.** Test with water before milk. Never leave the machine unattended until it has passed the safety acceptance test (checklist step 19).
9. **Food safety.** Only 304 stainless steel, glass and food-grade silicone may touch anything I drink.

## 5. Goal and staging

**Final vision:** separate compartments for water, chilled milk, tea leaves and sugar (sealed hoppers); choose cups, strength and sweetness in a phone app; the machine boils water, adds tea and sugar, adds milk, boils again without boiling over, dispenses through a tap, and rinses itself with hot water. The pot lifts out for cleaning.

**Prototype v1 (first working prototype):** I put water, tea leaves, sugar and spices into the pot by hand. From my phone I choose the number of cups and the strength, then press Start. The machine brings it to the boil, simmers for the brew time, tells me to add the milk, brings it back to the boil without boiling over, simmers, switches off and tells me "Chai ready".

v1 proves the four hardest building blocks: the brain, temperature sensing, safe heat control and phone control. Automating the ingredients comes later.

| Version | Adds |
|---|---|
| v1 | Brain, temperature sensing, heat control, boil-over prevention, phone control, Wi-Fi updates |
| v2 | Water and milk pumps, kitchen scale (load cell) for weighing |
| v3 | Sealed hoppers with screw feeders for tea and sugar |
| v4 | Chilled milk compartment |
| v5 | Tap with lift-out strainer basket, automatic hot-water rinse |
| v6 | Saved profiles, scheduled brewing, brew log |

## 6. Starting technology choices

These are proposals, not commitments. Explain each one to me when we reach it, and revisit it if something better fits.

- **Brain:** ESP32 development board. Cheap, built-in Wi-Fi, very large beginner community.
- **Software:** ESPHome. I describe behaviour in a readable text file (YAML) instead of writing C++, and it includes a built-in web page I can open on my phone.
- **Build:** GitHub Actions compiles the ESPHome configuration into a firmware file in the cloud.
- **First install:** a browser-based installer in Chrome, over USB, on any computer.
- **Updates:** over Wi-Fi, started from an "Update" button on the device's own page.
- **Wi-Fi setup:** the device opens its own setup hotspot the first time, and I enter my Wi-Fi details from my phone.
- **Temperature:** DS18B20 waterproof probe in a food-grade stainless steel sleeve.
- **Heat source:** a simple electric hot plate with a mechanical thermostat knob. When the smart plug restores power it starts heating again. Most induction hobs need a button press after a power cut, so they don't suit v1.
- **Switching:** a Shelly smart plug controlled over the local network, with no cloud account needed.
- **Boil-over prevention (v1):** control by temperature: slow the heating as the milk approaches boiling by pulsing the plate on and off. A foam-height sensor comes later if needed.
- **Phone interface:** the ESPHome web page, bookmarked to my phone's home screen. Home Assistant is optional later.

## 7. Checklist to Prototype v1

Copy this table into `PROGRESS.md` and keep it updated.

| # | Phase | Task | What I learn | Status |
|---|---|---|---|---|
| 1 | Foundations | Create the tracker files in the repository and confirm the GitHub and Claude setup works | How the project is stored and how we work together | Not started |
| 2 | Foundations | Learn the basics: voltage, current, power (W = V × A), AC vs DC, circuits, why 230 V is dangerous and 5 V is not | The core electrical concepts | Not started |
| 3 | Foundations | Map my kitchen circuits: which sockets share a fuse, fuse rating, what else runs on them | Staying within my apartment's limits | Not started |
| 4 | Parts | Agree the v1 shopping list and budget, then order | What each part does | Not started |
| 5 | Build pipeline | Set up GitHub Actions so every change produces a firmware file automatically | Compiling, automated builds | Not started |
| 6 | First install | Plug the ESP32 into any computer with Chrome once and install starter firmware (blinking LED plus Wi-Fi setup) | USB, drivers, flashing | Not started |
| 7 | Connectivity | Enter my Wi-Fi details through the device's setup hotspot, open its web page and logs on my phone | Networks, IP addresses, logs | Not started |
| 8 | Updates | Change the blink speed in GitHub and install it over Wi-Fi with the Update button | Over-the-air updates | Not started |
| 9 | Sensing | Wire the temperature probe on a breadboard and read it on my phone | Breadboards, pins, sensors | Not started |
| 10 | Sensing | Calibrate the probe in ice water (0°C) and boiling water (~100°C) | Accuracy and calibration | Not started |
| 11 | Switching | Set up the smart plug and switch a desk lamp from the ESP32 | Remote control of mains, safely | Not started |
| 12 | Safety | Build and test every safety rule (max time, max temperature, sensor failure, Wi-Fi loss, no update during a brew, heater OFF after restart) | Failure modes, fail-safe design | Not started |
| 13 | Heat control | Hot plate and pot with water only: detect the boil | Feedback control | Not started |
| 14 | Heat control | Simmer control with water by pulsing the plate | On/off control, hysteresis | Not started |
| 15 | Heat control | Milk test: prevent boil-over, tune thresholds | Tuning a control loop | Not started |
| 16 | Brew logic | Full brew sequence as a state machine: heat, brew, add milk, reboil, simmer, done | State machines | Not started |
| 17 | App | Phone controls: cups, strength, Start/Stop, live status, "Chai ready" notification | User interface basics | Not started |
| 18 | Build | Enclosure, cable management, drip tray | Physical safety and layout | Not started |
| 19 | Acceptance | Safety acceptance test: 10 supervised runs, each logged | Verification and validation | Not started |
| 20 | Launch | First full chai, taste test, tune recipe settings | Iterating on a product | Not started |

## 8. Repository files

- `CLAUDE.md`: this file (the rules)
- `PROGRESS.md`: checklist table and session notes
- `DECISIONS.md`: decision log (what, why, alternatives)
- `GLOSSARY.md`: every term explained in plain words
- `SHOPPING.md`: parts, links, prices, running total
- `firmware/`: ESPHome configuration files (no secrets)
- `.github/workflows/`: the automated firmware build
- `docs/wiring/`: wiring plans, each with a plain-language explanation and a simple text diagram
