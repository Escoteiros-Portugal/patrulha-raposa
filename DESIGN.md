# Patrulha Raposa · A Grande Jornada: game concept (MVP)

## Pitch
A side-scrolling cooperative platformer. The Fox Patrol (5 scouts) hikes through a forest to reach camp.
Each scout has one scout skill. The path is blocked by challenges that only that skill can solve.
Play solo (switch between scouts, the other 4 follow on AI) or with up to 5 local players (2 keyboards + gamepads, drop-in).
The patrol only "finishes" when **all five** reach camp. Nobody dies and there is no game over.

## Core loop
Walk → meet an obstacle → figure out *who* in the patrol can solve it → switch to that scout (Q) or call them (F) → do the task as a short arrow sequence (a "knot recipe") → the world changes (a bridge appears, a rock rolls, wasps calm down) → keep going.

## The patrol (placeholder names: rename in the `SCOUTS` array at the top of the script)
| Role | Skill | In-game use | Passive |
|---|---|---|---|
| Guia | Bordão (staff) | lever to move the rock | jumps 25% higher (reaches secret badges) |
| Sub-guia | Nós (knots) | rope bridge over the river | none |
| Cozinheiro | Fogo (fire) | campfire smoke calms the wasps | none |
| Guarda-material | Tenda (tent) | builds a shelter so the storm passes | none |
| Socorrista | Socorros (first aid) | bandages the injured hiker, who opens the gate | slowly restores ânimo (hearts) to nearby scouts |
| Everyone | Equipa (team) | 3+ scouts push the heavy log together | none |

## AI teammates (limited autonomy)
- They follow the nearest human in a trailing formation, jump over walls and small gaps, climb to platforms the leader is on, and stomp litter in front of them.
- **Safety first**: they stop at wide gaps, at wasp nests and before the storm, and crouch when the boar is near. If they get stuck or left behind, they "run to catch up": they reappear next to the leader's last safe spot.
- **Limited initiative**: when a challenge needs their skill, they show a bubble (skill icon + F). They only do it when called, and more slowly than a human (≈4.5 s).
- They gather by the heavy log when the leader gets close, because that task needs the whole team.

## Adversaries (non-violent)
- **Monstros de lixo** (litter blobs): jump on them to *recycle* them (counts toward a ♻ score). Touching them from the side costs one heart.
- **Vespas** (wasp nest): a zone that pushes you back. Solved with fire smoke.
- **Javali** (wild boar): charges back and forth in a tunnel. Crouch and stay still so it passes you by, as a scout learns to behave around wildlife.
- **Tempestade** (storm): wind pushes everyone back until the shelter is up.
- Rivers: falling in costs a heart and returns you to the last patrol flag.
- At 0 hearts ("ânimo") a scout goes back to rest at the flag. There is no game over.

## Scoring
Time, badges (★, 11 of them, some only reachable by the Guia), litter recycled (♻), falls into the river, rest stops.

## Ideas for after the MVP
- More knots (each with its own sequence), map and compass orienteering (fog section), Morse signals, swimming, cooking.
- Stacking scouts into a "human pyramid" for high ledges.
- A mischievous magpie that steals gear and must be lured back, and fog that needs a compass.
- Levels themed on the books: lookout tower ("Vigilantes da Floresta"), city game with codes ("Mistério no Jogo de Cidade").
- Touch controls for tablets.

---

## Asset spec (drop-in art)
Put PNGs (transparent background) in `assets/` and list their names, without `.png`, in `assets/manifest.json`:
```json
{"images":["scout_guia_idle","scout_guia_run1","tile_ground_top"]}
```
Any image that is missing falls back to the built-in placeholder drawing, so art can be added one piece at a time.

| File | Size (suggested) | Notes |
|---|---|---|
| `scout_<id>_idle/run1/run2/jump/crouch/action.png` | 96×128 | id = guia, subguia, cozinheiro, material, socorrista. Facing **right**, feet at bottom edge. Drawn 60 px tall in game. |
| `tile_ground_top`, `tile_ground`, `tile_platform`, `tile_water`, `tile_bridge`, `tile_rock`, `tile_gate`, `tile_log` | 64×64 | seamless tiles |
| `obj_knot`, `obj_knot_done` | 96×128 | post with coiled rope / tied |
| `obj_fire`, `obj_fire_lit` | 128×128 | stone fire ring, unlit / lit |
| `obj_staff` | 96×128 | staff wedged under a stone |
| `obj_hiker`, `obj_hiker_ok` | 112×128 | hiker sitting with a hurt ankle / standing with a bandage |
| `obj_tent`, `obj_tent_done` | 160×128 | folded tent bag with pegs / pitched tent |
| `obj_flag_off`, `obj_flag_on` | 80×160 | patrol pennant (bandeirola): grey / orange with fox |
| `obj_badge` | 64×64 | scout badge (fleur-de-lis) |
| `obj_camp` | 840×400 | camp scene: tents, flagpole, campfire |
| `enemy_trash1`, `enemy_trash2` | 72×64 | cute litter blob, 2 walk frames, facing **left** |
| `enemy_boar1`, `enemy_boar2` | 120×80 | wild boar, 2 run frames, facing **right** |
| `bg_sky`, `bg_far`, `bg_mid`, `bg_near` | 1920×1088 | parallax layers; far/mid/near with transparent sky, tileable horizontally |
