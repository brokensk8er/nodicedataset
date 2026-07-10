# Boss Battle — Current State

*Last refreshed: 2026-07-10, after commit `4bfcde9` (ability mechanics + docs).*

Boss Battle is a live, multiplayer "attack the dragon" encounter for show night. It's always the same three files working together (see `CLAUDE.md`):

| File | Role |
|---|---|
| `bossbattle.html` | Player-facing attack page. Anyone with the link can join — no sign-in required. |
| `boss.html` | The big-screen display. Phaser 4 scene: animated cave background, dragon sprite, segmented health bar, ability effects. |
| `bosscontrol.html` | DM/admin control panel. Sets HP, boss name/graphic, background, speech, and triggers abilities. Gated to `isAdmin: true` Firestore users. |

All three talk to each other only through Firebase Realtime Database — there's no server-authoritative game loop anymore (see "What changed" below).

---

## Architecture (as it actually runs today)

```
bosscontrol.html (DM, phone/laptop)
  → writes directly to nodice/encounters/dragon/*
  → HP, name, graphic, background, speech, ability{}

bossbattle.html (players, any phone)
  → client-side coin flip (50% base, modified by active ability)
  → on hit: reads dragonHP, writes dragonHP - 1 directly
  → listens to nodice/encounters/dragon/ability for effect banners

boss.html (the display, one instance, projector/TV)
  → listens to nodice/encounters/dragon/* for everything
  → animates HP bar, dragon sprite, ability flashes, victory screen
```

Every write is a direct client → Realtime DB write guarded only by `database.rules.json` (`auth != null`, plus type/enum validation). There is no Cloud Function in the hot path — `bosscontrol.html`'s "Spawn / Respawn Boss" button *tries* the `initializeEncounter` callable first and falls back to a direct write if it's unavailable (see `bosscontrol.html` line ~594). `functions/validateAttack.js` (`validateAttack`, `counterAttack`) is not called by anything anymore — the damage-per-hit and cooldown logic it implements now lives entirely client-side in `bossbattle.html`.

### Data model — `nodice/encounters/{encounterId}` (today: `dragon`)

| Field | Written by | Read by |
|---|---|---|
| `dragonHP`, `dragonMaxHP`, `status` | `bosscontrol.html` (HP controls, spawn), `bossbattle.html` (on hit) | `boss.html` |
| `name` | `bosscontrol.html` | `boss.html` |
| `graphic { type, value, label }` | `bosscontrol.html` (Identity shelf) | `boss.html` |
| `background` (theme key) | `bosscontrol.html` (Scene shelf) | `boss.html` |
| `speech { text, timestamp }` | `bosscontrol.html` (Speech shelf) | `boss.html` |
| `ability { id, name, icon, timestamp, effectType, expiresAt }` | `bosscontrol.html` (Abilities shelf) | `boss.html` **and** `bossbattle.html` |
| `activePlayers`, `recentAttacks`, `counterAttackLog` | — nothing writes these anymore | `boss.html` reads `activePlayers` for the player count |

Rules for all of the above live in `database.rules.json` under `nodice/encounters` and are current (they match the field names actually in use).

---

## Feature rundown

### `bosscontrol.html` — 5 shelves
- **Encounter** — set Max HP / current HP, reset to full, spawn/respawn.
- **Identity** — boss name, and a graphic picker (`BOSS_GRAPHICS` array). Emoji options ship today (dragon, lich, zombie, ogre, kraken, spider, troll, serpent, demon, wraith); there's a commented-out slot for image-based bosses.
- **Scene** — background picker: cave / volcano / ice / ruins / abyss / forest. These are **procedural Phaser gradients**, not art (see Pixel Art section).
- **Speech** — free-text speech bubble shown over the boss on the display.
- **Abilities** — 5 defined in `BOSS_ABILITIES`: Thunderous Roar (6s attack lockout), Ground Slam (doubles next cooldown), Inferno Breath (halves hit chance 15s), Shadow Step (attacks whiff, no damage, 8s), Void Shield (full damage immunity, 10s). Each can be fired manually or set to auto-fire on an interval (session-local — stops if the DM's tab closes).

### `bossbattle.html`
- Silent anonymous Firebase auth (no login UI) — opened to all visitors as of commit `f0e6416`. The commented-out sign-in-gated version is still in the file if you ever want it back.
- Coin-flip attack (ported visuals from `coinflip2.html`), WoW-style clock-wipe cooldown (2s normal, 5s after a Ground Slam).
- Reacts to whatever ability is currently active: lockout disables the button, inferno halves the hit chance, dodge/immune animate a hit that deals no damage.

### `boss.html`
- Phaser 4 scene: gradient cave background + ember/fog particles, dragon emoji/image with idle bob, segmented HP bar with a lagging "ghost" bar, floating damage numbers, screen shake on damage, low/critical-HP vignette.
- Boss name banner, speech bubble, and full-screen ability flash (color/shake themed per ability) — all driven by `bosscontrol.html` writes.
- Victory screen (skull + fanfare) on defeat, then redirects to `coinflip2.html`.

---

## What changed since the original build (for context)

The six original `BOSS_BATTLE_*.md` docs (HANDOFF/QUICKREF/CODE_REVIEW/DEBUG/MANUAL_SETUP) described a "Session 1" prototype: Cloud Functions as the authoritative damage engine, players writing to `recentAttacks` and a trigger validating and applying damage, `/encounters/encounter_001` at the DB root. That's not how it works today — the game moved to direct client writes under `nodice/encounters/dragon`, and `bosscontrol.html` (not in the original docs at all) became the primary DM interface. Those five docs have been removed since they'd actively mislead anyone deploying against the current code; anything still relevant is folded in above and in `BOSS_BATTLE_HANDOFF.md`.

---

## Known gaps / rough edges

- **Player count is always 0.** `boss.html` reads `activePlayers` for its top-left counter, but nothing in the live `bossbattle.html` path writes to `activePlayers` anymore (only the commented-out auth-gated version does). Either wire up a lightweight presence write or drop the counter.
- **`functions/validateAttack.js` (`validateAttack`, `counterAttack`) is dead code.** Nothing triggers it. `initializeEncounter` is the only callable still used, and only as a first attempt before falling back to a direct write. Worth deciding whether to delete `functions/` or repurpose it.
- **Single hardcoded encounter** (`dragon`). Fine for one boss at a time; would need a chooser in `bosscontrol.html` to run multiple.
- **Backgrounds are colors, not art** — see below.

---

## Pixel Art — backgrounds & boss characters

This is the next planned pass. Two different hooks, two different amounts of work:

**Boss characters — mostly ready.** `boss.html`'s `setDragonGraphic()` already supports `type: 'image'` (loads any URL into Phaser at runtime, sized to 200×200). `bosscontrol.html`'s `BOSS_GRAPHICS` array has a marked spot for this:
```js
// { id: 'art-dragon', label: 'Dragon', type: 'image', src: 'imgs/bosses/dragon.png' },
```
To add art: drop transparent PNGs in a new `imgs/bosses/` folder and add an entry per boss above the emoji fallbacks. No other code changes needed.

**Backgrounds — needs a small code change first.** `boss.html`'s `BACKGROUND_THEMES` (and `setBackground()`) only ever draw two-color gradients via Phaser `Graphics` — there is no image-loading path for backgrounds today, unlike the boss graphic. To use pixel art backgrounds we'll need to extend `setBackground()` to optionally load and display a full-bleed image (similar pattern to `setDragonGraphic`'s image branch), then point each `BOSS_BACKGROUNDS` entry at an asset instead of/alongside a gradient. Plan to do this together with sourcing the art rather than treating it as a drop-in.

Suggested asset targets once we're picking art:
- Backgrounds: one per theme (cave, volcano, ice, ruins, abyss, forest) — full-screen, safe to crop/cover since `boss.html` runs edge-to-edge.
- Boss characters: transparent PNG, roughly square, works at ~200×200 rendered size (the dragon emoji today sits at `fontSize: 200px`).
