# omega-media

Media files for Omega Console (a SillyTavern extension). Media only — no code.

| File | What |
| --- | --- |
| `journey-1.mp4` | Opening clip "The journey begins" (54 s · 1344×768 · H.264 + AAC) |
| `booth/forest_of_clock-25a2d5b7.mp3` | Pearl Haven booth song — "Forest of Clock" by ARForest · CC0 1.0 (Public Domain Dedication) · https://soundcloud.com/arforest/free-dl-forest-of-clock |
| `booth/lucid_trigger-07e416c2.mp3` | Mythic Atelier booth song — "Lucid Trigger" by Liq_mmry · CC0 1.0 (Public Domain Dedication) · https://opengameart.org/content/lucid-trigger |

The Console fetches these files by their raw link, so never move, rename or delete a file while the Console points at it.
A new clip goes in as a new file. Booth songs carry the first 8 hex of their SHA-256 in the name; the Console checks size + SHA-256 before it plays them, so a changed song is always a new file.

© xo.nara — all rights reserved, except the CC0 songs above, which stay CC0 (credit to their creators).
