# Project Notes for Claude

## Terminology

### "Boss Battle"
When the user refers to the **boss battle** feature or function, it always involves all three of these files working together:

- `boss.html` — the player-facing boss encounter page
- `bosscontrol.html` — the DM/admin control panel for the boss
- `bossbattle.html` — the shared battle display/board

Any task, review, or change related to "boss battle" should consider all three files as a unit.

## TODO

### Background Images for Boss Battle
Source and export at least 8 pixel-art background images from native video game spritework.
Store finished files in `imgs/backgrounds/` as PNGs at native resolution (Phaser scales via nearest-neighbor).

Suggested scene variety (at minimum):
- Cave / dungeon
- Volcano / lava lair
- Ice cavern
- Ruined temple
- Void / abyss
- Dark forest
- Castle / throne room
- Underwater / deep sea

Once images are ready, wire them into the boss battle background system
(remove the current CSS gradient + Phaser-drawn cave art — see conversation notes for implementation plan).
