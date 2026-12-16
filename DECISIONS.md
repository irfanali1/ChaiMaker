# Decision log

Every important choice, why we made it, and what we said no to.
Newest at the bottom. Format: what, why, alternative rejected, date.

| # | Date | Decision | Why | Main alternative rejected, and why |
|---|---|---|---|---|
| D1 | 2026-12-14 | GitHub repository is the single home for all files, code and trackers | Works from a phone or any browser, keeps full history of every change, and later builds the firmware for us automatically | Files on a laptop: needs the laptop on, easy to lose, no automatic builds |
| D2 | 2026-12-14 | Claude commits changes straight to the main branch, with short plain-English messages | Keeps things simple for a beginner: one version of the project, nothing to merge | Separate branches plus pull requests for review: safer for teams, but extra steps that add little for a one-person hobby project. We can switch later if we want a review step. |
| D3 | 2026-12-14 | Empty folders each contain a short README.md | Git cannot store an empty folder, and the README explains what will go there | A hidden blank ".gitkeep" file: works, but tells you nothing |
| D4 | 2026-12-16 | Skip the socket-by-socket test; treat every kitchen worktop socket as being on fuse 19 | The fuse box label already says so, and the safe rule (no kettle or toaster on the worktop while the machine heats) works either way. Worst case if wrong: a breaker trips, which is harmless. | Testing each socket with fuse 19 off: more precise, but extra effort that does not change the rule |
