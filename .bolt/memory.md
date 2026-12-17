# Project memory

## Product intent & audience

- Game project: "Battle-V" (aka "Marble Hall"), a retro first-person dungeon crawler inspired by Daggerfall (repo `feltonbeachman/Battle-V`).
- Goal: collaborative development and modification of this game.
- User granted broad creative autonomy ("make the game, finish it") — free rein to edit for coherence, fun, and polish.
- User wants authentic PS1-era constraints applied project-wide (lighting, materials, item presentation, hardware/software emulation, UI typography, output sharpness).
- User prefers minimal, plain UI text (no verbose descriptions next to buttons; gods described in one short line each).

## Brand personality & voice

- Collaborative, casual "working with you" tone; plain, friendly replies; honest about verification limits (e.g., can't playtest in this environment).

## Visual design & UX direction

- Retro 90s dungeon-crawler aesthetic (Daggerfall-like); authentic PS1 rendering norms.
- React + Three.js; town exploration, dungeons, shops, quests, spells, full inventory system.
- Lighting: no self-lit/bloom glow on props or items; everything shades with scene/torch lighting; no aura shells, halo sprites, or bloom. Faint tint + subtle shimmer ring on loot pickups only; very weak floor glow lights; dull iron/brass door handles.
- Typography: UI text uses Noto Sans JP (Hiragino/Yu Gothic fallbacks); Cinzel serif kept for title-screen headings.
- Hardware emulation module: vertex wobble, affine texture warping, internal 240p render resolution, 15-bit color quantization with ordered dithering; wired into renderer, resize handler, composer chain.
- Output sharpness: `image-rendering: pixelated` for hard 1:1 upscaled pixels.
- Character screen 3D doll gets the same PS1 treatment (flat torch-style lighting, vertex wobble, nearest filtering); rotate via drag.
- Shop item previews use the doll's builders and flat PS1 rendering; non-worn items use pickup models without glow aura.
- Shops (incl. taverns, temples) have an EXIT button in the top tab row; ESC and click-outside also close; no hint texts.
- Dungeon bazaar vendor stands back-to-wall until the shop is opened, then turns to face the player; reverts on close/rebuild.
- Warp transitions removed entirely: area changes are instant; warp shader and rush sound deleted. Mist tint and film grain remain.
- Dungeon exit stairs redesigned: flashing color-cycle lights removed; dark, still portal opening set into the archway stone; flanking torches burn at steady warm ember tone in all states (open, sealed, return). Reads as "a doorway out," not a light show.

## Decisions, constraints & rationale

- Repo installs and builds cleanly; game runs fully standalone (Gemini API referenced but never used, no key needed).
- Saves via browser local storage, kept intentionally.
- PSX style enforcer hooked into scene-rebuild choke point (`scene.ts`); clamps emissive/halo/light violations; logs `[psx-style] ...`. Exceptions: loot shimmer ring, stairs glow light, faint loot emissives. Materials shared between meshes; black-emissive materials skipped. Caps tightened to kill dungeon glow.
- "PALE RECKONER" renamed to "FOLLOWER" globally.
- Fixed pre-existing Vite 8 vs pinned esbuild conflict that blocked the test runner.
- Two pre-existing test failures (monster-balance simulation, dragon-form gear) remain; fixing not yet requested.
- Slow-motion bug fixed: watchdog had stamped `lastFrameTime` before computing delta; reordered timestamp after delta computation.
- No test script in this environment's copy; build (typecheck + compile) is the verification path.
- Door entry detection widened in `simulation.ts`: ENTER prompt triggers generously (works against walls / around corners).
- Skies are procedural only (gradients, sun, stars, clouds, fog bands); no hand-painted panoramic bitmaps. Custom mood skies offered on request.
- Code-generated textures/models/dungeon layouts possible; hand-painted raster art not.
- Burroughs-style flavor content added to rumor/street-chatter/tavern pools: Dr. Benway's clinic and junkyard cures, Nova Mob agents paying in film of people who never existed, cut-up prophets shuffling town edicts, the ugly spirit in the cistern, control agents paid in dead languages, "nothing is true and everything is permitted, but the bread still costs four copper."
- Game is in a shippable state; last polish gate is user playtesting of exit stairs and new dialogue.

## Open questions & assumptions

- Awaiting user walkthrough of new exit stairs and Burroughs dialogue (portal subtlety, dialogue repetition, flat-feeling dungeons).
- Removing the warp transition may have removed the freeze-fix pre-warm point; freeze may need a new pre-warm location.
- Whether tightened enforcer caps made loot too dim in deep dungeons — nudge back up offered.
- Wobble strength and dithering intensity are single easy-to-tune constants; 240p internal resolution may need raising if too chunky; no user reports yet.
- Awaiting confirmation that game speed is normal after the clock fix.
- Open offers: fix the two pre-existing test failures; add scenario launching via settings; build custom procedural skyboxes (awaiting a mood/scene request if wanted).