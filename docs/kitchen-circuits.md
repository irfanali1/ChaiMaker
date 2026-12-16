# Kitchen circuits (step 3)

Read from the fuse box (Sicherungskasten) labels on 2026-12-16. Every breaker is type B; ratings below.

## What matters for the chai machine

| Fuse | Rating | Label | What it feeds |
|---|---|---|---|
| 19 | B16 (16 A) | Arbeitssteckdose Küche | Kitchen worktop sockets. The chai machine will plug in here. |
| 16 | B16 | Spülmaschine | Dishwasher, own circuit |
| 17 | B16 | Kühlschrank | Fridge, own circuit |
| 18 | B16 | Mikrowelle | Microwave, own circuit |
| 13-15 | B16, 3-phase | E-Herd Steckdose | Electric stove, own circuit |
| 22 | B10 (10 A) | Küche + Wohnzimmer Beleuchtung | Lights only |

Safety layer: two RCDs (FI 1 and FI 2, 40 A, 30 mA) and a main switch (Hauptschalter, 63 A).

## Power budget on fuse 19

- Fuse limit: 16 A × 230 V = about 3,680 W.
- Kettle 1,850 W (about 8 A) + hot plate up to 1,500 W (about 6.5 A) = about 14.5 A. Under 16 A, but with little margin.
- **Rule:** do not run the kettle (or toaster, air fryer, etc.) on the worktop sockets while the chai machine is heating.
- Good news: dishwasher, fridge, microwave and stove each have their own fuse, so they do not count against fuse 19.

## Assumption

We did not test socket by socket. We treat every worktop socket as being on fuse 19 (decision D4), so the rule above applies to all of them.
