# Kanban — local board

Local task board for **zelda3d** (OoT3D / soh3d + MM3D / 2ship3d). **This markdown file IS the source
of truth** — no GitHub Issues. Add a card only when the user reports/requests something (same
USER-DRIVEN-ONLY rule as before: agent sweeps fix-in-session + journal, they do NOT create cards).
Move a card between columns as work progresses; delete it (or move to `done`) when the user confirms.

Screenshots for a card: attach in chat, or drop the file under `scratch/kanban/` (gitignored) and link
it here — we don't commit PNGs to the repo.

Columns: **todo · in-progress · in-review · needs-confirmation · blocked · done**

Card format: `- [#N] <title> — <notes / evidence link>`  (N = simple incrementing id you assign)

## todo

- [#208] Xbox/gamepad button glyphs — user does not like the current ones (2026-07-29). These are PC-native AI-generated art BY DESIGN (the user asked for them; there is no 3DS original and none should be ported) — this is purely an art-QUALITY task: make better glyphs. Scope is the four kXboxGlyph{A,B,X,Y}Png assets. Send the user before/after renders; it is his call, not a measurement.
- [#207] HUD has UNPORTED parts — the rupee counter icon is a custom AI-generated SVG that looks bad; user report 2026-07-29. "such as" implies OTHER elements are synthetic too, so the fix is not just the rupee: audit every HUD element for synthetic-vs-real-asset and port the real OoT3D artwork from the ROM for each. SCOPE EXCLUSION: the keyboard keycap/glyph atlas and the Xbox button glyphs are user-requested PC-native art with no 3DS original — they stay ours and are NOT part of this card (glyph quality is #208). Per the project rule, an asset gap is not an excuse to keep a hand-drawn stand-in.


## in-progress

- [#205] N64 HUD off the Fast3D INTERPRETER — **effectively complete**, awaiting user confirmation. Every HUD element is now drawn by our own quad renderer: item buttons, do-action/A button, heart row, magic meter, rupee + small-key counters, event timer, HBA score, C-Up/Navi, minimap image. The reported black-bar corruption is gone (it recurred on three separate elements — item discs, A button, C-Up — all the same shared-resident-tile + `bgScale` coupling, all removed by the conversion). Pass 6 added `G_ZELDA3D_HUDFLUSH` + `gSPZelda3DHudFlush`, which composites an element's quads at ITS point of interpreter execution and lifts the "[quote removed]" rule. **Deliberately still interpreter-drawn: the minimap's compass/position arrows and map-mark icons** — `gCompassArrowDL` is untextured 3D geometry under scale+RotateX+RotateY, so a quad cannot represent it and a rotated sprite would be a clone standing in for the real mechanism; they layer correctly over the native map, so this is a scope boundary, not visual debt. Tooling added along the way: REPL `nativehud 0|1` (same-frame A/B), `navicall 0|1`, `keycap`. Writeup `debug_journal/2026-07-28-hud-off-the-interpreter.md`; findings `docs/issues/0003-0005`.


## in-review

_(empty)_

## needs-confirmation

- [#201 e] Link: **sword on his back before he has picked it up** — **FIXED** `df06e4a4`, awaiting user confirmation. Root cause was a MISSING STATE, not a wrong mesh id: `sheathType` comes from the model group (derived from what Link is holding) and knows nothing about whether he owns a sword, so both N64 and OoT3D apply a second draw-time override suppressing the back-worn sword when the child has no Kokiri sword on B. We had the first half and not the override. RE'd end to end from OoT3D `0x004c70c4` — its fallback table at `0x0053c4b8` is byte-for-byte N64's two `(child, no sword)` rows in `sSheathWithSwordDLs` (`z_player_lib.c:212-223`), with `-1` as the draw-nothing sentinel and its Deku row's mesh id 13 matching our `LINK_MID(13)`. Two rules: SHEATH_18/19 swap to the fallback row only when `currentShield < PLAYER_SHIELD_HYLIAN` (so a child with Hylian/Mirror keeps normal back geometry); SHEATH_16/17 draw nothing. **Evidence** (frozen logic+camera): control 21 px, test 696 px of which 524 is the B-button HUD icon and 160 is Link's body at x[353..393] y[117..194]; the gold sword hilt vanishes while the Deku shield stays (`scratch/screenshots/fz_sword.png` vs `fz_nosword.png`). New REPL primitive `bitem` (`ed84020a`) drives the state. Writeup `oot3d-decomp/docs/player_draw_impl_located.md`; frontier `player.mesh-id-selection`. NOTE: verified by forcing the B item; the stronger check is a real save from before the sword is collected.

- [#206] Link has NO SHADOW — **FIXED** (`z_player.c` Player_Draw). Root cause: the replaced OoT3D draw skips the N64 limb walk, and that walk (`Player_PostLimbDrawGameplay` → `Actor_SetFeetPos`) is the ONLY writer of `shape.feetPos`, which `ActorShadow_DrawFeet` places the per-foot shadows from. Fix = the proven collider remedy (#107/#108): re-run `Player_DrawImpl` under `gZelda3dColliderPass` for its side effects, then rewind `polyOpa.p`/`polyXlu.p` so no N64 geometry renders. **Evidence** (like-for-like: same Link pos (-68,-79,941), same `acam 120 z` eye, settled frame): ground patch below the boots 370,288-440,302 went (85.0,102.9,29.9) → (74.2,87.5,24.9) — green −15%; visible contact shadow in `scratch/screenshots/shadow206_{before,after}_zoom.png`. Findings `docs/issues/0007`.

- [#203] PC-native keyboard UI/UX — item bar on 1/2/3 + HUD badges that read the LIVE binding — DONE 2026-07-28, awaiting user confirmation. Two real defects behind "[quote removed]": (1) the three C-button ITEM SLOTS were bound to the arrow keys (emulator-with-a-keyboard, not a PC game) — **input scheme v3** moves them to `1`/`2`/`3`, puts C-Up (first-person look / Navi, not an item slot) on `C`, and leaves the arrow keys unbound for the mouse-look pass; existing configs re-migrate via the scheme-version bump. (2) the keyboard HUD badges were four PNGs with the key letters drawn INTO the SVG artwork, so the B badge read **"C"** while `BTN_B` had been **F** for months and rebinding changed nothing on screen — the badge is now composited at runtime from the live ControlDeck (`input/zelda3d_keymap.cpp` + `Zelda3D_KeyCapTex`), widening the keycap by 9-slice for multi-character labels. Evidence: HUD shows `1`/`2`/`3` + `F` (`scratch/screenshots/kbdbadge_after_zoom.png`); REPL `keycap` reads back `B='F' C-Left='1' C-Down='2' C-Right='3' | C-Up='C'` from the live binding; injecting scancode 2 logs `appliedToPad=1` and takes Link to `upper=nml_carryB_wait`/`st1=0x800` (item actually raised, `scratch/screenshots/bomb_after_zoom.png`); widened caps `scratch/screenshots/keycap_sheet.png`; gamepad badges unaffected. Writeup `debug_journal/2026-07-28-pc-native-keyboard-item-bar.md`, finding `docs/issues/0002-*`. **Left open on purpose:** a keyboard-first bindings PAGE in the RmlUi menu — rebinding already works through the existing input editor and the HUD now follows it live, so that belongs with RmlUi Phase 2 input/nav rather than bolted on here.

- [#201 d] Link's face does not react during the yawn/stretch fidget — FIXED `54d81f7e`, awaiting user confirmation. Root cause: the facial channel was never ported for the PLAYER (every NPC had it). THE FACE IS PART OF THE ANIMATION: each of Link's 582 `boy/anim/<clip>.csab` has a sibling `<clip>.faceb` — an undocumented Grezzo step-keyframe track of (frame, eyeIdx, mouthIdx), RE'd from the retail ROM (`"fkb"` + u8 ver + u16 keyCount + keys; 0xFF = hold). It is Grezzo's re-encoding of the data N64 hides in the animation's fake limb 22. Indices select a TexturePalette CMAB frame on one eye + one mouth material (child mat 14/15, adult 16/17 — 8 eye / 4 mouth, exactly N64's `sEyeTextures`/`sMouthTextures`). The yawn is `wait_typeD_20f`: eye 7 (squeezed shut) f19–38, mouth 3 (wide open) f36–78. Verified: REPL `linkface` reproduces the ROM track exactly, and the FULL user path — stretch firing naturally at Link's House with no forcing, face animating through it. Also found: STRETCH only fires when `curRoom.behaviorType2 >= 4` (only 45 of 724 rooms qualify; Kokiri Forest is 0, which is why earlier capture attempts never saw it). Left open deliberately: the `shape.face` scripted-face fallback (damage/cutscene faces).

- [#204] Ladder climb: Link floats up on mount and warps down each anim cycle — FIXED `ff3d24df`, awaiting user confirmation. Root motion was applied twice (engine consumed the root delta into world.pos AND the CSAB draw sampled the same track). Now pinned per `movementFlags`, mirroring N64 `SkelAnime_UpdateTranslation`. Measured: clip-boundary jumps +21.7/+24.2/+22.8 world units -> ZERO, ascent monotonic. Clip: `scratch/screenshots/climb_after_fix.mp4`.

- [#201 a/b/c] Link walk vibration + door-exit slide + climb warp-up — FIXED 2026-07-23 (uncommitted working tree), awaiting user confirmation. Root causes: (a)+(c) the per-frame min-vertex feet-grounding draw anchor (replaced by the RE'd age root-translation scale 0.64 + the missing `shape.yOffset*scale.y` draw term); (b) scripted auto-walk (door exit / entrance walk-in) drives the legs via unk_868 while the named anim stays idle — selection now follows the leg driver. Evidence: `scratch/screenshots/{walk_jitter_before,walk_jitter_after,door_exit_after}.mp4`; numbers in `debug_journal/2026-07-23-link-movement-three-bugs.md` (walk vertical noise 0.9→0.000 units, climb-clip teleport 16.7→0 units, door walk-out now plays nml_walk_free). Known residual: real ladder-grab climb not yet reproducible headless (frontier `player.draw-anchor` gaps).

- [#201 c2] LADDER/wall climbing plays the IDLE pose — FIXED 2026-07-23 (uncommitted working tree), awaiting user confirmation. Root cause: the ENTIRE `gPlayerAnim_clink_*` (CHILD-only) anim namespace was invisible to `tools/gen_player_animmap.py`, which scanned only `gPlayerAnim_link_*` — so every child climb clip resolved to NULL and fell back to `ZELDA3D_LINK_IDLE_CSAB`. A vine/wall climb (`actionVar1 = (wallFlags & 8) ? 2 : 0` = 0) is 100% `clink_` clips; a real ladder (=2) animates its rungs from the shared `Fclimb_*` but takes its top/bottom DISMOUNTS from `clink_climb_endA*/endB*` — both idle before. Not an anchor bug (that was (c)) and not a playhead bug. Fix: generator now scans both namespaces (`cl_` prefix for the child twins) + its stale output path repointed at `tables/`; +36 rows, no existing row altered. Live AFTER: `cl_nml_climb_startA -> cl_nml_climb_upL -> cl_nml_climb_upR -> cl_nml_climb_endBR`, all `(unmapped)` before. Evidence: `scratch/screenshots/{climb_before,climb_after}.mp4` (+ `*_zoom.png` filmstrips, same camera/approach); writeup `debug_journal/2026-07-23-ladder-climb-child-anim-namespace.md`. New reusable repro: `tools/ladder_repro.py` (closes the recorded "[quote removed]" tooling gap).

- [#202] Remove the custom UI/HUD, restore the native HUD — DONE `c6daa4d4`, awaiting user confirmation. Custom PC/Vulkan HUD + the 6-slot hotbar deleted (the hotbar was suppressing the native C-button/D-pad cluster and clobbering `buttonItems[0]` every frame). Native HUD verified live: `scratch/screenshots/hud_verify2.png`. Keyboard/gamepad glyphs kept and still rendering.

_(empty)_

## blocked

_(empty)_

## done

_(empty)_
