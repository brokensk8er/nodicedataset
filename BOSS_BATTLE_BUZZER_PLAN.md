# Boss Battle — Buzzer Edition: Plan & Handoff

Status: **planning only, nothing built yet.** Decisions below were made in a planning chat (Dec 2026).
Next step in Claude Code: confirm the open questions, then build a prototype page.

---

## 1. Goal

Replace the phone-based player input with the **No Dice wireless buzzers**.
No audience phones, no client code arriving from phones. The fight runs on the show laptop
(lower spec, projected full screen).

## 2. Current state (what exists today)

All three files talk through Firebase Realtime DB at `nodice/encounters/dragon`.

| File | What it actually does (from reading the code) |
|---|---|
| `bossbattle.html` | **Player page on each phone.** Tap → coin flip (No Dice / Go Time) → Go Time subtracts 1 `dragonHP`. 2 s cooldown with clock-wipe sweep. Listens to `/ability` for boss effects (lockout, inferno, dodge, immune, slam) with banner + screen flash. Anonymous Firebase sign-in. |
| `boss.html` | **Projected backdrop** ("Dragon Lair"). Shows dragon HP, graphic, background, speech bubbles, ability effects, victory screen on `status === 'defeated'`. |
| `bosscontrol.html` | **DM control panel.** Spawn/reset boss, set HP / max HP, graphic, speech, fire abilities. |

> Note: `CLAUDE.md` describes `boss.html` as "player-facing" and `bossbattle.html` as "shared display".
> The code suggests the opposite (see table). Worth confirming with David and correcting `CLAUDE.md`.

### Known bugs in current `bossbattle.html` (only matter if the phone version stays in use)
1. **Lost hits under concurrency** — `get()` HP then `update()` HP-1 (≈ lines 296–321). Simultaneous hits overwrite each other. Fix: `increment(-1)` or `runTransaction`.
2. **Cooldown doesn't block the button** — `startCooldownTimer()` disables it, then lines 330–331 re-enable it immediately.
3. **Attacks continue after defeat** — no `status === 'defeated'` check.
4. **Clock skew** — `expiresAt` uses the controller's clock; use `.info/serverTimeOffset`.
5. **Stale slam on page load** — slam path has no expiry check.
6. Dead code: `authPanel`, commented auth-gated block, `activePlayers` writes.

## 3. Hardware / input (unchanged)

- 5 transmitters (ThingPulse ePulse Feather, ESP-NOW) → LILYGO T-Dongle-S3 receiver → **USB HID keystrokes F13–F17**.
- **No firmware change required.**
- To verify on hardware:
  - Does the receiver send **key-up** as well as key-down? (Needed for "hold" on the host button.)
  - Does Chrome on the show laptop report `event.key === 'F13'`…`'F17'`? (Expected yes on Windows/Linux — confirm once.)
  - Browser window must keep focus during the show → run Chrome in kiosk / full-screen.

## 4. Decisions so far

### Button mapping

| Button | Key | Role |
|---|---|---|
| 1 | F13 | **Host button** — tap: fire a dragon move now · double-tap: cancel incoming move · hold 2 s: pause (hold depends on key-up support) |
| 2 | F14 | Player — **Sword slash** |
| 3 | F15 | Player — **Fireball** |
| 4 | F16 | Player — **Arrow volley** |
| 5 | F17 | Player — **Lightning** |

- Keyboard keys `1`–`5` mirror F13–F17 for rehearsal without hardware.
- Mapping lives in a config block, not hard-coded.
- "Player buttons" = buttons 2–5 (use this term).

### Player buttons: all four are the same attack mechanically
- Press → coin flip → Go Time = 1 damage, No Dice = miss. Per-player cooldown.
- **Only the visuals differ** (for now). Distinct mechanics (defend / heal / special) were discussed and **parked**.
- Miss still plays the attack animation but it veers off / fizzles / gets swatted — every press gets a payoff.
- Hit: attack lands, dragon flinches/shakes, floating "-1" in that player's colour.

| Key | Attack | Colour | Animation idea |
|---|---|---|---|
| F14 | Sword slash | Red | Diagonal streak across the dragon |
| F15 | Fireball | Orange | Orb arcs up from player station, bursts on impact |
| F16 | Arrow volley | Green | 3–4 quick streaks thud in sequence |
| F17 | Lightning | Blue | Jagged bolt from top of screen + white flash |

### Simultaneous presses
- One central coin. Presses during a flip are **queued**, never dropped.

### Boss moves: page triggers them at random (weighted, tunable)
Per-move settings: `weight`, `duration`, `recharge`, `phase` (HP threshold).

| Move | Weight | Lasts | Recharge | Unlocks |
|---|---|---|---|---|
| Slam | 3 | next turn | 15 s | always |
| Dodge | 2 | 5 s | 20 s | always |
| Shield (immune) | 2 | 6 s | 25 s | always |
| Inferno | 2 | 8 s | 30 s | below 60 % HP |
| Lockout | 1 | 5 s | 40 s | below 40 % HP |

- Dragon acts every 15–30 s (random). 2 s "The dragon draws breath…" telegraph before each move.
- No same move twice in a row. Below 25 % HP: enrage (acts faster).
- Lockout can target a single player button (comedy beat) or all.
- Host button can override (fire / cancel / pause).
- All numbers in one settings block for post-rehearsal tuning.

### Screen layout (projector)
```
[ DRAGON  ················· HP bar ················· ]
                 ( coin, centre )
[ SWORD ] [ FIREBALL ] [ ARROWS ] [ LIGHTNING ]   ← player stations: icon, colour, cooldown sweep
```

## 5. Proposed architecture

- **One self-contained page** for the show laptop (new file, e.g. `bossbuzzer.html`), no Firebase, no network, works offline.
- Reuse from current code: coin flip animation, `coin-asset.js`, cooldown clock-wipe, ability banner/flash CSS, result lines, `styles.css` / theme.
- Separate the pieces so the engine is reusable for other bosses/scenes:
  - `config` — key map, player definitions (name, colour, attack sprite), boss move table, timings
  - `input` — keydown/keyup → player id / host gestures
  - `state` — boss HP, per-player cooldowns, active effect, coin queue
  - `boss AI` — weighted random move scheduler
  - `render` — DOM/CSS/canvas animations
- Keep it light: CSS transforms + sprite sheets, no heavy libraries (low-spec laptop).
- Open question: does `boss.html`/`bosscontrol.html` stay in the loop (e.g. for speech/background), or does the new page replace all three for the buzzer version?

## 6. Art sourcing (licenses checked Dec 2026 — re-verify the license file on download)

**Repo is public → only commit CC0 (or clearly redistributable) art.** "No redistribution" packs stay on the show laptop only.

### Dragon — no attribution
- **Cethiel – Dragon Fully Animated** (OpenGameArt, **CC0**) — idle, battle idle, 2 attacks, hurt, death, walk. Side view, likely painted. ~139 MB of 60 fps frames → must be downscaled / packed into a sprite sheet. https://opengameart.org/content/dragon-fully-animated
- **Monster Logix – Pixel Bosses** (OpenGameArt, **CC0**) — includes a dragon & rider; frame count unknown. https://opengameart.org/content/pixel-bosses-yes
- Alternative: a still battler image + code-driven shake/flash/flinch (how RPG Maker front-view battles work anyway).

### Effects — CC0, no attribution
| Attack | Source |
|---|---|
| Sword slash | pVFX Foundry Thirteen "Crescent Slash" — https://nerijs.itch.io/pvfx-foundry-thirteen · or tbbk sword slash — https://opengameart.org/content/pixel-art-sword-slash-effect |
| Fireball | Foozle Pixel Magic Effects — https://foozlecc.itch.io/pixel-magic-sprite-effects · Tornado Games magic pack — https://tornadogames.itch.io/magic-sparksattacks-for-the-devs |
| Arrows | **No CC0 found.** EaselEnchanter Super Arrows (credit optional, *no redistribution* → don't commit) — https://easelenchanter.itch.io/projectiles-spuer-arrow-projectiles · or draw in code |
| Lightning | pVFX Foundry Thirteen "Electric Impact" |
| Hit sparks | cs5475 Free Pixel Effects (CC0) — https://store.godotengine.org/asset/cs5475/free-pixel-effects/ |

### Excluded (attribution required) — usable only if a credit line is acceptable
- theartofnemo Free Dragon Pack #1 (RPG Maker MV/MZ sized) — https://theartofnemo.itch.io/free-dragon-pack-1
- theartofnemo Kamedran boss — https://anvilsoft.itch.io/free-rpg-dragon-boss-kamedran
- Blacky91 Dragon(-kin) Battler Set — https://blacky91.itch.io/dragon-battler-set

## 7. Open questions for David
1. Who holds the player buttons — four volunteers for the whole night, or passed around?
2. Can the party lose (needs party HP), or does the fight always end in a win?
3. Does the buzzer page replace `boss.html` + `bosscontrol.html`, or work alongside them?
4. Which dragon art (see §6)?
5. Hardware checks in §3 (key-up, F13–F17 in Chrome).

## 8. Suggested next steps
1. Hardware check: open a key-logger test page on the show laptop, press all five buttons, confirm keydown/keyup for F13–F17.
2. Download CC0 candidates → build a preview page (dragons side by side, each effect playing) to pick art by eye.
3. Prototype `bossbuzzer.html` with placeholder art: input → coin queue → HP → four attack animations.
4. Add the weighted boss-move scheduler + host button gestures.
5. Rehearse, tune numbers in the config block.
