# omega-media

Media files for Omega Console (a SillyTavern extension). Media only — no code.

| File | What |
| --- | --- |
| `journey-1.mp4` | Opening clip "The journey begins" (54 s · 1344×768 · H.264 + AAC) |
| `booth/forest_of_clock-25a2d5b7.mp3` | Pearl Haven booth song — "Forest of Clock" by ARForest · CC0 1.0 (Public Domain Dedication) · https://soundcloud.com/arforest/free-dl-forest-of-clock |
| `booth/lucid_trigger-07e416c2.mp3` | Mythic Atelier booth song — "Lucid Trigger" by Liq_mmry · CC0 1.0 (Public Domain Dedication) · https://opengameart.org/content/lucid-trigger |
| `rivalry/m*-<hash>.bin` (11 files) | Rivalry music — **sealed packs**: encrypted, they open only inside Omega Console. Licensed music (The Sakura Effect · Dalton Attig), licence held by xo.nara — not for download, playback outside the Console, reuse or redistribution. |
| `booth/xmas-m-de74f463.bin` | Evergreen booth song — **sealed pack**: encrypted, it opens only inside Omega Console. "Jolly Beats" by VOiD1 Gaming (Christmas Music Pack), used under its Game Asset License held by xo.nara — not for download, not for reuse, all rights reserved |
| `booth/hanabi-m-b1489150.bin` | Hanabi booth song — **sealed pack**: encrypted, it opens only inside Omega Console. "Year End Market" by wafusoundworks (WAFU Vol.51 — Japanese New Year Music Pack · https://wafusoundworks.itch.io/wafu-vol51-japanese-new-year-music-pack), free and royalty-free under its creator's licence |
| `skirmish/art-7429299f.bin` · `skirmish/snd-e488ab4d.bin` | Battle figures, effects and sounds — **sealed packs**: encrypted, they open only inside Omega Console. Figures: "Tiny RPG Character Asset Pack" by Zerie (https://zerie.itch.io/tiny-rpg-character-asset-pack) · effects: "PVFX Foundry" by Pixel VFX Studio (CC0 1.0) · sounds: "Pixel Combat" by Helton Yan — used under their licences held by xo.nara |
| `skirmish/bg-8be019a5.bin` | Battle backdrops — **sealed pack**: encrypted, it opens only inside Omega Console. Twelve side-view strips cut from "Nature Landscapes Free Pixel Art", "4 Free Seamless Nature Pixel Backgrounds" and "Free Winter Nature Pixel Game Backgrounds" by CraftPix.net (https://craftpix.net/file-licenses/) and from the parallax background pack by bongseng — used under their licences held by xo.nara |
| `skirmish/ico-73ebaefb.bin` | Battle item icons — **sealed pack**: encrypted, it opens only inside Omega Console. One sheet of 85 small icons (weapons, armour, charms, belt items) made from "HAS IconPack 1.2" by Aleksandr Makarov (@IknowKingRabbit · https://www.patreon.com/iknowkingrabbit), some recoloured or put together, and one icon from the 16 px item icons by glionox — used under their licences held by xo.nara |
| `skirmish/ico-28a44753.bin` | Battle item icons, the big set — **sealed pack**: encrypted, it opens only inside Omega Console. One sheet of 273 small icons (weapons, armour sets, charms, belt and thrown items), 256 of them made from "HAS IconPack 1.2" by Aleksandr Makarov (@IknowKingRabbit · https://www.patreon.com/iknowkingrabbit), some recoloured or put together, 15 from the 16 px item icons by glionox, and 2 drawn for the Console — used under their licences held by xo.nara |
| `skirmish/ico-52da7689.bin` | Battle item icons, the set with skills — **sealed pack**: encrypted, it opens only inside Omega Console. One sheet of 324 small icons (weapons, armour sets, charms, belt and thrown items, skills), 307 of them made from "HAS IconPack 1.2" by Aleksandr Makarov (@IknowKingRabbit · https://www.patreon.com/iknowkingrabbit), some recoloured or put together, 15 from the 16 px item icons by glionox, and 2 drawn for the Console — used under their licences held by xo.nara |
| `skirmish/ult-3b7014ab.bin` | Great battle effects — **sealed pack**: encrypted, it opens only inside Omega Console. 21 effect sheets of "PVFX Foundry" by Pixel VFX Studio (CC0 1.0), some with their light laid on another colour, and six drawn for the Console |

The Console fetches these files by their raw link, so never move, rename or delete a file while the Console points at it.
A new clip goes in as a new file. Booth songs carry the first 8 hex of their SHA-256 in the name; the Console checks size + SHA-256 before it plays them, so a changed song is always a new file.

© xo.nara — all rights reserved, except the CC0 songs above, which stay CC0 (credit to their creators). The sealed Rivalry music, the sealed Evergreen and Hanabi songs and the sealed battle packs stay under their own licences: all rights reserved, no reuse.
