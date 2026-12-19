# Super Mario 64 (US) patches and GameShark codes

Made on the Mac and in cloud sessions. The main copy is the gist; a copy
is in `cheats/sm64_hacks.md` on the `cheat-hunt` branch of `vhstrace/sm64`,
with each patch's C change in `cheats/patches/<slug>.diff`. The Mac builds
them into BPS patches. Newest entry last.

## Start a new game with 99 lives

**Source diff:** `cheats/patches/start-with-99-lives.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:22:12

**Mechanism:** `init_mario_from_save_file()` in `src/game/mario.c` sets the life count
each time a save file is loaded:

```c
gMarioState->numLives = 4;
```

The patch sets it to `99` instead. Ported from the Zelda cheat "Start a
new game with the maximum number of keys".

**Evidence:** `numLives` is an `s8` in `struct MarioState` (`include/types.h`), so 99
fits. `update_hud_values()` in `src/game/level_update.c` caps lives at
100, so the HUD shows 99 without trouble. `git apply --check cheats/patches/start-with-99-lives.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- It runs on every file load, not only for a new file: every time you
  pick a file from the file select, you start with 99 lives.
- 1-ups still add lives, up to the usual cap of 100.

## Mario never loses a life

**Source diff:** `cheats/patches/never-lose-a-life.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:22:42

**Mechanism:** The four death-exit actions in `src/game/mario_actions_cutscene.c`
(`act_death_exit`, `act_unused_death_exit`, `act_falling_death_exit` and
`act_special_death_exit`) each take a life when Mario lands outside the
painting:

```c
m->numLives--;
// restore 7.75 units of health
m->healCounter = 31;
```

The patch deletes the four `m->numLives--;` lines. Mario still dies and
is thrown out of the course, but the life count never goes down. Ported
from the Zelda cheat "Link cannot die".

**Evidence:** `grep -rn "numLives--" src/` finds only these four lines. The game-over
checks in `level_trigger_warp()` (`src/game/level_update.c`,
`if (m->numLives == 0)`) can then never be true. `git apply --check cheats/patches/never-lose-a-life.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- Mario still dies and loses his place in the course. Only the life
  count is kept.
- Game over can no longer happen.

## Enemies do no damage

**Source diff:** `cheats/patches/enemies-do-no-damage.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:23:12

**Mechanism:** `take_damage_from_interact_object()` in `src/game/interaction.c` adds
the touching object's damage to the hurt counter:

```c
m->hurtCounter += 4 * damage;
```

The patch makes it `0 * damage`, so nothing is added. Enemy hits go
through this function: `interact_shock` and `interact_snufit_bullet`
call it directly, and `take_damage_and_knock_back()` (used by
`interact_damage`, `interact_mr_blizzard`, `interact_hit_from_below`,
`interact_bounce_top` and `interact_clam_or_bubba`) calls it too. Ported
from the Zelda cheat "Blue Lynels barely hurt you".

**Evidence:** Other `hurtCounter +=` lines found with grep: lava
(`check_lava_boost`, `interaction.c`), fall damage
(`mario_actions_airborne.c`), burning (`mario_actions_automatic.c`,
`mario_actions_cutscene.c`). The patch does not touch these. `git apply --check cheats/patches/enemies-do-no-damage.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- Fall damage, lava, drowning and falling out of the level still hurt
  or kill Mario.
- Flames still hurt: `interact_flame()` sets Mario on fire, and the
  burning actions do the damage.
- Mario is still knocked back and still flashes after a hit.

## The Wing Cap lasts four times as long

**Source diff:** `cheats/patches/wing-cap-lasts-4x-longer.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:23:42

**Mechanism:** `interact_cap()` in `src/game/interaction.c` sets the timer for a cap
taken from a block:

```c
case MARIO_WING_CAP:
    capTime = 1800;
```

The patch changes `1800` (60 seconds) to `7200` (4 minutes). Ported from
the Zelda cheat "Bait lasts about three times as long".

**Evidence:** `capTime` is a `u16`, so 7200 fits. The timer counts down in
`update_and_return_cap_flags()` (`src/game/mario.c`). `git apply --check cheats/patches/wing-cap-lasts-4x-longer.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- The Wing Cap that Mario starts with in Tower of the Wing Cap is set
  in `set_mario_initial_cap_powerup()` (`level_update.c`, 1200) and is
  not changed.
- Collecting a star that exits the course still ends the cap.

## The Metal and Vanish Caps last four times as long

**Source diff:** `cheats/patches/metal-and-vanish-caps-last-4x-longer.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:24:12

**Mechanism:** `interact_cap()` in `src/game/interaction.c` sets the timer for both caps
to 600 frames (20 seconds):

```c
case MARIO_VANISH_CAP:
    capTime = 600;
...
case MARIO_METAL_CAP:
    capTime = 600;
```

The patch changes both to `2400` (80 seconds).

**Evidence:** Exactly two `capTime = 600;` lines in `interaction.c`, both in
`interact_cap()`. `git apply --check cheats/patches/metal-and-vanish-caps-last-4x-longer.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- The caps Mario starts with in the Cavern of the Metal Cap and the
  Vanish Cap level (`set_mario_initial_cap_powerup()`, `level_update.c`)
  are not changed.

## Caps never run out

**Source diff:** `cheats/patches/caps-never-run-out.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:24:42

**Mechanism:** `update_and_return_cap_flags()` in `src/game/mario.c` counts the cap
timer down every frame unless Mario is reading or in a cannon:

```c
if ((m->capTimer <= 60)
    || ((action != ACT_READING_AUTOMATIC_DIALOG) && (action != ACT_READING_NPC_DIALOG)
        && (action != ACT_READING_SIGN) && (action != ACT_IN_CANNON))) {
    m->capTimer -= 1;
}
```

The patch changes `||` to `&&`. Now the timer only counts down once it is
at 60 or less. A normal cap timer starts at 600 or more, so it never
counts down.

**Evidence:** Places that still end a cap, because they set the timer to 60 or less:
collecting a star that exits the course (`interact_star_or_key()`,
`capTimer = 1`) and the ending cutscene (`mario_actions_cutscene.c`,
`capTimer = 60`). `init_mario()` sets `capTimer = 0` on every level or
area load. `git apply --check cheats/patches/caps-never-run-out.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- The cap lasts until you collect a star that exits the course, die,
  or leave the level.
- The cap music keeps playing for as long as the cap lasts.
- Stacks with the two "lasts four times as long" patches, which then do
  nothing.

## The 100-coin star appears at 50 coins

**Source diff:** `cheats/patches/100-coin-star-at-50-coins.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:25:12

**Mechanism:** `interact_coin()` in `src/game/interaction.c` spawns the 100-coin star
when a coin takes the count from below 100 to 100 or more:

```c
&& m->numCoins - o->oDamageOrCoinValue < 100 && m->numCoins >= 100) {
    bhv_spawn_star_no_level_exit(STAR_INDEX_100_COINS);
```

The patch changes both `100`s to `50`. Ported from the Zelda cheat
"Guaranteed drops kick in five times sooner".

**Evidence:** `COURSE_IS_MAIN_COURSE` still limits it to the 15 main courses. `git apply --check cheats/patches/100-coin-star-at-50-coins.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- Reaching 100 coins no longer spawns a second star.
- The coin score saved with the star is whatever you have when you
  touch it.

## Mario runs twice as fast

**Source diff:** `cheats/patches/mario-runs-twice-as-fast.diff`
**Changes:** the C change moves code (data moves by 16 bytes), so no word list. `mario-runs-twice-as-fast.bps` is 145,071 bytes.
**Recorded:** 2026-11-11 02:25:42

Tags: `demo-ready` `play-start` `video-ready` `curated`

**Mechanism:** `update_walking_speed()` in `src/game/mario_actions_moving.c` sets a
target speed from the stick (at most 32), accelerates toward it with
`1.1f - forwardVel / 43.0f` (which stops near 43), and caps the speed at
48:

```c
targetSpeed = m->intendedMag < maxTargetSpeed ? m->intendedMag : maxTargetSpeed;
...
m->forwardVel += 1.1f - m->forwardVel / 43.0f;
...
if (m->forwardVel > 48.0f) {
    m->forwardVel = 48.0f;
```

The patch doubles the target speed (up to 64), changes `43.0f` to
`86.0f` so acceleration does not stop early, and raises the cap from 48
to 64. Ported from the Zelda cheat "Link walks much faster".

**Evidence:** Only walking and running use `update_walking_speed()` (called from
`act_walking()`). `perform_ground_step()` (`mario_step.c`) moves in four
quarter-steps, so 64 is 16 units per step. `git apply --check cheats/patches/mario-runs-twice-as-fast.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Tested by the user in RetroArch (Mupen64Plus-Next) on 2026-11-10: works.
- Long jumps still cap at 48 (`set_mario_action_airborne()`,
  `mario.c`), so a long jump from a full run is slower than the run.
- Slow (`SURFACE_SLOW`) floors still have a lower target, now 48.
- At this speed Mario may run off ledges and into walls more easily.
  Wall collisions at speed 64 are not checked.

## Star doors and the endless stairs need no stars

**Source diff:** `cheats/patches/star-doors-need-no-stars.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:26:12

**Mechanism:** `interact_door()` in `src/game/interaction.c` opens a star door only if
the save file has enough stars:

```c
if (numStars >= requiredNumStars) {
```

The patch makes it `numStars >= 0`, which is always true.

The endless stairs to Bowser in the Sky are not a door. `check_instant_warp()`
in `src/game/level_update.c` skips the stairs' warp-back floor only with
70 stars:

```c
if (gCurrLevelNum == LEVEL_CASTLE
    && save_file_get_total_star_count(...) >= 70) {
    return;
```

The patch makes it `>= 0`. `play_infinite_stairs_music()` in
`src/game/sound_init.c` plays the stairs music while
`gMarioState->numStars < 70`; the patch makes it `< 0` so the music stops
too. Ported from the Zelda cheat "Level 9's entrance opens with no
Triforce pieces".

**Evidence:** The star-door behaviour files do not check stars themselves
(`grep numStars src/game/behaviors/star_door.inc.c` finds nothing). `git apply --check cheats/patches/star-doors-need-no-stars.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- The key doors (basement and upstairs) still need the Bowser keys;
  see `interact_warp_door()`.
- The star-door dialog ("you need X stars") can no longer appear.

## Yoshi is on the castle roof without 120 stars

**Source diff:** `cheats/patches/yoshi-on-the-roof-without-120-stars.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:26:42

**Mechanism:** `bhv_yoshi_init()` in `src/game/behaviors/yoshi.inc.c` removes Yoshi
unless the file has 120 stars:

```c
if (save_file_get_total_star_count(...) < 120
    || sYoshiDead == TRUE) {
    o->activeFlags = ACTIVE_FLAG_DEACTIVATED;
```

The patch changes `< 120` to `< 0`, which is never true.

**Evidence:** `sYoshiDead` is set when Yoshi jumps off the roof after you talk to
him, and cleared by `set_yoshi_as_not_dead()` (`src/game/obj_behaviors.c`)
on file select. So he still leaves after one talk, until you pick a file
again. `git apply --check cheats/patches/yoshi-on-the-roof-without-120-stars.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- The roof is normally reached by the cannon behind the grate, which
  also needs 120 stars. Use "The castle grounds cannon grate is always
  open", or fly up with the Wing Cap.
- Talking to Yoshi gives 100 lives and the triple-jump flag as usual.

## The castle grounds cannon grate is always open

**Source diff:** `cheats/patches/cannon-grate-always-open.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:27:12

**Mechanism:** `bhv_castle_cannon_grate_init()` in
`src/game/behaviors/castle_cannon_grate.inc.c` removes the grate over the
castle-grounds cannon once the file has 120 stars:

```c
if (save_file_get_total_star_count(...) >= 120) {
    o->activeFlags = ACTIVE_FLAG_DEACTIVATED;
```

The patch changes `>= 120` to `>= 0`, so the grate is always removed.

**Evidence:** This is the whole function. `git apply --check cheats/patches/cannon-grate-always-open.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- Combine with "Yoshi is on the castle roof without 120 stars" to meet
  Yoshi early.

## MIPS appears with no stars

**Source diff:** `cheats/patches/mips-appears-with-no-stars.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:27:42

**Mechanism:** `bhv_mips_init()` in `src/game/behaviors/mips.inc.c` shows MIPS for his
first star at 15 stars and his second at 50:

```c
if (save_file_get_total_star_count(...) >= 15
    && !(starFlags & ...MIPS_STAR_1)) {
...
else if (save_file_get_total_star_count(...) >= 50
         && !(starFlags & ...MIPS_STAR_2)) {
```

The patch changes both to `>= 0`. MIPS gives his first star, then his
second, without any stars needed.

**Evidence:** MIPS is still removed once both of his stars are collected. `git apply --check cheats/patches/mips-appears-with-no-stars.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- MIPS is in the castle basement, so you still need the first Bowser
  key (or the basement door unlocked) to reach him.

## Dialog pages turn instantly

**Source diff:** `cheats/patches/dialog-pages-turn-instantly.diff`
**Changes:** not built yet
**Recorded:** 2026-11-11 02:28:12

**Mechanism:** SM64 prints a whole page of text at once, so the slow part is the page
scroll. `render_dialog_entries()` in `src/game/ingame_menu.c` scrolls the
text up by `linesPerBox * 2` each frame until it reaches
`linesPerBox * DIAG_VAL1`:

```c
case MENU_STATE_DIALOG_SCROLLING:
    gDialogScrollOffsetY += dialog->linesPerBox * 2;
```

`DIAG_VAL1` is 16 on US, so a page takes 8 frames. The patch adds
`dialog->linesPerBox * DIAG_VAL1` instead, so the next page shows on the
next frame. Ported from the Zelda cheat "Fastest possible NPC text".

**Evidence:** `DIAG_VAL1` is defined just above the function (16 for US and EU, 20
for JP and SH). The test that ends the scroll is
`gDialogScrollOffsetY >= dialog->linesPerBox * DIAG_VAL1`, so it is met
after one frame on every version. `git apply --check cheats/patches/dialog-pages-turn-instantly.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Not built. The Mac fills in **Changes:** (the ROM bytes) after it
  builds the patch.
- The box still spins open and closed at the normal speed.
- You still press A or B for each page.

## Superhot mode: time moves only while the controller is active

**Source diff:** `cheats/patches/superhot-mode.diff`
**Changes:** the C change moves code, so no word list. `superhot-mode.bps` is 157,542 bytes.
**Recorded:** 2026-11-11 02:43:53

Tags: `demo-ready` `play-start` `video-ready`

**Mechanism:** `play_mode_normal()` in `src/game/level_update.c` runs once
per frame during play. It counts up the course timer and then updates
every object:

```c
if (sTimerRunning && gHudDisplay.timer < 17999) {
    gHudDisplay.timer++;
}

area_update_objects();
```

The patch wraps both in a test of controller 1:

```c
if (gPlayer1Controller->buttonDown != 0 || gPlayer1Controller->stickMag > 0.0f) {
```

So the world moves only on frames when any button is held (A, B, Z,
Start, L, R, C buttons or the D-pad) or the analog stick is pushed. With
no input, everything stands still. Ported from the Zelda cheat "Time
moves only while a button is held", with the analog stick added.

**Evidence:** Mario is an object too: `bhvMario` (`data/behavior_data.c`)
calls `bhv_mario_update()` (`object_list_processor.c`), which runs
`execute_mario_action()`. So `area_update_objects()` moves Mario and
every other object. `adjust_analog_stick()` (`src/game/game_init.c`) sets
`stickX` and `stickY` to 0 when the raw stick is within 7 of center, so
`stickMag` is 0 inside the dead zone and above 0 outside it. The stick
counts as soon as it leaves the dead zone. `buttonDown` is the
held-buttons mask in `struct Controller` (`include/types.h`).
`git apply --check cheats/patches/superhot-mode.diff`
passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Tested by the user in RetroArch (Mupen64Plus-Next) on 2026-11-10: works.
- This patch adds code, so every function after `play_mode_normal()` in
  `level_update.c` moves. That is fine for a BPS, but it may not combine
  cleanly with other patches made as ROM bytes.
- Still running with no input: the camera (`update_camera()`), the HUD,
  warps and fades already started, the pause check, music and sound, and
  anything driven by `gGlobalTimer` (some animated textures and effects).
- Only controller 1 counts.
- A stick that drifts past the dead zone keeps time running.
- Demos on the title screen feed their own input to controller 1, so
  they run as usual.

## Level songs play on the wrong instruments

**Source diff:** `cheats/patches/level-songs-on-the-wrong-instruments.diff`
**Changes:** the C change adds code to `audio_init()`, so code moves. No word list. `level-songs-on-the-wrong-instruments.bps` is 89,546 bytes.
**Recorded:** 2026-11-11 05:46:33

**Mechanism:** `audio_init()` in `src/audio/load.c` loads the music
table, one entry (ROM offset and length) per track number:

```c
gSeqFileHeader = soundAlloc(&gAudioInitPool, size);
audio_dma_copy_immediate((uintptr_t) data, gSeqFileHeader, size);
alSeqFileNew(gSeqFileHeader, data);
```

A second table, `gAlBankSets`, picks the instrument banks for each track
number (`get_missing_bank()` and `load_banks_immediate()` in
`load.c`, and the bank-switch commands in `seqplayer.c`). The patch
rotates the song entries of the 7 main level tracks right after
`alSeqFileNew()`, and leaves `gAlBankSets` alone:

| Track number (instruments) | Now plays the song of |
|---|---|
| 03 grass (bank 22) | 05 water |
| 05 water (bank 13) | 08 snow |
| 08 snow (bank 0B) | 0A spooky |
| 0A spooky (banks 10, 21) | 0C underground |
| 0C underground (bank 15) | 06 hot |
| 06 hot (bank 0F) | 09 slide |
| 09 slide (bank 0D) | 03 grass |

So Bob-omb Battlefield plays the Jolly Roger Bay song on the grass
instruments, and so on. The order follows the courses where each track
is first heard (BoB, JRB, CCM, BBH, HMC, LLL, then the slide). The
user asked for the wrong-instrument sound on purpose.

**Evidence:** `sequence_dma_immediate()` and `sequence_dma_async()`
(`load.c`) read only `gSeqFileHeader->seqArray[seqId]`, and the swap
runs before any track loads, so every load sees the rotated table.
Instrument numbers past the end of a bank are clamped
(`get_instrument()`, `seqplayer.c`, US branch), and drum numbers too
(`seqplayer.c` layer code), so a song can't read past a bank. Track
numbers are from `include/seq_ids.h`; banks from `sound/sequences.json`.
`git apply --check cheats/patches/level-songs-on-the-wrong-instruments.diff`
passes against `master`. Built; the BPS applied to the original ROM
matches the build.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Only the 7 level tracks change. The castle, title, menus, Bowser,
  Koopa Road and event jingles play as before.
- Some songs may be quiet or missing parts, where they ask for an
  instrument number the other bank doesn't have (it plays the bank's last
  instrument instead).
- The spooky track's two banks: songs moved onto the other tracks can
  switch banks with seq commands. A switch to a bank the track doesn't
  have picks some other loaded bank or does nothing. Not checked by ear.
- Each level keeps its own default volume (`sBackgroundMusicDefaultVolume`
  in `external.c`), so some songs may be louder or quieter than normal.

## Skip the Super Mario 64 logo and the Mario head at power on

**Source diff:** `cheats/patches/skip-the-logo-and-mario-head-at-power-on.diff`
**Changes:** `ROM 0x00108A24: 00269EA0 → 002A6120` + `ROM 0x00108A28: 0026A3A0 → 002A65B0`
(the `EXECUTE` ROM start and end in `level_script_entry`; the entry word
`0x14000000` is the same for both scripts). Built 2026-11-15.
**Recorded:** 2026-11-15 18:18:46

Tags: `utility`

**Mechanism:** This replaces "Skip the Super Mario 64 logo at power
on", which started the game on the Mario head screen. This one skips
both the zooming "SUPER MARIO 64" logo and the Mario head screen, so the
game starts on the file select screen.

At power on, `level_script_entry` (`levels/entry.c`) runs:

```c
EXECUTE(/*seg*/ 0x14, /*script*/ _introSegmentRomStart, /*scriptEnd*/ _introSegmentRomEnd, /*entry*/ level_intro_splash_screen),
```

`level_intro_splash_screen` (`levels/intro/script.c`) shows the logo,
then runs `level_intro_mario_head_regular`. When Start is pressed there,
`intro_regular()` (`src/menu/title_screen.c`) returns 100, and the head
script jumps to `script_intro_L1`, which runs
`EXIT_AND_EXECUTE(/*seg*/ 0x14, _menuSegmentRomStart, _menuSegmentRomEnd, level_main_menu_entry_1)`,
the file select. The patch makes the entry script run that file select
script at once:

```c
EXECUTE(/*seg*/ 0x14, /*script*/ _menuSegmentRomStart, /*scriptEnd*/ _menuSegmentRomEnd, /*entry*/ level_main_menu_entry_1),
```

and adds `#include "levels/menu/header.h"` to `entry.c` for
`level_main_menu_entry_1`.

**Evidence:** `level_main_menu_entry_1` (`levels/menu/script.c`) does its
own `INIT_LEVEL`, Goddard load, `LOAD_MIO0` of the menu segment 7 and
behavior load, and starts `SEQ_MENU_FILE_SELECT` itself, so it needs
nothing from the logo or head scripts. It sets the save file number from
its own `CALL_LOOP` result, so the `SET_REG(16)` that `script_intro_L1`
does before it is not needed (the entry script's `SET_REG(0)` is left
as is). Save files and the sound mode are loaded at boot in
`src/game/game_init.c` (`save_file_load_all()`,
`set_sound_mode(save_file_get_sound_mode())`), before any level script.
Both the intro and the menu scripts load at segment `0x14`, and the map
has `level_main_menu_entry_1` at `0x14000000` and `_menuSegmentRomStart`
at ROM `0x2A6120`. `git apply --check` passes against `master`.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Tested by the user in RetroArch: works.
- No code moves. Only the `EXECUTE` command's ROM start and end words
  change.
- Only power on (and reset) is changed. "Save and quit", game over and
  the ending still go to the Mario head screen or the logo
  (`goto_mario_head_regular`, `goto_mario_head_dizzy` and `script_L1` in
  `levels/scripts.c`).
- "It's-a me, Mario!" and the head screen's "Hello!" are not heard at
  power on.
- The debug level select (Start on the head screen with
  `gDebugLevelSelect` set) can't be reached at power on.
- It replaces the base cheat `skip-the-mario-64-logo-at-power-on`
  (2026-11-15), so every test build and combined patch now starts on
  the file select.

## The save file picks Mario's cap: B wing, C metal, D vanish

**Source diff:** `cheats/patches/file-letter-picks-marios-cap.diff`
**Changes:** built on the Mac with the base cheat (`untagged/file-letter-picks-marios-cap.z64`).
The patch adds code to `src/game/mario.c`, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-17 14:03:33

**Mechanism:** This uses the idea of the Pokémon Red cheat "Your name picks your
Pokémon's starting moves". SM64 has no names, so it reads the number of the save file
(`gCurrSaveFileNum`, 1 to 4 for MARIO A to D).

`init_mario()` (`src/game/mario.c`) gives Mario his normal cap each time a
level starts. The patch adds one line after it:

```c
gMarioState->flags |= sFileCapFlags[(gCurrSaveFileNum - 1) & 3];
```

| File | Cap |
| --- | --- |
| MARIO A | Normal cap only |
| MARIO B | Wing Cap |
| MARIO C | Metal Cap |
| MARIO D | Vanish Cap |

`capTimer` stays 0, so `update_and_return_cap_flags()` never counts down
and the cap never runs out. The patch adds the same line where that
function takes special caps away, so the file's cap comes back after a cap
from a block runs out.

**Evidence:** `set_mario_initial_cap_powerup()` (`level_update.c`) gives the caps of the three cap courses the same way, with the same flags. `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The cap music plays in place of the level's music in files B, C and D
  (`level_update.c` starts it when Mario has a special cap at the start of
  a level).
- In file C, Mario sinks and walks on the bottom of water, as the Metal Cap
  always does. Stars that need swimming may be very hard or not possible.
- In file D, Mario passes through some walls and through many enemies.
- The cap switches and the boxes with caps still work as before.

## The save file sets how high Mario jumps

**Source diff:** `cheats/patches/file-letter-sets-jump-height.diff`
**Changes:** built on the Mac with the base cheat (`untagged/file-letter-sets-jump-height.z64`).
The patch adds code to `src/game/mario.c`, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-17 14:04:33

**Mechanism:** This uses the idea of the Pokémon Red cheat "Your name picks your
Pokémon's starting moves". SM64 has no names, so it reads the number of the save file
(`gCurrSaveFileNum`, 1 to 4 for MARIO A to D).

`set_mario_y_vel_based_on_fspeed()` (`src/game/mario.c`) sets the upward speed
of most jumps. The patch adds one line after that:

```c
m->vel[1] *= 1.0f + (gCurrSaveFileNum - 1) * 0.2f;
```

| File | Jump speed | Jump height |
| --- | --- | --- |
| MARIO A | Normal | Normal |
| MARIO B | 1.2 times | About 1.4 times |
| MARIO C | 1.4 times | About 2 times |
| MARIO D | 1.6 times | About 2.6 times |

**Evidence:** `set_mario_action_airborne()` calls this function for the single, double and triple jump, backflip, side flip, wall kick, long jump and others. `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Moves that set their speed in another way don't change: the jump kick,
  the slide kick, and the bounces from lava and from burning.
- A high jump can end in fall damage on files C and D.

## Water currents push as hard as your coin count

**Source diff:** `cheats/patches/water-currents-push-as-hard-as-your-coin-count.diff`
**Changes:** built on the Mac with the base cheat (`untagged/water-currents-push-as-hard-as-your-coin-count.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 19:50:26

**Mechanism:** This uses the idea of the Pokémon Red cheat "Your name picks your
Pokémon's starting moves": a table in ROM is read from Mario's own values in RAM.

`apply_water_current()` (`src/game/mario_actions_submerged.c`) pushes Mario
while he swims over a flowing-water floor:

```c
static s16 sWaterCurrentSpeeds[] = { 28, 12, 8, 4 };
...
        s16 currentAngle = m->floor->force << 8;
        f32 currentSpeed = sWaterCurrentSpeeds[m->floor->force >> 8];
```

The patch reads the same index from Mario's counters in `struct MarioState`
(`include/types.h`), which are 4 halfwords in a row:

```c
        f32 currentSpeed = ((s16 *) &m->numCoins)[m->floor->force >> 8];
```

| Index | Normal push | Push with the patch |
| --- | --- | --- |
| 0 | 28 | your coins |
| 1 | 12 | your stars |
| 2 | 8 | your lives (plus 256 times `numKeys`, which is always 0) |
| 3 | 4 | your health (2176 when full) |

**Evidence:** `numCoins` (`0xA8`), `numStars` (`0xAA`), `numKeys` (`0xAC`, s8),
`numLives` (`0xAD`, s8) and `health` (`0xAE`) in `include/types.h`. The
flowing-water floors and their indexes (`force >> 8`) in the collision files:
Cavern of the Metal Cap and Tall, Tall Mountain use index 0 only; castle
inside area 3 (the basement) uses index 0; the castle grounds moat uses 0, 1 and 2 (mostly
2). `git apply --check` passes against `master`, and it builds with the base
cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- With 0 coins the currents in the Metal Cap cave don't push at all. With
  100 coins they push more than 3 times as hard as normal.
- In the castle moat most of the water pushes by your lives, and some by
  your stars. With many stars the moat can push Mario hard.
- The whirlpool in Dire, Dire Docks and the jet streams in Jolly Roger Bay
  and Dire, Dire Docks are objects with their own push. They are not
  changed.
- Index 3 (health) is not used by any floor in the game.

## Quicksand pushes as hard as your coin count

**Source diff:** `cheats/patches/quicksand-pushes-as-hard-as-your-coin-count.diff`
**Changes:** built on the Mac with the base cheat (`untagged/quicksand-pushes-as-hard-as-your-coin-count.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 19:50:44

**Mechanism:** This uses the idea of the Pokémon Red cheat "Your name picks your
Pokémon's starting moves", the same way as "Water currents push as hard as your
coin count".

`mario_update_moving_sand()` (`src/game/mario_step.c`) adds a push to Mario's
speed every frame he stands on moving quicksand:

```c
static s16 sMovingSandSpeeds[] = { 12, 8, 4, 0 };
...
        s16 pushAngle = floor->force << 8;
        f32 pushSpeed = sMovingSandSpeeds[floor->force >> 8];
```

The patch reads the same index from Mario's counters in `struct MarioState`:

```c
        f32 pushSpeed = ((s16 *) &m->numCoins)[floor->force >> 8];
```

| Index | Normal push | Push with the patch |
| --- | --- | --- |
| 0 | 12 | your coins |
| 1 | 8 | your stars |
| 2 | 4 | your lives |
| 3 | 0 | your health |

**Evidence:** The moving quicksand floors and their indexes (`force >> 8`) in
the collision files: Shifting Sand Land outside (area 1) uses index 0 only, and
inside the pyramid (area 2) uses index 1 only. The `MarioState` fields are in
`include/types.h` (`numCoins` at `0xA8`, then `numStars`). `git apply --check`
passes against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Outside, the sand pushes by your coins: none at 0 coins, and very hard
  with many. The push is added every frame, so even 20 or 30 coins is much
  stronger than normal.
- Inside the pyramid, the sand pushes by your stars, so it gets stronger
  as the game goes on.
- Sand that sinks Mario (quicksand without a push) is not changed.

## Goombas hurt as much as your coin count

**Source diff:** `cheats/patches/goombas-hurt-as-much-as-your-coin-count.diff`
**Changes:** built on the Mac with the base cheat (`untagged/goombas-hurt-as-much-as-your-coin-count.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 19:51:37

Each Goomba's damage is the number of coins Mario has when the Goomba
appears, in health wedges (the power meter has 8). With 0 coins Goombas
do no damage. With 1 coin a Goomba hurts like a normal Goomba, and with 8
or more coins one hit takes all of Mario's health.

**Mechanism:** This uses the idea of the Pokémon Red cheat "Your name picks your
Pokémon's starting moves": a value from a ROM table is read from RAM.

`bhv_goomba_init()` (`src/game/behaviors/goomba.inc.c`) takes the damage from
a table by Goomba size:

```c
static struct GoombaProperties sGoombaProperties[] = {
    { 1.5f, SOUND_OBJ_ENEMY_DEATH_HIGH, 4000, 1 },
    { 3.5f, SOUND_OBJ_ENEMY_DEATH_LOW, 4000, 2 },
    { 0.5f, SOUND_OBJ_ENEMY_DEATH_HIGH, 1500, 0 },
};
...
    o->oDamageOrCoinValue = sGoombaProperties[o->oGoombaSize].damage;
```

The patch uses Mario's coins for every size:

```c
    o->oDamageOrCoinValue = gMarioState->numCoins;
```

**Evidence:** `take_damage_from_interact_object()` (`src/game/interaction.c`)
reads `oDamageOrCoinValue`, adds half again when Mario has no cap, sets it to
0 with the Metal Cap, and does `m->hurtCounter += 4 * damage`. Each count of
`hurtCounter` takes `0x40` health, so 1 damage is one wedge (`0x100`).
`gMarioState` is declared in `src/game/level_update.h`, and other behaviors
use it. `git apply --check` passes against `master`, and it builds with the
base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The damage is set when each Goomba appears, from the coins Mario had
  then. Goombas that were already there keep their damage when Mario
  picks up more coins.
- `hurtCounter` is a `u8`, so `4 * damage` wraps at 256: 64 coins hurt
  like 0 (no damage), 65 like 1 and so on. Without a cap the damage is
  1.5 times as much before the wrap, so the counts that wrap are lower.
- Huge and tiny Goombas no longer differ in damage (normally 2 and 0).
- Goombas made by a Goomba triplet spawner also use this.

## Painting warps go to the course of your lives

**Source diff:** `cheats/patches/painting-warps-go-to-the-course-of-your-lives.diff`
**Changes:** built on the Mac with the base cheat (`untagged/painting-warps-go-to-the-course-of-your-lives.z64`).
No single-cheat BPS was made. The patch adds a 15-byte table, so code
after it moves.
**Recorded:** 2026-12-17 21:13:31

Every painting (and every other painting warp) takes Mario to the course
whose number is his life count. A new game has 4 lives, so every painting
goes to course 4, Cool, Cool Mountain. After 15 it starts again from
course 1.

| Lives | Course |
| --- | --- |
| 0 | 15, Rainbow Ride |
| 1 | 1, Bob-omb Battlefield |
| 2 | 2, Whomp's Fortress |
| 3 | 3, Jolly Roger Bay |
| 4 (a new game) | 4, Cool, Cool Mountain |
| 5 | 5, Big Boo's Haunt |
| 6 | 6, Hazy Maze Cave |
| 7 | 7, Lethal Lava Land |
| 8 | 8, Shifting Sand Land |
| 9 | 9, Dire, Dire Docks |
| 10 | 10, Snowman's Land |
| 11 | 11, Wet-Dry World |
| 12 | 12, Tall, Tall Mountain |
| 13 | 13, Tiny-Huge Island (huge side) |
| 14 | 14, Tick Tock Clock |
| 15, 30, 45 ... | 15, Rainbow Ride |
| 16 | 1, Bob-omb Battlefield, and so on |

**Mechanism:** This uses the idea of the Pokémon Red cheat "Your name picks
your Pokémon's starting moves". It is the SM64 version of the SMW code
"Life count picks which map loads".

`initiate_painting_warp()` (`src/game/level_update.c`) warps to the level,
area and node in the painting's warp node:

```c
                initiate_warp(warpNode.destLevel & 0x7F, warpNode.destArea, warpNode.destNode, 0);
```

The patch adds a table of the 15 course levels in course order and warps
to area 1, node `0x0A` of the course picked by the lives:

```c
static const u8 sLivesToCourseLevel[] = {
    LEVEL_BOB, LEVEL_WF,  LEVEL_JRB, LEVEL_CCM, LEVEL_BBH,
    LEVEL_HMC, LEVEL_LLL, LEVEL_SSL, LEVEL_DDD, LEVEL_SL,
    LEVEL_WDW, LEVEL_TTM, LEVEL_THI, LEVEL_TTC, LEVEL_RR,
};
...
                initiate_warp(sLivesToCourseLevel[((u8) gMarioState->numLives + 14) % 15], 1,
                              WARP_NODE_0A, 0);
```

**Evidence:** Every painting warp node in `levels/castle_inside/script.c`
goes to node `WARP_NODE_0A` of its course, area 1 (area 2 only for the
tiny Tiny-Huge Island painting). Each of the 15 course scripts has a
`WARP_NODE_0A` that points to itself in area 1. `WARP_NODE_0A` is in the
enum in `src/game/level_update.h`. The painting nodes all have
`WARP_NO_CHECKPOINT`, so `check_warp_checkpoint()` is skipped as before.
`git apply --check` passes against `master`, and it builds with the base
cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The star select screen comes from the course you land in, so it shows
  that course's stars.
- Paintings you can't reach yet (locked doors, star doors) still need the
  stars. Any open painting works.
- The tiny Tiny-Huge Island painting goes to the huge side.
- Warps that are not paintings (the Big Boo's Haunt cage, pipes, the
  secret levels and Bowser's doors) are not changed.
- The table moves the code after it, so this patch may not combine well
  with other patches to `level_update.c`.

## Mario walks and runs backwards

**Source diff:** `cheats/patches/mario-walks-and-runs-backwards.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-walks-and-runs-backwards.z64`).
No single-cheat BPS was made. The patch adds a small function, so code
after it moves.
**Recorded:** 2026-12-17 21:22:44

When Mario walks or runs on the ground, he faces away from where he is
going, so he moves backwards with the normal walk and run animations. He
does the same when he carries something and when he slows down after you
let go of the stick. Control is not changed: the stick still moves him
the normal way.

**Mechanism:** `perform_ground_step()` (`src/game/mario_step.c`) sets the
model's angle from Mario's facing every frame:

```c
    vec3s_set(m->marioObj->header.gfx.angle, 0, m->faceAngle[1], 0);
```

The patch adds `face_backwards()` to `src/game/mario_actions_moving.c`
and calls it at the end of `act_walking()`, `act_hold_walking()` and
`act_decelerating()`, after the ground step:

```c
static void face_backwards(struct MarioState *m) {
    m->marioObj->header.gfx.angle[1] += 0x8000;
}
```

`0x8000` is half a turn. Only the model's angle changes; `m->faceAngle`,
which the movement and the camera use, is not changed. Other actions
(standing, jumping, turning around, braking, crouch sliding) set the
angle again and look as before. `act_turning_around()` already adds
`0x8000` the same way for its last frames.

**Evidence:** The `vec3s_set` lines in `mario_step.c`
(`perform_ground_step()` and the air step) run before the action code
returns, so the change shows on the same frame. `act_walking()` covers
both walking and running (`anim_and_audio_for_walk()` picks the
animation by speed). `git apply --check` passes against `master`, and
it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- `copy_mario_state_to_object()` (`object_list_processor.c`) copies the
  model's angle into the Mario object's `oFaceAngleYaw` and
  `oMoveAngleYaw`. Objects that check which way Mario faces (Boos,
  NPCs and signs you talk to with `trigger_obj_dialog_when_facing()`,
  and others) see the backwards angle while he walks.
- When he pushes against a wall, `push_or_sidle_wall()` turns the model
  to face the wall, and the patch then turns it away from the wall.
- The run's forward lean (`tilt_body_walking()`) now leans away from
  where he moves.
- Shell riding, crawling, and other ground actions are not changed.

## The 7 course songs move one place over

**Source diff:** `cheats/patches/rotate-the-7-course-songs.diff`
**Changes:** built on the Mac with the base cheat (`untagged/rotate-the-7-course-songs.z64`).
No single-cheat BPS was made. The patch adds a table and a loop, so code
after it moves.
**Recorded:** 2026-12-17 21:24:17

Each course song now plays where the one before it in this list played:

| Song | Normally plays in | Now plays where this played |
| --- | --- | --- |
| Water (Dire, Dire Docks) | Jolly Roger Bay, Dire, Dire Docks, Secret Aquarium | Grass |
| Hot (Lethal Lava Land) | Lethal Lava Land, Shifting Sand Land (outside) | Water |
| Snow | Cool, Cool Mountain, Snowman's Land | Hot |
| Slide | the slides, Rainbow Ride, Tick Tock Clock, Tall, Tall Mountain's slide, the cap stages | Snow |
| Spooky | Big Boo's Haunt | Slide |
| Underground | Hazy Maze Cave, the pyramid, Wet-Dry World, the inside parts of other courses | Spooky |
| Grass (Bob-omb Battlefield) | Bob-omb Battlefield, Whomp's Fortress, Tiny-Huge Island, Tall, Tall Mountain | Underground |

So Bob-omb Battlefield plays the water song, Big Boo's Haunt the
underground song, and Hazy Maze Cave the grass song.

**Mechanism:** Every area's song comes from `SET_BACKGROUND_MUSIC` in its
level script. `level_update.c` passes it to `set_background_music()`
(`src/game/sound_init.c`) when Mario enters the area. The patch adds a
table of the 7 course songs at the top of that function and swaps the
song ID for the next one:

```c
static const u8 sRotatedLevelSongs[][2] = {
    { SEQ_LEVEL_GRASS, SEQ_LEVEL_WATER },       { SEQ_LEVEL_WATER, SEQ_LEVEL_HOT },
    { SEQ_LEVEL_HOT, SEQ_LEVEL_SNOW },          { SEQ_LEVEL_SNOW, SEQ_LEVEL_SLIDE },
    { SEQ_LEVEL_SLIDE, SEQ_LEVEL_SPOOKY },      { SEQ_LEVEL_SPOOKY, SEQ_LEVEL_UNDERGROUND },
    { SEQ_LEVEL_UNDERGROUND, SEQ_LEVEL_GRASS },
};
...
        if ((seqArgs & SEQ_BASE_ID) == sRotatedLevelSongs[i][0]) {
            seqArgs = (seqArgs & 0xFF00) | sRotatedLevelSongs[i][1];
```

The upper byte (the priority) is kept. The swap happens before the
`sCurrentMusic` check, so moving between two areas that now have the
same song doesn't restart it.

**Evidence:** The song of each level is in the `SET_BACKGROUND_MUSIC`
lines of `levels/*/script.c`. The 7 songs are the `SEQ_LEVEL_*` IDs in
`include/seq_ids.h` that are used by courses. `set_background_music()` is
called only from `level_update.c`, with the area's `musicParam2`. `git
apply --check` passes against `master`, and it builds with the base
cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The castle, Bowser's roads, the Bowser fights, the title and the
  file select keep their songs. Event songs (cap music, the race, the
  boss fight song, the merry-go-round) are not changed.
- The Secret Aquarium uses the water song with `SEQ_VARIATION` set. The
  patch drops that flag, so it plays the plain hot song.
- Each song keeps the area's sound settings preset (the first
  `SET_BACKGROUND_MUSIC` value), which sets reverb and volume for the
  area. Some songs may sound louder, softer or more echoey than usual.
- Some songs add or drop parts as you play (Dire, Dire Docks's song
  does this). It is not known how those parts act in other courses.

## Enemies turn away from Mario

**Source diff:** `cheats/patches/enemies-turn-away-from-mario.diff`
**Changes:** built on the Mac with the base cheat (`untagged/enemies-turn-away-from-mario.z64`).
No single-cheat BPS was made. The patch adds an instruction, so code
after it may move.
**Recorded:** 2026-12-17 21:25:32

Enemies that turn to face Mario turn their backs to him instead, and
enemies that chase him run away from him. Goombas, Bob-ombs, Koopas,
Spinies, Fly Guys, Snufits, Monty Moles, the Chain Chomp, Mr. Blizzard,
Pokey, Wiggler, Bubba and the bosses King Bob-omb, Bowser and Eyerok
all use the same angle.

**Mechanism:** This is the SM64 version of the SMB3 and Mega Man cheats
"Enemies face and move away from you". `cur_obj_update()`
(`src/engine/behavior_script.c`) works out the angle from each object
to Mario before it runs the object's behavior, for every object with
`OBJ_FLAG_COMPUTE_ANGLE_TO_MARIO`:

```c
        gCurrentObject->oAngleToMario = obj_angle_to_object(gCurrentObject, gMarioObject);
```

The behaviors turn toward `oAngleToMario` to face, chase, aim at or
throw at Mario. The patch adds half a turn:

```c
        gCurrentObject->oAngleToMario = obj_angle_to_object(gCurrentObject, gMarioObject) + 0x8000;
```

so the angle points straight away from Mario.

**Evidence:** `oAngleToMario` is set in this one place for the 86
behaviors in `data/behavior_data.c` that have
`OBJ_FLAG_COMPUTE_ANGLE_TO_MARIO`. A few behaviors set it themselves
(`chuckya.inc.c`, `scuttlebug.inc.c`, `spindrift.inc.c`, `bub.inc.c`,
`heave_ho.inc.c`, and `obj_behaviors_2.c` for some others), and those
are not changed. `git apply --check` passes against `master`, and it
builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Every use of the angle is turned around, not only turning and chasing.
  Shots and thrown things aimed with it (Bowser's fire, the Snufit's
  bullets, Fire Piranha Plant flames, Lakitu's Spinies) go away from
  Mario.
- Things that run away from Mario run toward him: the 1-Up that runs
  away, the Moneybag, Tuxie's baby penguin and Klepto may come at him.
- Checks for "Mario is in front of me" are turned around too, so
  enemies that react when he is in front may react when he is behind.
- NPCs that turn to Mario to talk (Bob-omb Buddies, Tuxie's mother, the
  Snowman) turn their backs to him. It is not known if all of them still
  start talking.
- Chuckya, Scuttlebugs, Spindrifts, Heave-Hos and the Bubs work out their
  own angle in some actions, so they still face Mario there.
- Bosses that turn toward Mario to attack (King Bob-omb's grab, Bowser's
  charge, Eyerok's hands) may attack the wrong way, which can make the
  fights hard or impossible. The small Whomps also turn away before they
  fall.

## Every sign and character says the wrong text

**Source diff:** `cheats/patches/every-sign-and-character-says-the-wrong-text.diff`
**Changes:** built on the Mac with the base cheat (`untagged/every-sign-and-character-says-the-wrong-text.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:26:35

Every dialog box (signs, Bob-omb Buddies, Toads, Lakitu, Bowser, the
star and key messages) shows the text that is 85 places away in the
dialog table, so every message is one from another part of the game.

**Mechanism:** The game has 170 dialog texts, `DIALOG_000` to
`DIALOG_169` (`include/dialog_ids.h`). Everything that opens a dialog
box sets `gDialogID` (`create_dialog_box()` and the other functions in
`src/game/ingame_menu.c`). `render_dialog_entries()` then reads the text
with:

```c
    dialog = segmented_to_virtual(dialogTable[gDialogID]);
```

The patch only changes the index of this read:

```c
    dialog = segmented_to_virtual(dialogTable[(gDialogID + DIALOG_COUNT / 2) % DIALOG_COUNT]);
```

`DIALOG_COUNT / 2` is 85, half the table, so the text comes from far
away in the game and not from a neighbor (neighbors are often the same
character). `gDialogID` itself is not changed, so the game still acts
on the real dialog: the sound it plays, the Yes/No choice, the star
count and other numbers it fills in, and the cutscene checks that wait
for a dialog all still use the real ID.

**Evidence:** `seg2_dialog_table` (`text/define_text.inc.c`) has all
170 entries from `text/us/dialogs.h` and then `NULL`, so every index
from 0 to 169 is a real text. The box's size (lines per box, left
offset, width) comes from the shown entry, so the box fits its text.
`git apply --check` passes against `master`, and it builds with the base
cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The Yes/No choice follows the real dialog. Only the cap switches ask
  for an answer this way (`create_dialog_box_with_response()`, used by
  `capswitch.inc.c`). Their box may show text with no "Yes / No" in it;
  the choice arrow still works, but you can't see what it is choosing.
  Other texts that ask a question show with no choice to make.
- Texts with a number in them (the star count, the coin count) fill in
  the number the real dialog gives, which may be some other number.
- Peach's letter at the start uses its own function
  (`print_peach_letter_message()`), and is not changed. The course names,
  star names and menu text are not dialogs and are not changed.

## Slopes don't slow Mario down

**Source diff:** `cheats/patches/slopes-dont-slow-mario-down.diff`
**Changes:** built on the Mac with the base cheat (`untagged/slopes-dont-slow-mario-down.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:28:08

Mario walks and runs up slopes at full speed. Running down a slope
still speeds him up, as before.

**Mechanism:** `update_walking_speed()`
(`src/game/mario_actions_moving.c`) sets Mario's speed for walking,
walking while holding something, walking with a heavy object, crawling
and turning around. At its end it calls `apply_slope_accel()`, which
adds speed when Mario faces downhill and takes it away when he faces
uphill:

```c
        if (floorDYaw > -0x4000 && floorDYaw < 0x4000) {
            m->forwardVel += slopeAccel * steepness;
        } else {
            m->forwardVel -= slopeAccel * steepness;
        }
```

The patch adds a flag that `update_walking_speed()` sets only around
its call, and skips the uphill line while it is set:

```c
        } else if (!sNoUphillSlowdown) {
            m->forwardVel -= slopeAccel * steepness;
        }
```

`apply_slope_accel()` is also used by sliding, landing, the shell, the
move punch and running while on fire. The flag is not set there, so
those still slow down uphill.

**Evidence:** Walking up a slope slows Mario by 1.7 x steepness each
frame on normal ground, 2.7 on slippery ground and 5.3 on very slippery
ground (the `switch (slopeClass)` in `apply_slope_accel()`). Walking
speeds him up by at most 1.1 a frame (`update_walking_speed()`). On a
steep slippery slope the speed goes below 0, and `should_begin_sliding()`
then starts a slide because `movingBackward` is true. Without the uphill
line his speed never drops, so he doesn't slide back. `git apply
--check` passes against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Mario can walk up slopes that normally make him slide back, such as
  the slippery slopes in Cool, Cool Mountain and Snowman's Land. This
  may skip parts of some courses.
- If he stops or turns around on a slippery slope he still slides, as
  before (`INPUT_ABOVE_SLIDE` still starts a slide when he is not
  walking uphill).
- A jump from a steep slope while facing uphill is still the short
  "steep jump" that pushes him back. "Mario walks and jumps up steep
  slopes" also removes that.

## Mario walks and jumps up steep slopes

**Source diff:** `cheats/patches/mario-walks-and-jumps-up-steep-slopes.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-walks-and-jumps-up-steep-slopes.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:28:09

Steep slopes no longer stop Mario. He walks up them at full speed, and
a jump from a steep slope is a normal jump, not the short "steep jump"
that pushes him back down.

**Mechanism:** This has the change from "Slopes don't slow Mario down"
(walking up a slope doesn't take away speed in `apply_slope_accel()`),
plus one more. `mario_floor_is_steep()` (`src/game/mario.c`) says if the
floor is too steep to jump from while facing uphill. Its result picks
`set_steep_jump_action()` instead of the normal jump in
`set_jump_from_landing()` and `set_jumping_action()`. The patch makes it
always say no:

```c
        result = m->floor->normal.y <= normY;
        // Cheat: no floor is steep, so jumps up a slope are normal jumps.
        result = FALSE;
```

**Evidence:** `mario_floor_is_steep()` is called only at those two
places in `mario.c` (`grep -rn mario_floor_is_steep src`). A steep
floor is one steeper than 30 degrees on normal ground (20 on slippery,
15 on very slippery), checked only when Mario is not facing downhill.
`git apply --check` passes against `master`, and it builds with the base
cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- All the caveats of "Slopes don't slow Mario down" apply.
- Jumps from steep slopes can now reach places the steep jump kept him
  from, which may skip parts of some courses.
- Landing on a floor steeper than about 73 degrees still pushes him off
  it (`common_landing_cancels()` checks `normal.y < 0.2923717f` itself,
  not with `mario_floor_is_steep()`).

## Goombas are Bob-ombs

**Source diff:** `cheats/patches/goombas-are-bobombs.diff`
**Changes:** built on the Mac with the base cheat (`untagged/goombas-are-bobombs.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:31:07

Every Goomba is a walking Bob-omb: it looks like one, chases Mario,
lights its fuse, explodes, and can be picked up and thrown.

**Mechanism:** Every Goomba runs the behavior script `bhvGoomba`
(`data/behavior_data.c`), whether a level script, a macro object or the
Goomba triplet spawner (`goomba.inc.c`) made it. The patch replaces the
commands of `bhvGoomba` with those of `bhvBobomb`, and adds one
command at the start:

```c
const BehaviorScript bhvGoomba[] = {
    // Cheat: Goombas get the Bob-omb's model and behavior.
    BEGIN(OBJ_LIST_DESTRUCTIVE),
    SET_MODEL(MODEL_BLACK_BOBOMB),
    ...
        CALL_NATIVE(bhv_bobomb_loop),
```

A spawner sets the object's model when it makes the object, and the
script runs later, on the object's first frame, so `SET_MODEL` wins.

**Evidence:** `MODEL_GOOMBA` and `MODEL_BLACK_BOBOMB` are both loaded by
`script_func_global_1` (`levels/scripts.c`), so every level with Goombas
has the Bob-omb model and its animations too. The patch changes
`data/behavior_data.c`, so its diff was made with `git diff -- src
include levels actors data`. `git apply --check` passes against
`master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The Bob-omb code reads the second behavior parameter byte as its type.
  Regular Goombas have 0 there and become walking Bob-ombs. Huge and
  tiny Goombas, and the Goombas from triplet spawners, have other values
  and become Bob-ombs that stand still until Mario comes near. They are
  all normal Bob-omb size.
- When one explodes, the Bob-omb code makes a respawner for a real
  Bob-omb (`create_respawner(MODEL_BLACK_BOBOMB, bhvBobomb, 3000)`), so
  it comes back as a normal Bob-omb at its start point.
- A huge Goomba no longer drops a blue coin when ground-pounded.

## Bob-ombs are Goombas

**Source diff:** `cheats/patches/bobombs-are-goombas.diff`
**Changes:** built on the Mac with the base cheat (`untagged/bobombs-are-goombas.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:31:08

Every Bob-omb (the black walking ones) is a Goomba: it looks like one,
walks and jumps at Mario, and is squashed when he lands on it.

**Mechanism:** This is the other way around from "Goombas are
Bob-ombs". The patch replaces the commands of `bhvBobomb`
(`data/behavior_data.c`) with those of `bhvGoomba`, and adds
`SET_MODEL(MODEL_GOOMBA)` after `BEGIN`:

```c
const BehaviorScript bhvBobomb[] = {
    // Cheat: Bob-ombs get the Goomba's model and behavior.
    BEGIN(OBJ_LIST_PUSHABLE),
    SET_MODEL(MODEL_GOOMBA),
    ...
        CALL_NATIVE(bhv_goomba_update),
```

**Evidence:** Same as "Goombas are Bob-ombs": both models are loaded by
`script_func_global_1`. Bob-omb Buddies, King Bob-omb and the water
bombs use their own behaviors and are not changed. `git apply --check`
passes against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The Goomba code reads the second behavior parameter byte as its size.
  Walking Bob-ombs (`macro_bobomb`, `BOBOMB_BP_STYPE_GENERIC` = 0)
  become regular Goombas. Bob-ombs that stand still
  (`macro_bobomb_stationary`, type 1) become huge Goombas, which drop a
  blue coin when ground-pounded.
- They can't be picked up or thrown, so places that need a thrown
  Bob-omb (to break things) can't be done with them.
- The Goombas don't respawn after you leave, as Bob-ombs do; they act
  like normal Goombas.

## Goombas move like Bob-ombs

**Source diff:** `cheats/patches/goombas-move-like-bobombs.diff`
**Changes:** built on the Mac with the base cheat (`untagged/goombas-move-like-bobombs.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:31:09

Goombas still look like Goombas, but act like Bob-ombs: they chase
Mario, light a fuse, blow up, and can be picked up and thrown.

**Mechanism:** Like "Goombas are Bob-ombs", the patch gives `bhvGoomba`
the commands of `bhvBobomb`, but with no `SET_MODEL`, so the Goomba
model stays. It also keeps the Goomba's animations and size:

```c
    LOAD_ANIMATIONS(oAnimations, goomba_seg8_anims_0801DA4C),
    ...
    SCALE(/*Unused*/ 0, /*Field*/ 150),
    CALL_NATIVE(bhv_bobomb_init),
```

The Bob-omb code uses animation 0 (walking) and animation 1 (held).
The Goomba's table (`actors/goomba/anims/table.inc.c`) has only
animation 0 and then `NULL`, so the patch puts the Goomba walk in slot 1
too. Without that, being picked up would load a `NULL` animation.
`SCALE` 150 is the size `bhv_goomba_init()` gives a regular Goomba
(`sGoombaProperties[0].scale` = 1.5); the Bob-omb code doesn't set a
size.

**Evidence:** Same as "Goombas are Bob-ombs". The Goomba animation table
is only used by `bhvGoomba` (`grep -rn goomba_seg8_anims_0801DA4C`).
`git apply --check` passes against `master`, and it builds with the base
cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The type caveat of "Goombas are Bob-ombs" applies: huge, tiny and
  triplet Goombas stand still, and all are regular size.
- A Goomba has no fuse, so you can't see when it is about to blow up.
- When one explodes it respawns as a real Bob-omb (the Bob-omb code's
  respawner uses `bhvBobomb` and `MODEL_BLACK_BOBOMB`).
- The Bob-omb's hitbox and the place Mario holds it are made for a
  Bob-omb, so they may not match the Goomba's shape.

## Bob-ombs move like Goombas

**Source diff:** `cheats/patches/bobombs-move-like-goombas.diff`
**Changes:** built on the Mac with the base cheat (`untagged/bobombs-move-like-goombas.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:31:10

Bob-ombs still look like Bob-ombs, but act like Goombas: they wander,
jump at Mario and are squashed when he lands on them. They never light
their fuse.

**Mechanism:** Like "Bob-ombs are Goombas", the patch gives `bhvBobomb`
the commands of `bhvGoomba`, but with no `SET_MODEL`, so the Bob-omb
model stays, and with the Bob-omb's animations:

```c
    LOAD_ANIMATIONS(oAnimations, bobomb_seg8_anims_0802396C),
    ...
    CALL_NATIVE(bhv_goomba_init),
```

The Goomba code only uses animation 0, which is the Bob-omb's walk.

**Evidence:** Same as "Bob-ombs are Goombas". `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The Goomba code sets the size each frame from `sGoombaProperties`, so
  the Bob-ombs are 1.5 times their normal size. Bob-ombs that stand
  still (type 1) become huge Goombas: 3.5 times the size, and they drop
  a blue coin when ground-pounded.
- They can't be picked up or thrown, so places that need a thrown
  Bob-omb can't be done with them.

## Mario never runs out of air underwater

**Source diff:** `cheats/patches/mario-never-runs-out-of-air-underwater.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-never-runs-out-of-air-underwater.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:32:20

Swimming under water (and in the icy water of Snowman's Land and Cool,
Cool Mountain) no longer drains Mario's power meter. Coming up to the
surface still fills it.

**Mechanism:** In SM64 Mario's air is his health. `update_mario_health()`
(`src/game/mario.c`) takes 1 health a frame while he swims below the
surface (3 in snow levels), unless the debug level select is on:

```c
                    } else if (!gDebugLevelSelect) {
                        m->health -= (terrainIsSnow ? 3 : 1);
```

The patch makes that test always false, as if the level select were
on:

```c
                    } else if (FALSE) { // Cheat: was !gDebugLevelSelect
```

**Evidence:** This is the only place swimming takes health. The game's
own debug level select skips it the same way (`gDebugLevelSelect`).
`git apply --check` passes against `master`, and it builds with the base
cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Enemies, poison gas (Hazy Maze Cave) and other damage still hurt as
  before.
- The low-air sound still plays under water when Mario has less than 3
  health segments (from other damage), since it checks only his health.

## Falls never hurt Mario

**Source diff:** `cheats/patches/falls-never-hurt-mario.diff`
**Changes:** built on the Mac with the base cheat (`untagged/falls-never-hurt-mario.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:32:21

Mario can fall from any height without losing health or falling over.

**Mechanism:** Every landing from a jump or fall calls
`check_fall_damage()` (`src/game/mario_actions_airborne.c`). A fall of
more than 1150 units takes 2 health segments (3 without the cap). A fall
of more than 3000 takes 4 (6 without the cap) and also knocks Mario over
(`hardFallAction`). Each `hurtCounter` step is 0x40 health, and a segment
is 0x100. The patch returns `FALSE` at the top of the function,
right after `fallHeight` is worked out:

```c
    fallHeight = m->peakHeight - m->pos[1];

    // Cheat: a fall never hurts Mario.
    return FALSE;
```

`FALSE` is what the function returns for a safe landing, so the landing
goes on as normal.

**Evidence:** The damage code (`m->hurtCounter += ...`) is only in this
function. It is called from 7 landing places, directly and through
`check_fall_damage_or_get_stuck()`. `git apply --check` passes against
`master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Mario still gets stuck head first, or feet first, in deep snow and
  sand after a long fall (`should_get_stuck_in_ground()` is checked
  before `check_fall_damage()`).
- Falling off the course into the void still costs a life.

## Mario can't catch fire

**Source diff:** `cheats/patches/mario-cant-catch-fire.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-cant-catch-fire.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:34:51

Flames pass through Mario. Bowser's fire breath, fire bars, the flames
of Fire Piranha Plants and Fire Spitters, and the other fire objects no
longer set him on fire or hurt him.

**Mechanism:** Fire objects have the interaction type `INTERACT_FLAME`,
and touching one calls `interact_flame()` (`src/game/interaction.c`).
It plays the "on fire" sound and starts `ACT_BURNING_JUMP` or
`ACT_BURNING_FALL`, which take health while Mario runs around burning.
The patch returns `FALSE` (nothing happened) at the top of the function:

```c
    u32 burningAction = ACT_BURNING_JUMP;

    // Cheat: flames pass through Mario.
    return FALSE;
```

This is the same result the function gives when Mario has the Metal or
Vanish Cap.

**Evidence:** `interact_flame` is the only handler for
`INTERACT_FLAME` in `sInteractionHandlers`. `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Lava floors and walls still burn Mario. They use other code (see "Lava
  doesn't hurt Mario").
- Fire objects that also have a hitbox that hurts some other way (not
  `INTERACT_FLAME`) may still hurt.

## Lava doesn't hurt Mario

**Source diff:** `cheats/patches/lava-doesnt-hurt-mario.diff`
**Changes:** built on the Mac with the base cheat (`untagged/lava-doesnt-hurt-mario.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:34:52

Mario can walk on lava as if it were ground, and lava walls are like
normal walls. He doesn't burn, jump up, or lose health.

**Mechanism:** Lava is any floor or wall of type `SURFACE_BURNING`.
There are two ways in:

- A lava floor: `mario_handle_special_floors()` calls
  `check_lava_boost()` (`src/game/interaction.c`) when Mario stands on
  it. That adds damage and starts `ACT_LAVA_BOOST`. The patch returns at
  the top:

  ```c
  void check_lava_boost(struct MarioState *m) {
      // Cheat: lava floors are like normal ground.
      return;
  ```

- A lava wall: `perform_air_quarter_step()` (`src/game/mario_step.c`)
  returns `AIR_STEP_HIT_LAVA_WALL` when Mario jumps into one, and the
  air actions then call `lava_boost_on_wall()`. The patch turns that
  test off, so the wall is handled like a normal wall:

  ```c
          if (FALSE && m->wall->type == SURFACE_BURNING) {
              return AIR_STEP_HIT_LAVA_WALL;
          }
  ```

**Evidence:** `ACT_LAVA_BOOST` is only started by these two functions
(`grep -n ACT_LAVA_BOOST src/game/*.c`). The extra damage in
`act_lava_boost()` (landing on lava again during the boost) can only run
in that action, so it never runs. `git apply --check` passes against
`master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Flames still burn Mario (see "Mario can't catch fire").
- Mario can walk across lava seas, so parts of Lethal Lava Land, Bowser
  in the Fire Sea and the volcano can be skipped.
- Falling off the course into the void still costs a life.

## Mario stays safe 4 times longer after a hit

**Source diff:** `cheats/patches/mario-stays-safe-4-times-longer-after-a-hit.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-stays-safe-4-times-longer-after-a-hit.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:34:53

After Mario is hurt he blinks and can't be hurt again for 4 seconds,
not 1 second.

**Mechanism:** The knockback actions set `m->invincTimer = 30` when they
end (`mario_actions_moving.c`, `mario_actions_submerged.c`,
`mario_actions_cutscene.c`). While it is not 0, `sInvulnerable` is true
and enemies can't hurt him. `mario_process_interactions()`
(`src/game/interaction.c`) counts it down once a frame:

```c
    if (m->invincTimer > 0 && !sDelayInvincTimer) {
        m->invincTimer--;
```

The patch counts down only on every 4th frame:

```c
    // Cheat: count down only every 4th frame.
    if (m->invincTimer > 0 && !sDelayInvincTimer && (gGlobalTimer & 3) == 0) {
```

so 30 frames become 120 (4 seconds; the game runs at 30 frames a second).

**Evidence:** This is the only place `invincTimer` counts down. The
`-1` that `level_update.c` sets is not changed (it is not `> 0`).
`git apply --check` passes against `master`, and it builds with the base
cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The short 2-frame timer that `interact_bully()` sets also lasts 4
  times as long, 8 frames.
- Mario blinks while `invincTimer` is 3 or more (`mario.c`), so he blinks
  4 times as long.

## Any damage kills Mario

**Source diff:** `cheats/patches/any-damage-kills-mario.diff`
**Changes:** built on the Mac with the base cheat (`untagged/any-damage-kills-mario.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:34:54

One hit from anything, of any strength, empties Mario's power meter and
he loses a life.

**Mechanism:** Damage is not taken from health at once. Hits add to
`m->hurtCounter`, and `update_mario_health()` (`src/game/mario.c`) takes
0x40 health (a quarter segment) a frame while it is above 0:

```c
        if (m->hurtCounter > 0) {
            m->health -= 0x40;
            m->hurtCounter--;
        }
```

The patch sets health to 0xFF (empty) instead:

```c
        if (m->hurtCounter > 0) {
            m->health = 0xFF; // Cheat: was m->health -= 0x40;
```

A health below 0x100 is how the game knows Mario has died.

**Evidence:** Every kind of damage uses `hurtCounter`: enemy hits
(`take_damage_and_knock_back()` and the other handlers in
`interaction.c`), falls (`check_fall_damage()`), lava
(`check_lava_boost()`, `lava_boost_on_wall()`). `git apply
--check` passes against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Falls high enough to hurt, and touching lava, also kill him.
- Damage that takes health directly is not changed and drains as
  before: poison gas, running out of air under water, and burning
  (`m->health -= 10` each frame in the burning actions).

## Every coin is worth 5

**Source diff:** `cheats/patches/every-coin-is-worth-5.diff`
**Changes:** built on the Mac with the base cheat (`untagged/every-coin-is-worth-5.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:34:55

Yellow, red and blue coins all add 5 to the coin count and heal 5
times as much as a yellow coin. The 100-coin star comes after 20 coins.

**Mechanism:** `interact_coin()` (`src/game/interaction.c`) adds the
coin's `oDamageOrCoinValue` (1 yellow, 2 red, 5 blue) to `m->numCoins`
and `4 * value` to `m->healCounter`. The patch sets the value to 5
first:

```c
    o->oDamageOrCoinValue = 5; // Cheat: every coin is worth 5.
    m->numCoins += o->oDamageOrCoinValue;
```

The 100-coin star check right after it uses the same value, so it still
works.

**Evidence:** `interact_coin` is the only handler for `INTERACT_COIN`.
The coin object is used up by this touch, so changing its value has no
other effect. `git apply --check` passes against `master`, and it builds
with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Red coins still count as one red coin each toward the red coin star.
- Blue coins are the same as before.
- Course coin records are saved from `numCoins`, so they will be much
  higher than normal.

## Both key doors are unlocked

**Source diff:** `cheats/patches/both-key-doors-are-unlocked.diff`
**Changes:** built on the Mac with the base cheat (`untagged/both-key-doors-are-unlocked.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:39:01

The basement door and the upstairs door in the castle open from the
start of a new game, with no Bowser key. Star doors still need their
stars.

**Mechanism:** Every save flag check goes through
`save_file_get_flags()` (`src/game/save_file.c`). The patch ORs in the
two "door unlocked" flags each time:

```c
    // Cheat: both key doors are always unlocked.
    return gSaveBuffer.files[gCurrSaveFileNum - 1][0].flags
           | SAVE_FLAG_UNLOCKED_BASEMENT_DOOR | SAVE_FLAG_UNLOCKED_UPSTAIRS_DOOR;
```

`interact_warp_door()` (`src/game/interaction.c`) lets Mario through a
key door when its `SAVE_FLAG_UNLOCKED_*_DOOR` is set. The flags are not
written to the save file. `save_file_set_flags()` writes to
`gSaveBuffer` directly, so the cheat works on any file, old or new, and
the file is unchanged without it.

**Evidence:** The key doors check these flags at `interaction.c` lines
910 and 924. `save_file_get_flags()` still returns 0 in the demo and the
credits. `save_file_exists()` reads `gSaveBuffer` itself, so empty files
still show as empty. `git apply --check` passes against `master`, and it
builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The game treats the upstairs door as unlocked the same way as after
  Bowser in the Fire Sea. In Dire, Dire Docks, Bowser's sub is gone and
  its poles are there from the start (`ddd_sub.inc.c`,
  `ddd_pole.inc.c`), so the sub's star mission can't be done the normal
  way.
- Beating Bowser no longer gives a key to keep
  (`save_file_collect_star_or_key()` gives one only if the door is not
  unlocked). The key cutscene may still play.

## All three cap switches are pressed

**Source diff:** `cheats/patches/all-three-cap-switches-are-pressed.diff`
**Changes:** built on the Mac with the base cheat (`untagged/all-three-cap-switches-are-pressed.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:39:02

The red, green and blue cap boxes are solid from the start of a new
game, so the Wing, Metal and Vanish Caps can be had at once. The switches
show as pressed.

**Mechanism:** As in "Both key doors are unlocked", the patch ORs flags
into what `save_file_get_flags()` returns, this time the three cap
flags:

```c
    // Cheat: all three cap switches are always pressed.
    return gSaveBuffer.files[gCurrSaveFileNum - 1][0].flags
           | SAVE_FLAG_HAVE_WING_CAP | SAVE_FLAG_HAVE_METAL_CAP | SAVE_FLAG_HAVE_VANISH_CAP;
```

The cap switch (`capswitch.inc.c`) and the cap boxes
(`exclamation_box.inc.c`) both test `save_file_get_flags() &
sCapSaveFlags[...]` to know if the switch was pressed.

**Evidence:** `sCapSaveFlags` (`src/game/behavior_actions.c`) lists
these three flags in the order wing, metal, vanish. The flags are not
written to the save file. `git apply --check` passes against `master`,
and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The cap courses (the Tower of the Wing Cap, Cavern of the Metal Cap,
  Vanish Cap Under the Moat) skip their opening text, since
  `load_level_init_text()` shows it only when the cap flag is not set.
- The sun ray in the castle that points to the Tower of the Wing Cap
  after 10 stars is not shown (`geo_misc.c` shows it only without the
  Wing Cap flag).
- The switches still need you to reach their courses to press them, but
  doing so changes nothing.

## Red coin star after 4 red coins

**Source diff:** `cheats/patches/red-coin-star-after-4-red-coins.diff`
**Changes:** built on the Mac with the base cheat (`untagged/red-coin-star-after-4-red-coins.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:44:19

The red coin star (and the red coin star in each Bowser course) appears
after 4 of the 8 red coins instead of all 8.

**Mechanism:** Each red coin adds 1 to its star's
`oHiddenStarTriggerCounter` (`bhv_red_coin_loop()`). The star objects
wait in action 0 until the counter is exactly 8. The patch changes the
test in both star behaviors to `>= 4`:

- `bhv_hidden_red_coin_star_loop()` (`src/game/behaviors/spawn_star.inc.c`),
  the course red coin star.
- `bhv_bowser_course_red_coin_star_loop()` (`src/game/behaviors/hidden_star.inc.c`),
  the star in the Bowser courses that leads to the key or the fight.

```c
            if (o->oHiddenStarTriggerCounter >= 4) { // Cheat: was == 8
```

**Evidence:** `bhv_hidden_red_coin_star_init()` sets the counter to
`8 - count` (the red coins still in the level), so coins already taken
before a death or a re-entry still count. The 5-secret star uses its own
counter test (`== 5`) and is not changed. `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The red coins left after the star appears can still be taken. They
  show orange numbers 5 to 7 and play the rising notes as before. The
  8th coin shows no number, as before. The coins can't make a second
  star, since the star object is gone once it spawns its star.
- The red coin count on the pause screen (`gRedCoinsCollected`) keeps
  showing the real count.
- The Bowser course red coins (Dark World, Fire Sea, Sky) are changed
  too.

## Hits don't knock Mario back

**Source diff:** `cheats/patches/hits-dont-knock-mario-back.diff`
**Changes:** built on the Mac with the base cheat (`untagged/hits-dont-knock-mario-back.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:44:20

When an enemy hurts Mario, he loses health and flashes as usual, but he
is not thrown back and keeps doing what he was doing. A hit that brings
his health to zero still knocks him back, since that is where he dies.

**Mechanism:** `take_damage_and_knock_back()`
(`src/game/interaction.c`) handles most enemy hits. It adds the damage
to `hurtCounter`, then calls
`drop_and_set_mario_action(m, determine_knockback_action(...), damage)`.
The patch returns early when the hit leaves Mario with at least one
segment of health:

```c
        if (m->health - 0x40 * m->hurtCounter >= 0x100) {
            m->invincTimer = 30;
            return FALSE;
        }
```

The knockback actions are where Mario goes to `ACT_STANDING_DEATH` when
health is below `0x100` (`common_ground_knockback_action()` in
`mario_actions_moving.c`), so a lethal hit must keep them. At their end
they set `invincTimer = 30`, so the patch gives Mario the same 30 safe
frames at once. `mario_process_interactions()` makes Mario invulnerable
while `invincTimer != 0`, so the same enemy can't hit him again every
frame.

**Evidence:** `determine_knockback_action()` uses the same
`m->health - 0x40 * m->hurtCounter` value to pick the death-strength
knockback. `take_damage_and_knock_back()` is used by the generic damage
interaction (`interact_damage()`), Bubba and the clams, Mr. Blizzard's
snowballs, and the hit-from-below and bounce-top enemies. `git apply --check` passes against
`master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Two hit paths don't use this function and still knock Mario back:
  Snufit bullets (`interact_snufit_bullet()`) and fire (burning).
- Mario keeps holding what he carries when hit, since the drop in
  `drop_and_set_mario_action()` is skipped.
- When the caller gets `FALSE` it sets `sDelayInvincTimer`, which only
  holds off the safe-time countdown for that frame.
- Mario still makes his hurt sound and the camera still shakes.

## Skip Peach's letter and the Lakitu intro

**Source diff:** `cheats/patches/skip-peachs-letter-and-the-lakitu-intro.diff`
**Changes:** built on the Mac with the base cheat (`untagged/skip-peachs-letter-and-the-lakitu-intro.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:48:53

A new game starts with Mario standing on the castle grounds. Peach's
letter, the Lakitu flyover and the pipe Mario jumps out of are skipped.

**Mechanism:** `init_level()` (`src/game/level_update.c`) picks Mario's
first action. When the save file doesn't exist yet it sets
`ACT_INTRO_CUTSCENE`. That action's first step sets
`CAM_EVENT_START_INTRO`, which runs the camera cutscene with Peach's
letter and Lakitu, then raises the pipe. The patch makes the test always
take the "file exists" branch:

```c
                    if (TRUE) { // Cheat: was save_file_exists(gCurrSaveFileNum - 1)
                        set_mario_action(gMarioState, ACT_IDLE, 0);
```

**Evidence:** `act_intro_cutscene()` and its steps
(`intro_cutscene_hide_hud_and_mario()` to
`intro_cutscene_set_mario_to_idle()`, `mario_actions_cutscene.c`) are
the only code that starts the intro camera event. Mario's spawn point
(`MARIO_POS`, `levels/castle_grounds/script.c`, -1328, 260, 4664) is
where the pipe stands. `git apply --check` passes against `master`, and
it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Mario appears where the pipe would be, at the top of the pipe's
  height, so he may drop a short way to the ground first.
- The level opens with the star-shaped fade instead of the slow white
  fade of the intro.
- Peach's letter text is not shown at all. Nothing else in the game
  needs it.
- The file is still saved for the first time at the first star or other
  save point, as before.

## Debug level select is on

**Source diff:** `cheats/patches/debug-level-select-is-on.diff`
**Changes:** built on the Mac without the base cheat (`untagged/debug-level-select-is-on.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:48:54

Pressing Start at the title screen opens the developers' level select
("SELECT STAGE") instead of the file select. Every level, including the
Bowser fights and the castle areas, can be picked by number.

**Mechanism:** `gDebugLevelSelect` (`src/game/main.c`) is `FALSE` in
the shipped game, and nothing sets it to `TRUE`. The patch starts it as
`TRUE`:

```c
s8 gDebugLevelSelect = TRUE; // Cheat: was FALSE
```

`intro_regular()` (`src/menu/title_screen.c`) returns level ID
`100 + gDebugLevelSelect`, and the intro level script jumps to the level
select on 101. `intro_level_select()` then reads the controller:

- A or D-pad down: next level. B or D-pad up: previous level.
- D-pad right / left: 10 levels forward / back.
- Start: play that level.
- Z + Start + C-left + C-right: turn the level select off and go to the
  normal game.

**Evidence:** The flag is also read by:

- `play_mode_paused()`: "Exit Course" goes back to the level select.
- `level_update.c` warp code: a death, a star exit, a fall off the
  level and a game over all go back to the level select (the warp ops
  with `WARP_OP_TRIGGERS_LEVEL_SELECT`, `0x10`).
- `lvl_set_current_level()`: the act select screen is skipped.
- `init_level()`: Mario's start action is not set, so there is no intro
  cutscene.
- `update_mario_health()` (`mario.c`): no damage from poison gas, and
  no slow health loss in deep or cold water.

`git apply --check` passes against `master`, and it builds.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Built without the base cheat "Skip the logo and Mario head at power
  on". That cheat goes straight to the file select, which would never
  reach the level select. The logo and the Mario head screen are shown
  as normal.
- The level select always plays save file 4 and act 6
  (`gCurrSaveFileNum = 4; gCurrActNum = 6;`). Stars collected are saved
  to file 4.
- Level numbers with no level in them (`LEVEL_UNKNOWN_*`) are in the
  list and will most likely crash.
- It covers the "Turn on the debug level select" item under "Disabled
  code" too.

## Every jump goes much higher

**Source diff:** `cheats/patches/every-jump-goes-much-higher.diff`
**Changes:** built on the Mac with the base cheat (`untagged/every-jump-goes-much-higher.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:53:34

Every jump Mario makes starts 20 units/frame faster upward. A plain
jump goes about twice as high, and the triple jump, backflip and wall
kick go much higher than normal.

**Mechanism:** `set_mario_y_vel_based_on_fspeed()` (`src/game/mario.c`)
sets the starting upward speed of a jump:

```c
    m->vel[1] = initialVelY + get_additive_y_vel_for_jumps() + m->forwardVel * multiplier;
```

`get_additive_y_vel_for_jumps()` (`src/game/mario_step.c`) is a stub
that always returns 0. The decomp notes say it was probably meant for
the cut trampoline. The patch makes it return 20:

```c
f32 get_additive_y_vel_for_jumps(void) {
    return 20.0f; // Cheat: was 0.0f
}
```

**Evidence:** `set_mario_y_vel_based_on_fspeed()` is called 11 times in
`set_mario_action_airborne()`: the jump, the holding jump, the double
and triple jumps, the flying triple jump (Wing Cap), the backflip, the
side flip, the wall kick, the jump from the top of a pole, the steep
jump, the water jump out of water, the shell jump and the long jump.
Nothing else calls the stub. Gravity is 4 per frame, so a standing jump
(42) peaks at about 62²/8 = 480 units instead of 42²/8 = 220, and a
triple jump (69) at about 89²/8 = 990 instead of 595. `git apply
--check` passes against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Falls of more than 1150 units hurt Mario (`check_fall_damage()`). The
  triple jump's peak stays under that on flat ground, but a high jump
  off a ledge will hurt sooner than before.
- Releasing A early still cuts a jump short, as before.
- The long jump also goes higher (50 instead of 30), so it lasts longer
  and goes further too. "Long jumps go twice as far" is the change for
  distance only.
- The burning jump, the lava boost, the dive and the kicks set their
  speed without this function and are not changed.
- Some places are now reachable without the intended route, and Mario
  can hit ceilings he never reached before.

## Long jumps go twice as far

**Source diff:** `cheats/patches/long-jumps-go-twice-as-far.diff`
**Changes:** built on the Mac with the base cheat (`untagged/long-jumps-go-twice-as-far.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:53:35

A long jump from a full run starts at twice the normal forward speed
and keeps it in the air, so it covers about twice the distance. Its
height is unchanged.

**Mechanism:** In `set_mario_action_airborne()` (`src/game/mario.c`)
the long jump multiplies Mario's speed by 1.5 and caps it at 48. In
the air, `update_air_with_turn()` and `update_air_without_turn()`
(`mario_actions_airborne.c`) take 1 off each frame while the speed is
over a "drag threshold", which is 48 for the long jump. The patch
doubles all three:

```c
            if ((m->forwardVel *= 3.0f) > 96.0f) { // Cheat: was 1.5f and 48.0f
                m->forwardVel = 96.0f;
            }
...
        dragThreshold = m->action == ACT_LONG_JUMP ? 96.0f : 32.0f; // Cheat: was 48.0f
```

**Evidence:** Mario's top running speed is 32, so a long jump from a
run now starts at 96 instead of 48. The vertical speed (30) is set
before, by `set_mario_y_vel_based_on_fspeed()`, and is not changed, so
the time in the air is the same. `git apply --check` passes against
`master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- A long jump from a slow start (16 or less) is still the short, slow
  long jump, but it moves 3 times its start speed.
- Backward long jumps are not capped, as in the original game (the
  backward long jump glitch). They now start at 3 times the speed
  instead of 1.5.
- Mario hits walls at twice the speed. Wall bonks still work, but thin
  walls and edges may be skipped more often at 96 units a frame.

## Mario walks through walls

**Source diff:** `cheats/patches/mario-walks-through-walls.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-walks-through-walls.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:58:09

Walls don't stop Mario. He walks, runs, jumps and swims through them,
as long as there is floor on the other side.

**Mechanism:** `resolve_and_return_wall_collisions()`
(`src/game/mario.c`) finds the walls near a point, pushes the point out
of them and returns the last wall. Only Mario's code calls it. The patch
returns `NULL` at the top, so the point is never pushed and no wall is
reported:

```c
    // Cheat: Mario is never pushed out of walls.
    if (TRUE) {
        return NULL;
    }
```

**Evidence:** The callers are the ground and air quarter steps
(`perform_ground_quarter_step()`, `perform_air_quarter_step()`,
`mario_step.c`), the swimming step (`mario_actions_submerged.c`), the
ceiling-hang step (`mario_actions_automatic.c`), a cutscene step
(`mario_actions_cutscene.c`) and `check_kick_or_punch_wall()`
(`interaction.c`). Objects and the camera use `find_wall_collisions()`
directly and are not changed. `git apply --check` passes against
`master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Floors and ceilings still work. Mario stops at the edge of the level,
  where there is no floor (`floor == NULL` stops the step), and he can't
  walk into a space lower than his height.
- Walking into a raised block or a hill side puts Mario inside it,
  standing on the floor below. He may fall through to a lower floor or
  get stuck.
- No wall bonks and no wall kicks, since there is never a wall. Punches
  and kicks don't bounce off walls either.
- Lava walls (`SURFACE_BURNING` walls) no longer burn Mario.
- Doors are objects, so touching one still opens it as before.
- The camera still collides with walls, so the view can be blocked when
  Mario is inside or behind one.

## Mario walks on water

**Source diff:** `cheats/patches/mario-walks-on-water.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-walks-on-water.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 21:58:10

Mario walks and lands on the water surface as if it were floor, the way
he does when riding a Koopa shell. He never falls into water from above.

**Mechanism:** The ground and air quarter steps
(`src/game/mario_step.c`) already have code for the shell: when the floor
is under the water, the water surface becomes the floor
(`gWaterSurfacePseudoFloor`). The patch drops the shell test in both
places:

```c
    if (floorHeight < waterLevel) { // Cheat: was (m->action & ACT_FLAG_RIDING_SHELL) && ...
        floorHeight = waterLevel;
        floor = &gWaterSurfacePseudoFloor;
```

**Evidence:** Mario goes into the water only when he is 100 units under
the surface (`check_common_moving_cancels()`,
`check_common_airborne_cancels()` and others call
`set_water_plunge_action()` when `m->pos[1] < m->waterLevel - 100`).
Standing on the surface keeps him above that. `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The water floor has the type `SURFACE_VERY_SLIPPERY`, so Mario may
  slide on it like ice.
- Mario can't dive into water from above. Stars and coins under water
  (Jolly Roger Bay, Dire, Dire Docks, the castle moat and others) can't
  be reached that way.
- If Mario starts a level in the water, or comes up from it, he still
  swims. Once he jumps out he lands on the surface.
- The swimming step (`perform_water_step()`) is not changed.

## Every cannon is already open

**Source diff:** `cheats/patches/every-cannon-is-already-open.diff`
**Changes:** built on the Mac with the base cheat (`untagged/every-cannon-is-already-open.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:02:31

Every cannon in every course is open from the first visit. There is no
need to talk to the pink Bob-omb Buddy first.

**Mechanism:** `save_file_is_cannon_unlocked()` (`src/game/save_file.c`)
reads bit 7 of the current course's `courseStars` byte. The Bob-omb
Buddy sets that bit with `save_file_set_cannon_unlocked()`. The patch
always returns `TRUE`:

```c
s32 save_file_is_cannon_unlocked(void) {
    // Cheat: every cannon is always open.
    return TRUE;
}
```

**Evidence:** The only caller is the cannon lid (`bhvCannonClosed`,
`src/game/behaviors/cannon_door.inc.c`). When the function returns
`TRUE`, `bhv_cannon_closed_init()` spawns a working cannon
(`bhvCannon`) and removes the lid. The lids are placed in Bob-omb
Battlefield, Whomp's Fortress, Jolly Roger Bay, Cool, Cool Mountain,
Shifting Sand Land, Snowman's Land, Wet-Dry World, Tall, Tall Mountain,
Tiny-Huge Island, Rainbow Ride and Wing Mario Over the Rainbow (the
`macro_cannon_closed` lines and one `OBJECT` in `levels/bob/script.c`).
The bit is not written to the save file. `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The castle grounds cannon is a different object (`macro_cannon_open`
  under a grate that needs 120 stars) and is not changed. See "The
  castle grounds cannon grate is always open".
- The Bob-omb Buddy still says his "I'll open the cannon" lines. The
  camera cutscene that shows the cannon opening is skipped, since there
  is no closed cannon left for it to show.

## King Bob-omb and Whomp King go down in one hit

**Source diff:** `cheats/patches/king-bob-omb-and-whomp-king-go-down-in-one-hit.diff`
**Changes:** built on the Mac with the base cheat (`untagged/king-bob-omb-and-whomp-king-go-down-in-one-hit.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:07:21

King Bob-omb (the Big Bob-omb in Bob-omb Battlefield) is beaten by one
throw instead of three, and the Whomp King in Whomp's Fortress by one
ground pound on his back instead of three.

**Mechanism:** Both bosses start with `oHealth` 3. It is set in their
behavior scripts (`bhvKingBobomb` and `bhvWhompKingBoss`,
`data/behavior_data.c`) and set again while they wait for Mario
(`king_bobomb_act_0()` in `king_bobomb.inc.c`, and the Whomp King's
first action in `whomp.inc.c`). The patch changes all four to 1:

```c
        o->oHealth = 1; // Cheat: was 3
```

**Evidence:** King Bob-omb loses 1 health when he lands after a throw
(`king_bobomb_act_4()`) and goes to his defeat action 7 when it reaches
0. The Whomp King loses 1 health per ground pound
(`king_whomp_on_ground()`) and goes to action 8 at 0. `git apply
--check` passes against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Throwing King Bob-omb off his hill still does no damage, as before.
- The fight intro text and the star after the fight are unchanged.
- Other bosses (Big Bully, Eyerok, Wiggler, Big Boo) are not changed.

## Final Bowser goes down after one bomb

**Source diff:** `cheats/patches/final-bowser-goes-down-after-one-bomb.diff`
**Changes:** built on the Mac with the base cheat (`untagged/final-bowser-goes-down-after-one-bomb.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:07:22

Bowser in the Sky is beaten by one bomb instead of three. The first two
Bowser fights already take one bomb each, so they are unchanged.

**Mechanism:** `bhv_bowser_init()` (`src/game/behaviors/bowser.inc.c`)
sets Bowser's health from a table indexed by the fight (Dark World,
Fire Sea, Sky):

```c
s8 sBowserHealth[] = { 1, 1, 1 }; // Cheat: was { 1, 1, 3 }
```

**Evidence:** Each bomb takes 1 health (`bowser_check_hit_mine()` in
`bowser_act_thrown()`), and at 0 Bowser goes to `BOWSER_ACT_DEAD`.
`git apply --check` passes against `master`, and it builds with the
base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Some of the last fight's code keys on 1 health, which is now its
  health from the start:
  - Bowser turns slowly toward Mario (`bowser_act_walk_to_mario()`
    uses turn speed `0x200` at 1 health).
  - The outer parts of the arena start to fall as soon as Mario grabs
    Bowser (`bowser_falling_platform.inc.c` starts the fall when
    `oHealth == 1` and Bowser is held or dancing). In the normal game
    that happens only in the last third of the fight.
- The ending cutscene and the Grand Star are unchanged.

## Goombas move twice as fast

**Source diff:** `cheats/patches/goombas-move-twice-as-fast.diff`
**Changes:** built on the Mac with the base cheat (`untagged/goombas-move-twice-as-fast.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:12:30

Every Goomba, tiny or huge, walks and chases Mario at twice the normal
speed and gets up to speed twice as fast. Their walk animation speeds
up to match.

**Mechanism:** `goomba_act_walk()` (`src/game/behaviors/goomba.inc.c`)
moves the Goomba's speed toward `oGoombaRelativeSpeed * oGoombaScale`
by 0.4 per frame. The relative speed is 4/3 when wandering and 20 when
chasing Mario. The patch doubles both the target speed and the step:

```c
    obj_forward_vel_approach(o->oGoombaRelativeSpeed * o->oGoombaScale * 2.0f, 0.8f);
```

**Evidence:** `bhv_goomba_update()` sets the walk animation speed from
`oForwardVel / oGoombaScale * 0.4`, so the faster speed also gives a
faster walk. This is the only place the walking Goomba's speed is set.
The tests on `oGoombaRelativeSpeed` (footstep sound, the jump before a
chase) are unchanged. `git apply --check` passes against `master`, and
it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Goombas turn at the same rate, so a fast chasing Goomba may overshoot
  Mario more often.
- Goombas reach the edge of their home area sooner and turn back more
  often.
- "Bob-ombs are Goombas" and "Bob-ombs move like Goombas" run the
  Goomba behavior, so those Bob-ombs also get faster if combined.

## Chain Chomp breaks free right away

**Source diff:** `cheats/patches/chain-chomp-breaks-free-right-away.diff`
**Changes:** built on the Mac with the base cheat (`untagged/chain-chomp-breaks-free-right-away.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:12:31

In Bob-omb Battlefield, the Chain Chomp breaks free when Mario first
comes near, without Mario pounding its post. It lunges around, breaks
its gate and jumps away, so the star behind the gate is open.

**Mechanism:** The Chain Chomp spawns its wooden post as a child
(`SPAWN_CHILD_WITH_PARAM(... bhvWoodenPost)` in `bhvChainChomp`), so
the post's `parentObj` is the Chomp. When the post is pounded all the
way in, `bhv_wooden_post_update()`
(`src/game/behaviors/chain_chomp.inc.c`) sets the Chomp's
`oChainChompReleaseStatus` to `CHAIN_CHOMP_RELEASED_TRIGGER_CUTSCENE`
and sets its own `parentObj` to itself so it does this only once. The
patch does the same thing at the top of the function, on the post's
first frame:

```c
    // Cheat: release the chain chomp at once, as if the post was pounded in.
    if (o->parentObj != o) {
        o->parentObj->oChainChompReleaseStatus = CHAIN_CHOMP_RELEASED_TRIGGER_CUTSCENE;
        o->parentObj = o;
    }
```

**Evidence:** The Chomp loads its chain when Mario comes within 3000
units (`chain_chomp_act_uninitialized()`). In `chain_chomp_act_move()`
the release status then runs the normal sequence:
`chain_chomp_released_trigger_cutscene()` (waits until Mario can enter
the cutscene), `..._lunge_around()`, `..._break_gate()`,
`..._jump_away()` and `..._end_cutscene()`. The post is the one the
Chomp spawned, so setting `parentObj = o` keeps the post from writing
to the Chomp again after it is deleted. `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The Chomp is a macro object, so it comes back on each visit to the
  course and breaks free again each time, with its cutscene.
- The puzzle jingle (`play_puzzle_jingle()`) is not played, since the
  post is never pounded.
- Pounding the post now only sinks it. The coins for circling the post
  still work.
- If Mario is in an action that can't enter a cutscene, the release
  waits until he is.

## Thwomps and small Whomps freeze in place

**Source diff:** `cheats/patches/thwomps-and-small-whomps-freeze-in-place.diff`
**Changes:** built on the Mac with the base cheat (`untagged/thwomps-and-small-whomps-freeze-in-place.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:17:38

Every Thwomp (Whomp's Fortress, Tick Tock Clock) and the Grindel in
Shifting Sand Land rises once when it loads and then stays at the top.
Small Whomps in Whomp's Fortress stand still where they start and never
walk or fall on Mario.

**Mechanism:** Thwomps and the Grindel run `bhv_grindel_thwomp_loop()`
(`src/game/behaviors/thwomp.inc.c`). They start in the raise action,
then wait at the top for 10 to 39 frames before they drop. The patch
makes the wait never end:

```c
    if (FALSE) { // Cheat: was o->oTimer > o->oGrindelThwompRandomTimer
        o->oAction = GRINDEL_THWOMP_ACT_LOWER;
```

A small Whomp stays in `whomp_init()` (`src/game/behaviors/whomp.inc.c`)
until Mario is within 500 units, then patrols and falls on him. The
patch returns early for small Whomps, so they never leave it. It also
sets their walk animation to step 1/65536 of a frame per frame, so they
don't walk in place. (An animation step of 0 means "1 frame per frame"
in `geo_update_animation_frame()`, so 0 can't be used.)

```c
    if (o->oBhvParams2ndByte == WHOMP_BP_SMALL) {
        cur_obj_init_animation_with_accel_and_sound(0, 1.0f / 65536.0f);
        return;
    }
```

**Evidence:** `bhvThwomp`, `bhvThwomp2` and `bhvGrindel` all call
`bhv_grindel_thwomp_loop()`. Placements: `levels/wf/script.c` (2
Thwomps, 2 small Whomps), `levels/ttc/script.c` (1 Thwomp) and
`levels/ssl/script.c` (1 Grindel). The early return also skips the
pound sound (`whomp_play_sfx_from_pound_animation()`), which would
otherwise play every frame on a held animation frame 0. The Whomp King
(`WHOMP_BP_KING`) runs the rest of `whomp_init()` as before. `git apply
--check` passes against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Thwomps stay up, not down, so paths under them stay open. Mario can no
  longer ride one up from the floor. The Tick Tock Clock star "Stomp on
  the Thwomp" may be harder or not possible.
- A frozen small Whomp never falls, so Mario can't ground pound its back
  to beat it, and its 5 coins can't be collected.
- The Whomp King and the Thwomp-like objects in other levels (Bowser
  levels' moving blocks, Tox boxes) are not changed.
- The fight intro of the Whomp King is not affected.

## Bob-omb fuses burn ten times as fast

**Source diff:** `cheats/patches/bob-omb-fuses-burn-ten-times-as-fast.diff`
**Changes:** built on the Mac with the base cheat (`untagged/bob-omb-fuses-burn-ten-times-as-fast.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:17:39

A Bob-omb blows up about half a second after its fuse is lit,
instead of after five seconds. This covers Bob-ombs that see
Mario, and Bob-ombs Mario picks up.

**Mechanism:** While `oBobombFuseLit` is 1, `bhv_bobomb_loop()`
(`src/game/behaviors/bobomb.inc.c`) adds 1 to `oBobombFuseTimer` each
frame, and the Bob-omb explodes when the timer passes 150. The patch
adds 10:

```c
            o->oBobombFuseTimer += 10; // Cheat: was o->oBobombFuseTimer++;
```

The timer passes 150 after 16 frames instead of 151.

**Evidence:** The fuse is lit when a patrolling Bob-omb turns to chase
Mario (`bobomb_act_patrol()`) and when Mario holds one
(`bobomb_held_loop()`). The tests `oBobombFuseTimer > 150` in
`generic_bobomb_free_loop()`, `stationary_bobomb_free_loop()` and
`bobomb_held_loop()` are unchanged. Nothing else reads the timer. The
smoke test `!(dustPeriodMinus1 & oBobombFuseTimer)` is now true every
frame, so the fuse smokes every frame. `git apply --check` passes
against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Chasing Bob-ombs usually explode before they reach Mario.
- A Bob-omb Mario picks up makes him drop it and explodes about
  half a second later, so carrying and throwing Bob-ombs is hard.
- King Bob-omb, the pink Bob-omb Buddies and the Bob-ombs in Bowser
  fights (mines) are other objects and are not changed.

## Lakitu throws Bob-ombs instead of Spinies

**Source diff:** `cheats/patches/lakitu-throws-bob-ombs-instead-of-spinies.diff`
**Changes:** built on the Mac with the base cheat (`untagged/lakitu-throws-bob-ombs-instead-of-spinies.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:22:49

The Lakitus in Rainbow Ride and Tiny-Huge Island still throw a Spiny
egg, but the egg turns into a black Bob-omb where it lands. The Bob-omb
walks around and chases Mario like any other Bob-omb.

**Mechanism:** When a thrown egg lands, `spiny_act_thrown_by_lakitu()`
(`src/game/behaviors/spiny.inc.c`) changes its model to `MODEL_SPINY`
and starts the Spiny walk action. The patch spawns a Bob-omb at that
spot and deletes the egg:

```c
            cur_obj_play_sound_2(SOUND_OBJ_SPINY_UNK59);
            spawn_object(o, MODEL_BLACK_BOBOMB, bhvBobomb);
            obj_mark_for_deletion(o);
            return;
```

**Evidence:** Both levels load `script_func_global_1`, which has
`MODEL_BLACK_BOBOMB` (`levels/rr/script.c`, `levels/thi/script.c`).
`bhvBobomb` starts with `DROP_TO_FLOOR()` and `SET_HOME()`. Spawning it
from the landed egg puts it on a real floor. (Spawning it from the
Lakitu would drop it to a floor height of -11000 over a pit.) A new
object's fields are zeroed (`src/game/spawn_object.c`), so its
`oBhvParams2ndByte` is `BOBOMB_BP_STYPE_GENERIC` (0), the walking kind,
and it drops a coin when beaten. The bob-omb respawner
(`bhv_respawner_loop()`) spawns Bob-ombs with `spawn_object()` the same
way. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- A Lakitu holds at most 3 Spinies at a time (`oEnemyLakituNumSpinies
  < 3`), and the count goes down only when a Spiny is beaten or
  despawns. The Bob-ombs never lower it, so each Lakitu throws 3 eggs
  in all on each visit, then stops.
- An exploded Bob-omb leaves a respawner where it landed, as all
  walking Bob-ombs do. It comes back when Mario is 3000 units away.
- The egg still looks like a Spiny egg in the air.
- An egg that lands in a pit or deep water may not count as landed and
  falls on as before.

## Bullet Bill fires without a wind-up

**Source diff:** `cheats/patches/bullet-bill-fires-without-a-wind-up.diff`
**Changes:** built on the Mac with the base cheat (`untagged/bullet-bill-fires-without-a-wind-up.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:22:50

The Bullet Bill in Whomp's Fortress (acts 2 to 6) fires the moment
Mario comes into range, instead of creeping out of its cannon and
shaking for almost a second first.

**Mechanism:** `bullet_bill_act_2()`
(`src/game/behaviors/bullet_bill.inc.c`) creeps forward for 40 frames,
shakes for 10, then flies at speed 30 from frame 50 (with the cannon
sound at frame 50). The patch sets the timer to 50 at the start:

```c
    // Cheat: skip the 50-frame wind-up and fire at once.
    if (o->oTimer < 50) {
        o->oTimer = 50;
    }
```

**Evidence:** `bullet_bill_act_1()` starts action 2 when Mario is 400
to 1500 units away and in front. The action change resets `oTimer` to 0
after the behavior runs (`src/engine/behavior_script.c`), so on its
first frame action 2 sees 0, sets 50, and plays the cannon sound
(`oTimer == 50`). The flight still ends at frame 150 or on a wall hit,
and the Bullet Bill reloads and can fire again right away. There is one
Bullet Bill in the game (`levels/wf/script.c`). `git apply --check`
passes against `master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Flight speed and homing are unchanged. Shots come closer together
  only by the 50 frames of the wind-up.
- The Bullet Bill still doesn't check for walls until frame 70, as
  before.

## Boos never vanish

**Source diff:** `cheats/patches/boos-never-vanish.diff`
**Changes:** built on the Mac with the base cheat (`untagged/boos-never-vanish.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:27:00

Boos stay solid when Mario looks at them. They keep chasing him, and he
can punch, kick or jump on them from any side, not only from behind.

**Mechanism:** `boo_vanish_or_appear()`
(`src/game/behaviors/boo.inc.c`) makes a Boo appear (target opacity 255)
only when Mario is not facing it, and fade to 40 when he is. The patch
adds `TRUE ||` to the test, so the Boo always appears:

```c
    if (TRUE // Cheat: Boos always appear (was no "TRUE ||")
        || relativeAngleToMario > relativeAngleToMarioThreshhold
        || relativeMarioFaceAngle < relativeMarioFaceAngleThreshhold) {
```

**Evidence:** `boo_chase_mario()` calls it. When it returns TRUE
(opacity over 180), the Boo gets `INTERACT_BOUNCE_TOP` and moves toward
Mario. When it returns FALSE, the Boo gets interact type 0 and stops,
so Mario can't hit it. `boo_chase_mario()` is called by small Boos
(`boo_act_1()`), Big Boos (`big_boo_act_1()`) and the Boo that carries
the cage (`boo_with_cage_act_1()`). `git apply --check` passes against
`master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Boos also never stop to hide, so they chase Mario all the time.
- All three Big Boo fights and the Big Boo's Haunt cage Boo get easier.
- Boos still fade during the hit animation and when they die, as
  before.

## Enemies drop a blue coin

**Source diff:** `cheats/patches/enemies-drop-a-blue-coin.diff`
**Changes:** built on the Mac with the base cheat (`untagged/enemies-drop-a-blue-coin.z64`).
No single-cheat BPS was made.
**Recorded:** 2026-12-17 22:27:01

Every enemy that dies through the shared enemy code drops one blue coin
(worth 5) instead of its yellow coins. This covers Goombas, Koopas,
Spinies, Piranha Plants, Pokeys, Snufits, Fly Guys, Swoops, Monty
Moles, Skeeters and others.

**Mechanism:** `obj_die_if_health_non_positive()`
(`src/game/obj_behaviors_2.c`) spawns a blue coin only when
`oNumLootCoins` is negative (Huge Goombas and the Pokey head, through
`ATTACK_HANDLER_SQUISHED_WITH_BLUE_COIN`). Otherwise it drops
`oNumLootCoins` yellow coins. The patch always takes the blue coin path
and clears the yellow coin count, because the function then calls
`obj_spawn_loot_yellow_coins()` a second time:

```c
        if (TRUE) { // Cheat: was o->oNumLootCoins < 0
            spawn_object(o, MODEL_BLUE_COIN, bhvSpawnedBlueCoin);
            o->oNumLootCoins = 0; // Cheat: no yellow coins as well
        } else {
```

**Evidence:** It is called from `obj_check_attacks()`,
`obj_act_knockback()`, `obj_act_squished()` and the lava death checks
in the same file. The behaviors that use these are in `goomba`,
`koopa`, `spiny`, `piranha_plant`, `fire_piranha_plant`, `pokey`,
`snufit`, `fly_guy`, `swoop`, `monty_mole`, `skeeter`, `klepto`,
`wiggler`, `mr_blizzard`, `enemy_lakitu`, `bubba`, `haunted_chair`,
`mad_piano` and others (`src/game/behaviors/*.inc.c`). `MODEL_BLUE_COIN`
is a common model in every level. `git apply --check` passes against
`master`, and it builds with the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Enemies that normally drop no coins also drop a blue coin now.
- Enemies with their own death code are not changed: Bob-ombs, Boos,
  Scuttlebugs, Bullies, Chuckyas, Whomps, Amps and bosses.
- An enemy that normally drops more than 5 coins now drops fewer.
- More coins can make 100-coin stars much easier.

## The frame counter sets how high Mario jumps

**Source diff:** `cheats/patches/the-frame-counter-sets-how-high-mario-jumps.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-frame-counter-sets-how-high-mario-jumps.z64`).
The patch adds code, so the functions after it move. No single-cheat BPS
was made.
**Recorded:** 2026-12-18 17:50:50

Each jump is between normal height and almost 4 times as high. It depends
on the moment Mario leaves the ground.

**Mechanism:** This is the SM64 version of the SMW cheat "The frame
counter sets how high Mario jumps". `set_mario_y_vel_based_on_fspeed()`
(`src/game/mario.c`) sets the upward speed of most jumps. The patch adds
one line at its end:

```c
    m->vel[1] *= 1.0f + (gGlobalTimer & 63) / 64.0f;
```

The low 6 bits of the counter make the jump speed 1.0 to 1.98 times
normal. It climbs for about 2 seconds, then starts again at 1.0.

**Evidence:** `gGlobalTimer` (`src/game/game_init.c`) goes up by 1 in
`display_and_vsync()`, once per game frame (30 a second), and is never
reset. `set_mario_action_airborne()` calls the changed
function for the single, double and triple jump, backflip, side flip,
wall kick, long jump, water jump and others. The `& 63` is in the
compiled code. `git apply --check` passes against `master`, and it builds with the
base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Moves that set their speed in another way don't change: the jump kick,
  the slide kick, and the bounces from lava and from burning.
- A high jump can end in fall damage.
- Changes the same function as "The save file sets how high Mario jumps".

## The frame counter picks what comes out of ! blocks

**Source diff:** `cheats/patches/the-frame-counter-picks-what-comes-out-of-exclamation-blocks.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-frame-counter-picks-what-comes-out-of-exclamation-blocks.z64`).
The patch adds code, so the functions after it move. No single-cheat BPS
was made.
**Recorded:** 2026-12-18 17:50:50

Every ! block gives one of 8 things, and the moment it breaks decides
which one.

**Mechanism:** This is the frame counter version of the GameShark cheat
"Your coin count picks what comes out of ! blocks". When a ! block
breaks, `exclamation_box_act_4()`
(`src/game/behaviors/exclamation_box.inc.c`) looks up the block's own
number (`oBhvParams2ndByte`) in `sExclamationBoxContents`. The patch
looks up the last 3 bits of the frame counter:

```c
    // Cheat: was o->oBhvParams2ndByte
    exclamation_box_spawn_contents(sExclamationBoxContents, gGlobalTimer & 7);
```

| Counter | Contents |
| --- | --- |
| 0 | Wing Cap |
| 1 | Metal Cap |
| 2 | Vanish Cap |
| 3 | Koopa shell |
| 4 | One coin |
| 5 | Three coins |
| 6 | Ten coins |
| 7 | 1-Up that walks |

**Evidence:** `gGlobalTimer` (`src/game/game_init.c`) goes up by 1 in
`display_and_vsync()`, once per game frame (30 a second), and is never
reset. The table has an entry for each number from 0 to 7.
In the compiled code, the second argument is the counter `& 7`.
`git apply --check` passes against `master`, and it builds with the
base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The result changes 30 times a second, so it looks random.
- Stars can't come out of ! blocks, so stars that need a ! block can't be
  collected.
- Whether the block comes back later still depends on its own number.
- Cap blocks that are still see-through (switch not pressed) stay that
  way.

## The frame counter sets how long each Bob-omb's fuse is

**Source diff:** `cheats/patches/the-frame-counter-sets-how-long-each-bob-ombs-fuse-is.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-frame-counter-sets-how-long-each-bob-ombs-fuse-is.z64`).
The patch adds code, so the functions after it move. No single-cheat BPS
was made.
**Recorded:** 2026-12-18 17:50:50

Each Bob-omb blows up between 0.8 and 5 seconds after its fuse is lit.
Normally it always takes 5 seconds.

**Mechanism:** This is the SM64 version of the SMB2 cheat with the same
idea. While `oBobombFuseLit` is 1, `bhv_bobomb_loop()`
(`src/game/behaviors/bobomb.inc.c`) adds 1 to `oBobombFuseTimer` each
frame, and the Bob-omb explodes when the timer passes 150. The patch
gives the timer a head start on the first lit frame:

```c
            if (o->oBobombFuseTimer == 0) {
                o->oBobombFuseTimer = gGlobalTimer & 127;
            }
```

The timer starts at 0 to 127, so 24 to 151 frames are left.

**Evidence:** `gGlobalTimer` (`src/game/game_init.c`) goes up by 1 in
`display_and_vsync()`, once per game frame (30 a second), and is never
reset. The fuse is lit when a patrolling Bob-omb turns to
chase Mario and when Mario holds one. The timer goes up by 1 in the same
frame as the head start, so it is never 0 again, and the head start
happens once per Bob-omb. The `& 127` is in the compiled code.
`git apply --check` passes against `master`, and it builds with the
base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- A Bob-omb with a short fuse starts with the fast smoke that normally
  comes just before the explosion.
- Bob-ombs that are lit in the same frame get the same fuse.
- Picking up a lit Bob-omb doesn't change its fuse.
- King Bob-omb, the pink Bob-omb Buddies and Bowser's mines are other
  objects and are not changed.
- Changes the same code as "Bob-omb fuses burn ten times as fast".

## Koopa the Quick runs half as fast

**Source diff:** `cheats/patches/koopa-the-quick-runs-half-as-fast.diff`
**Changes:** ROM `0x000B8200: 3C0140C0 → 3C014040`, `0x000B8218: 3C014080 → 3C014000`.
Built on the Mac with the base cheat (`untagged/koopa-the-quick-runs-half-as-fast.z64`). No single-cheat BPS
was made.
**Recorded:** 2026-12-18 18:12:26

Both races against Koopa the Quick are much easier to win.

**Mechanism:** `koopa_the_quick_act_race()` (`src/game/behaviors/koopa.inc.c`) sets `oKoopaAgility` to 4 in Bob-omb Battlefield and 6 in Tiny-Huge Island, and runs at `agility * 6` (more downhill). The patch uses 2 and 3.

**Evidence:** The same number also sets how fast he speeds up and turns, so he takes the same path. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- He still hurries (agility 8) if Mario finishes first or uses a cannon and is far away.
- His jumps go half as far, so he could get stuck at a gap or an edge on the way.

## Press L to refill Mario's health

**Source diff:** `cheats/patches/l-refills-marios-health.diff`
**Changes:** built on the Mac with the base cheat (`untagged/l-refills-marios-health.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Pressing L fills the power meter.

**Mechanism:** The patch adds a check at the start of `update_mario_health()` (`src/game/mario.c`): when L is pressed, `health` becomes `0x880` (full) and any damage still being counted down is dropped.

**Evidence:** `0x880` is the same maximum the function uses. The shipped game doesn't use L while you play. The check is inside `if (m->health >= 0x100)`, so it does nothing once Mario is dead. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- It also refills air underwater, because air is the same meter.
- Falling off a level or sinking in quicksand still kills Mario.

## Hold L and enemies can't hurt Mario

**Source diff:** `cheats/patches/hold-l-and-nothing-can-hurt-mario.diff`
**Changes:** built on the Mac with the base cheat (`untagged/hold-l-and-nothing-can-hurt-mario.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

While L is held, enemies, flames and shocks don't hurt Mario. He doesn't blink.

**Mechanism:** `mario_process_interactions()` (`src/game/interaction.c`) works out `sInvulnerable` each frame from Mario's action and his blink timer. The patch adds "or L is held".

**Evidence:** `sInvulnerable` is read by the code for damage, flames, shocks, Bullies and Snufit balls. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Lava, falls, gas, drowning and quicksand still hurt. They don't use this check.
- Enemies that grab and throw Mario can still grab him.

## L turns the debug text on and off

**Source diff:** `cheats/patches/l-turns-the-debug-text-on-and-off.diff`
**Changes:** built on the Mac with the base cheat (`untagged/l-turns-the-debug-text-on-and-off.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Press L to show or hide the developers' text: free memory (`MEM`), graphics buffer (`BUF`), and Mario's floor angle (`ANG`), speed (`SPD`) and action number (`STA`).

**Mechanism:** The text is drawn when `gShowDebugText` is set, but nothing in the shipped game sets it. The patch flips it on each L press in the main loop (`src/game/game_init.c`).

**Evidence:** `gShowDebugText` is read in `game_init.c`, `mario.c` and `rendering_graph_node.c`, and all three reads are in the US ROM. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Some letters may be missing, because the game's font doesn't have all of them.

## The debug text is always on

**Source diff:** `cheats/patches/the-debug-text-is-on.diff`
**Changes:** ROM `0x000E8598: 00000000 → 01000000`.
Built on the Mac with the base cheat (`untagged/the-debug-text-is-on.z64`). No single-cheat BPS
was made.
**Recorded:** 2026-12-18 18:12:26

The developers' text is on the screen from power on: `MEM`, `BUF`, `ANG`, `SPD` and `STA`.

**Mechanism:** `gShowDebugText` (`src/game/main.c`) starts as `FALSE`. The patch makes it `TRUE`.

**Evidence:** Nothing in the shipped game clears it: the key code function `handle_debug_key_sequences()` is never called. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Some letters may be missing, because the game's font doesn't have all of them.

## The debug speed bars are on

**Source diff:** `cheats/patches/the-debug-speed-bars-are-on.diff`
**Changes:** ROM `0x000E8594: 00000000 → 01000000`.
Built on the Mac with the base cheat (`untagged/the-debug-speed-bars-are-on.z64`). No single-cheat BPS
was made.
**Recorded:** 2026-12-18 18:12:26

Colored bars show how long the game, the sound and the graphics take in each frame. L switches between two views.

**Mechanism:** `gShowProfiler` (`src/game/main.c`) starts as `FALSE`. The patch makes it `TRUE`, and the main loop then calls `draw_profiler()` (`src/game/profiler.c`).

**Evidence:** `draw_profiler()` is in the US ROM, and its L check is the original code. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.

## No music

**Source diff:** `cheats/patches/no-music.diff`
**Changes:** built on the Mac with the base cheat (`untagged/no-music.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

There is no music. Sound effects still play.

**Mechanism:** `seq_player_play_sequence()` (`src/audio/external.c`) starts every song. The patch makes it return before it loads the song, unless it is for the sound effects player.

**Evidence:** Player 0 is level music, 1 is jingles and 2 is sound effects. The code that fades or stops music checks `enabled` first, and a player that never starts isn't enabled. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Short jingles, such as the star fanfare and the puzzle jingle, are silent too.

## The game runs at half speed

**Source diff:** `cheats/patches/the-game-runs-at-half-speed.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-game-runs-at-half-speed.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Everything moves at half speed. Music plays at normal speed.

**Mechanism:** `display_and_vsync()` (`src/game/game_init.c`) waits for the screen to refresh twice per game frame (30 frames a second). The patch waits two more times (15 a second).

**Evidence:** The added lines are copies of the original wait, `osRecvMesg(&gGameVblankQueue, ...)`. Sound runs in its own thread. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Motion is choppy, because the game draws half as many frames.

## Hold L for slow motion

**Source diff:** `cheats/patches/hold-l-for-slow-motion.diff`
**Changes:** built on the Mac with the base cheat (`untagged/hold-l-for-slow-motion.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

The game runs at a third of its speed while L is held.

**Mechanism:** This is the SM64 version of the SMW slow motion cheat. The patch makes `display_and_vsync()` (`src/game/game_init.c`) wait for 4 more screen refreshes per frame while L is held, so a frame takes 6 instead of 2.

**Evidence:** The added lines are copies of the original wait. The controller is read once per game frame. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Motion is choppy (10 frames a second) while L is held.
- It also works in menus and cutscenes.

## Mario floats unless A is held

**Source diff:** `cheats/patches/mario-floats-unless-a-is-held.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-floats-unless-a-is-held.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Mario falls slowly, like on the moon. Hold A to fall at the normal speed.

**Mechanism:** This is the SM64 version of the SMW cheat "Low gravity while the jump button is released". `apply_gravity()` (`src/game/mario_step.c`) takes 4 off Mario's upward speed each frame. The patch takes 1 while A is not held.

**Evidence:** The changed line is in the last branch, which most jumps and falls use. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Letting go of A early still cuts a jump short, as in the normal game. Then Mario floats down.
- Long jumps, slide kicks, flying, twirling and lava bounces have their own gravity and don't change.
- A long fall can still hurt Mario.

## Mario never falls fast

**Source diff:** `cheats/patches/mario-falls-slowly.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-falls-slowly.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Mario's falling speed stops at about a quarter of normal, so long falls are gentle and don't hurt him.

**Mechanism:** `apply_gravity()` (`src/game/mario_step.c`) lets Mario fall at up to 75 units a frame. The patch stops him at 20, except in a ground pound.

**Evidence:** `check_fall_damage()` only hurts Mario when he falls faster than 55, so these falls do no damage. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Jumps go as high as before, but Mario stays in the air longer.
- Long jumps, slide kicks and lava bounces have their own limit and don't change.

## Stomps launch Mario very high

**Source diff:** `cheats/patches/stomps-launch-mario-very-high.diff`
**Changes:** ROM `0x0000A2EC: 3C0641F0 → 3C0642A0`, `0x0000A444: 3C0641F0 → 3C0642A0`.
Built on the Mac with the base cheat (`untagged/stomps-launch-mario-very-high.z64`). No single-cheat BPS
was made.
**Recorded:** 2026-12-18 18:12:26

Jumping on an enemy sends Mario about 7 times as high as normal.

**Mechanism:** This is the SM64 version of the SMW cheat with the same name. A stomp calls `bounce_off_object(m, o, 30.0f)` (`src/game/interaction.c`), which sets Mario's upward speed. The patch uses `80.0f` in `interact_bounce_top()` and `interact_hit_from_below()`.

**Evidence:** 80 is the speed the game already uses for enemies that send Mario twirling. With gravity 4 it is about 800 units high, under the 1150 units where falls start to hurt. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Landing lower than the enemy can still end in fall damage.
- Bouncing on boxes doesn't change.

## Stomps don't hurt enemies

**Source diff:** `cheats/patches/stomps-dont-hurt-enemies.diff`
**Changes:** built on the Mac with the base cheat (`untagged/stomps-dont-hurt-enemies.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Mario bounces off enemies, but they just keep going.

**Mechanism:** This is the SM64 version of the SMW cheat with the same name. `interact_bounce_top()` and `interact_hit_from_below()` (`src/game/interaction.c`) call `attack_object()`, which tells the enemy it was hit. The patch skips that call for a stomp.

**Evidence:** `INT_HIT_FROM_ABOVE` is only a plain jump on top. A ground pound is a different type. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Ground pounds, punches, kicks and slides still work, so Wiggler can still be beaten with ground pounds.
- Bullies and boxes use other code and don't change.

## Punches and kicks don't hurt enemies

**Source diff:** `cheats/patches/punches-and-kicks-dont-hurt-enemies.diff`
**Changes:** built on the Mac with the base cheat (`untagged/punches-and-kicks-dont-hurt-enemies.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Punches and kicks push Mario back, but enemies don't notice them.

**Mechanism:** `interact_bounce_top()` and `interact_hit_from_below()` (`src/game/interaction.c`) call `attack_object()`, which tells the enemy it was hit. The patch skips that call for punches, kicks and trips.

**Evidence:** Slide kicks and fast dives are other types (`INT_SLIDE_KICK`, `INT_FAST_ATTACK_OR_SHELL`) and still work, like stomps. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Eyerok's hands use the same code, so punches and jump kicks can't beat Eyerok.
- Bullies, Spinies and boxes use other code and don't change.
- An enemy that isn't knocked away can touch Mario right after and hurt him.

## Nothing can take Mario's cap

**Source diff:** `cheats/patches/nothing-takes-marios-cap.diff`
**Changes:** built on the Mac with the base cheat (`untagged/nothing-takes-marios-cap.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Klepto, Ukiki, wind and Mr. Blizzard can't take Mario's cap.

**Mechanism:** The patch turns off the two places that remove the cap (`src/game/interaction.c`): `mario_blow_off_cap()`, for strong wind, and `mario_lose_cap_to_enemy()`, for Klepto and Ukiki.

**Evidence:** These functions have no other callers. When the second one returns `FALSE`, Klepto and Ukiki act as if Mario had no cap on. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- A cap that is already lost stays lost until you get it back.
- Mario still gets blown away and hurt as before.

## Every course starts with the Wing Cap on

**Source diff:** `cheats/patches/every-course-starts-with-the-wing-cap.diff`
**Changes:** built on the Mac with the base cheat (`untagged/every-course-starts-with-the-wing-cap.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Mario has the Wing Cap for the first minute of each of the 15 main courses.

**Mechanism:** `set_mario_initial_cap_powerup()` (`src/game/level_update.c`) puts a cap on Mario in the three cap courses. The patch adds the 15 main courses: Wing Cap, timer 1800.

**Evidence:** 1800 is a minute at 30 frames a second. `COURSE_IS_MAIN_COURSE()` is the game's own check for the 15 main courses, so the castle and the Bowser courses don't change. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The cap music plays instead of the course music for that minute.
- Warps inside a course can give a new cap, because they use the same code.
- It works before the Wing Cap switch is pressed.

## Bullies stand still

**Source diff:** `cheats/patches/bullies-stand-still.diff`
**Changes:** built on the Mac with the base cheat (`untagged/bullies-stand-still.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Bullies stay in one place and don't turn toward you while they stand at home.

**Mechanism:** This is the SM64 version of the SMW cheat "Every Chargin' Chuck stands there and does nothing". The patch sets the speeds in `bully_act_chase_mario()` and in the patrol code (`src/game/behaviors/bully.inc.c`) to 0.

**Evidence:** The changed speeds are the two patrol speeds (5) and the chase speeds (3, 20 and 30). `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- They still play their walking animation.
- They still move a little after a hit and when they back away from an edge.
  Those speeds (1 and 5) don't change.
- They turn toward Mario when he is close.
- Mario can still push them into the lava.
- Touching one still knocks Mario back.

## Bullies charge three times as fast

**Source diff:** `cheats/patches/bullies-charge-three-times-faster.diff`
**Changes:** ROM `0x000A6328: 3C0141A0 → 3C014270`, `0x000A636C: 3C0141F0 → 3C0142B4`.
Built on the Mac with the base cheat (`untagged/bullies-charge-three-times-faster.z64`). No single-cheat BPS
was made.
**Recorded:** 2026-12-18 18:12:26

Bullies run at Mario three times as fast.

**Mechanism:** This is the SM64 version of the SMW cheat "Chargin' Chuck charges at 3x speed". `bully_act_chase_mario()` (`src/game/behaviors/bully.inc.c`) uses speed 20 for small Bullies and 30 for big ones. The patch uses 60 and 90.

**Evidence:** The hit code uses the Bully's speed, so its hits should push Mario harder too. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Fast Bullies may run off the edge into the lava by themselves.

## A stomped Goomba splits into two tiny Goombas

**Source diff:** `cheats/patches/a-stomped-goomba-splits-into-two-tiny-goombas.diff`
**Changes:** built on the Mac with the base cheat (`untagged/a-stomped-goomba-splits-into-two-tiny-goombas.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:12:26

Jump on a normal Goomba and a tiny one appears on each side of it.

**Mechanism:** This is the SM64 version of the SMW cheat "Chargin' Chuck splits when stomped". `bhv_goomba_update()` (`src/game/behaviors/goomba.inc.c`) gets the attack type from `obj_handle_attacks()`. When it is a stomp on a normal-size Goomba, the patch spawns two tiny Goombas, 150 units to each side.

**Evidence:** Each tiny Goomba is made its own parent, so it doesn't change which Goombas of a group count as beaten. Goombas placed alone in a level work the same way. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Tiny Goombas don't split, and neither do the huge ones.
- Punches, kicks and ground pounds don't split a Goomba.
- Next to a wall, a tiny Goomba can appear inside the wall.

## L changes Mario's cap

**Source diff:** `cheats/patches/l-switches-marios-cap.diff`
**Changes:** built on the Mac with the base cheat (`untagged/l-switches-marios-cap.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Press L to put on the Wing Cap. Press it again for the Metal Cap, then the Vanish Cap, then the Wing Cap again.

**Mechanism:** The patch adds an L check to `execute_mario_action()` (`src/game/mario.c`). It sets the cap flag, 1800 frames (60 seconds) on the cap timer, and the cap music.

**Evidence:** The flags, timer and `play_cap_music()` are the ones the game uses when Mario touches a cap. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The TODO item said "the current cap". This version steps through all three instead.
- Each press starts the 60 seconds again.
- It works in the castle too.

## Debug cap buttons: hold Z and press the D-pad

**Source diff:** `cheats/patches/hold-z-and-press-the-d-pad-for-a-cap.diff`
**Changes:** built on the Mac with the base cheat (`untagged/hold-z-and-press-the-d-pad-for-a-cap.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Hold Z and press left for the Wing Cap, up for the Metal Cap, or right for the Vanish Cap.

**Mechanism:** `debug_update_mario_cap()` (`src/game/mario.c`) is a developers' function that nothing calls. The patch calls it three times in `execute_mario_action()`, once per cap.

**Evidence:** The function checks for Z and the button itself, and does nothing if Mario already wears that cap. It is `static` and unused, so the patch is needed to get it into the ROM. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The buttons and times (60, 20 and 20 seconds) are chosen for this patch. The original ones are not known.
- Caps add up: Mario can wear more than one kind at once.

## Press L to fly with the D-pad (debug free move)

**Source diff:** `cheats/patches/press-l-to-fly-with-the-d-pad.diff`
**Changes:** built on the Mac with the base cheat (`untagged/press-l-to-fly-with-the-d-pad.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Press L and Mario stops in a T-pose and floats. The stick moves him, D-pad up and down change his height, B makes him 4 times as fast, and A ends it.

**Mechanism:** `act_debug_free_move()` (`src/game/mario_actions_cutscene.c`) is the developers' free move action. Nothing starts it. The patch starts `ACT_DEBUG_FREE_MOVE` when L is pressed.

**Evidence:** The action is in the game's action list, so only the start was missing. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Let go of L after pressing it. While L is held he moves at 1/100 speed (original code).
- He can't fly through walls or floors: the function checks both.
- Ending it high up drops him, and a long fall can hurt.
- It does nothing while Mario can't be touched, for example in cutscenes.

## L exits the course

**Source diff:** `cheats/patches/l-exits-the-course.diff`
**Changes:** built on the Mac with the base cheat (`untagged/l-exits-the-course.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Press L in a course to go back to the castle at once. There is no need to pause or stand still.

**Mechanism:** The patch adds an L check to `play_mode_normal()` (`src/game/level_update.c`). It runs the same three steps as "EXIT COURSE" in `play_mode_paused()`.

**Evidence:** It is skipped in the castle, in demos, while text is on the screen, and while another warp or screen fade is running. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Unlike the pause menu, it also works in the air and while Mario moves.
- It works in the Bowser levels and secret levels too.

## L + Start collects the star

**Source diff:** `cheats/patches/l-and-start-collect-the-courses-star.diff`
**Changes:** built on the Mac with the base cheat (`untagged/l-and-start-collect-the-courses-star.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Hold L and press Start in a main course. The star of the act you chose is saved, and Mario leaves the course.

**Mechanism:** This is the SM64 version of the SMW cheat that beats the level with a button. The patch adds a check to `play_mode_normal()` (`src/game/level_update.c`). It calls `save_file_collect_star_or_key()` and then `level_trigger_warp()` with `WARP_OP_STAR_EXIT`.

**Evidence:** Those are the same two calls the game makes when Mario touches a star. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- It only works in the 15 main courses.
- It gives the star of the chosen act, even if another star is closer. To get star 3, choose star 3.
- The 100-coin star is not included.
- Start without L still pauses.

## The castle grounds play the title music

**Source diff:** `cheats/patches/castle-grounds-play-the-title-music.diff`
**Changes:** ROM `0x00454C04: 00000000 → 00020000`.
Built on the Mac with the base cheat (`untagged/castle-grounds-play-the-title-music.z64`). No single-cheat BPS
was made.
**Recorded:** 2026-12-18 18:23:48

The title screen song plays outside the castle, which normally has no music.

**Mechanism:** `levels/castle_grounds/script.c` sets the music to `SEQ_SOUND_PLAYER`, which means none. The patch sets `SEQ_MENU_TITLE_SCREEN`.

**Evidence:** It changes one value in the level script. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- While this song is the level music, `play_secondary_music()` does nothing, so songs that normally fade in over the level music won't play there.

## Mario's death animation takes 4 times as long

**Source diff:** `cheats/patches/marios-death-takes-4-times-as-long.diff`
**Changes:** built on the Mac with the base cheat (`untagged/marios-death-takes-4-times-as-long.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

When Mario dies on land, he falls over in slow motion.

**Mechanism:** `common_death_handler()` (`src/game/mario_actions_cutscene.c`) plays the animation and leaves the level at a set animation frame. The patch plays the animation at a quarter of its speed (`0x4000`; `0x10000` is normal).

**Evidence:** Five deaths use this function: falling over, electric shock, gas, on his back and on his stomach. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Drowning, quicksand, being eaten and falling off a level use other code and don't change.
- The thud when he falls on his back or stomach can repeat, because the animation stays on that frame for 4 game frames.

## Mario swims in the air

**Source diff:** `cheats/patches/mario-swims-in-the-air.diff`
**Changes:** built on the Mac with the base cheat (`untagged/mario-swims-in-the-air.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

In the 15 main courses Mario swims everywhere, as if the whole course were under water.

**Mechanism:** This is the SM64 version of the SMW cheat with the same idea. `update_mario_geometry_inputs()` (`src/game/mario.c`) looks up the water level. The patch sets it to 20000 for Mario. It also keeps him from being moved to the surface, and stops the loss of air.

**Evidence:** Only `m->waterLevel` changes, so other objects and the drawn water stay the same. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Mario can't run, jump, punch or stomp, so some stars can't be reached.
- The castle, Bowser levels and secret levels are normal, because Mario couldn't open doors there.
- He doesn't lose air, but he also doesn't get health back at the surface.
- With the Metal Cap he sinks and walks, as under water.

## Every landing is a ground pound

**Source diff:** `cheats/patches/every-landing-is-a-ground-pound.diff`
**Changes:** built on the Mac with the base cheat (`untagged/every-landing-is-a-ground-pound.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Each time Mario lands from a jump or fall, he lands like a ground pound, and the screen shakes.

**Mechanism:** This is the SM64 version of the SMW cheat "Yoshi ground pound on every landing". The patch changes the landing in `common_air_action_step()` (`src/game/mario_actions_airborne.c`) to start `ACT_GROUND_POUND_LAND`, with the same sound, stars and camera shake.

**Evidence:** `ACT_GROUND_POUND_LAND` is the action the game uses after a real ground pound. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Mario stops at each landing, so double, triple and long jumps in a row are not possible.
- Landings from a dive, slide kick, twirl or knockback use other code and don't change.
- When Mario carries something, he lands normally.
- A fall that hurts Mario still does.

## B in the air makes Mario twirl

**Source diff:** `cheats/patches/b-in-the-air-makes-mario-twirl.diff`
**Changes:** built on the Mac with the base cheat (`untagged/b-in-the-air-makes-mario-twirl.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Press B during a jump and Mario spins down slowly, like after a tornado.

**Mechanism:** This is the SM64 version of the SMW cheat "Mario does cape spins without the cape". `check_kick_or_dive_in_air()` (`src/game/mario_actions_airborne.c`) starts a dive or a jump kick. The patch starts `ACT_TWIRLING`.

**Evidence:** `ACT_TWIRLING` is the action used when a Fly Guy or a Spindrift sends Mario spinning. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- It only works in a single or double jump. The triple jump, backflip, side flip, wall kick and fall have their own dive code and still dive.

## Falling off a level brings Mario back to the start

**Source diff:** `cheats/patches/falling-off-a-level-brings-mario-back-to-the-start.diff`
**Changes:** built on the Mac with the base cheat (`untagged/falling-off-a-level-brings-mario-back-to-the-start.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

When Mario falls off a level, he is put back where he came in. He doesn't lose a life.

**Mechanism:** This is the SM64 version of the SMW cheat "Falling into a pit drops Mario back in". `check_death_barrier()` (`src/game/interaction.c`) starts the death warp. The patch moves Mario to `spawnInfo->startPos` with no speed instead.

**Evidence:** `spawnInfo->startPos` is where the game put Mario when he entered the area. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Levels where a fall leads somewhere else (a `WARP_NODE_WARP_FLOOR` node) keep that warp.
- He loses what he was carrying.
- He comes back at the start, not near where he fell.
- Other deaths, such as lava or quicksand, don't change.

## A punch hits every enemy

**Source diff:** `cheats/patches/a-punch-hits-every-enemy.diff`
**Changes:** built on the Mac with the base cheat (`untagged/a-punch-hits-every-enemy.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Each first or second punch hits the enemies in the whole area, wherever they are.

**Mechanism:** This is the SM64 version of the SMW cheat "The cape hits every sprite on the screen". The patch makes `mario_update_punch_sequence()` (`src/game/mario_actions_object.c`) go through two object lists and mark each enemy with `ATTACK_PUNCH`.

**Evidence:** It is the same mark `attack_object()` leaves on an enemy that Mario really hits. Only objects that Mario can jump on, hit from below, or that are Koopas are marked. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Bob-ombs, Bullies, boxes, King Bob-omb and the Whomps are not hit.
- Enemies far away may be frozen by the game, and may react only when Mario comes closer.
- The third hit (the kick) and punches in the air are normal.

## Time slows down while a Bullet Bill flies

**Source diff:** `cheats/patches/time-slows-down-while-a-bullet-bill-flies.diff`
**Changes:** built on the Mac with the base cheat (`untagged/time-slows-down-while-a-bullet-bill-flies.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

From the moment a Bullet Bill is shot until it blows up, the game runs at a third of its speed.

**Mechanism:** This is the SM64 version of the SMW cheat "Bullet Time for Banzai Bill". The patch looks for a `bhvBulletBill` object in its flying state each frame. While there is one, `display_and_vsync()` (`src/game/game_init.c`) waits for 6 screen refreshes per frame instead of 2.

**Evidence:** `bullet_bill_act_2()` starts the flight at timer 50, with the cannon sound. The patch uses the same number. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Bullet Bills are only in Whomp's Fortress.
- Motion is choppy (10 frames a second) in slow motion.
- Pausing while one is flying keeps the pause menu slow too.
- Music plays at normal speed.

## Objects that jump keep rising

**Source diff:** `cheats/patches/objects-that-jump-keep-rising.diff`
**Changes:** built on the Mac with the base cheat (`untagged/objects-that-jump-keep-rising.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Objects that hop or are thrown up never come down. They float up until something else moves them.

**Mechanism:** This is the SM64 version of the SMW cheat "Everything that leaves the ground keeps rising". `cur_obj_move_y_and_get_water_level()` (`src/game/object_helpers.c`) adds gravity each frame. The patch skips it while the object moves up.

**Evidence:** `cur_obj_move_y()` calls this function for both air and water. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Coins from enemies and boxes can fly away.
- Some stars and bosses may not be possible, if what you need floats away.
- Objects with their own movement code don't change. Mario doesn't change.

## Objects move as if they were under water

**Source diff:** `cheats/patches/objects-move-as-if-under-water.diff`
**Changes:** built on the Mac with the base cheat (`untagged/objects-move-as-if-under-water.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Enemies, coins and thrown objects sink slowly or float, as they do in water.

**Mechanism:** This is the SM64 version of the SMW cheat "All sprites use underwater physics". `cur_obj_move_y_and_get_water_level()` (`src/game/object_helpers.c`) looks up the water level for an object. The patch always uses 20000.

**Evidence:** `cur_obj_move_y()` compares the object's height with this number to choose the water code. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Each object has its own buoyancy, so some sink and some rise.
- Enemies that wait to touch the ground may get stuck.
- Spindrifts, the baby penguin and bouncing fireballs skip the water check in the game and don't change.
- Mario doesn't change.

## Objects always think they are on the ground

**Source diff:** `cheats/patches/objects-always-think-they-are-on-the-ground.diff`
**Changes:** built on the Mac with the base cheat (`untagged/objects-always-think-they-are-on-the-ground.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Enemies act as if they were standing on the ground, even in the air.

**Mechanism:** This is the SM64 version of the SMW cheat "Every enemy always thinks it is standing on solid ground". The patch sets `OBJ_MOVE_ON_GROUND` at the end of `cur_obj_move_y()` (`src/game/object_helpers.c`), and clears `OBJ_MOVE_IN_AIR`.

**Evidence:** Behaviors read these two bits in `oMoveFlags` after the move. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Gravity still works, so objects still fall.
- Enemies that do something when they land may do it at once.
- Objects with their own movement code don't change.

## Objects never think they are on the ground

**Source diff:** `cheats/patches/objects-never-think-they-are-on-the-ground.diff`
**Changes:** built on the Mac with the base cheat (`untagged/objects-never-think-they-are-on-the-ground.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Enemies act as if they were always in the air, even when they stand on the floor.

**Mechanism:** This is the SM64 version of the SMW cheat "No enemy ever thinks it is standing on solid ground". The patch clears `OBJ_MOVE_LANDED` and `OBJ_MOVE_ON_GROUND` at the end of `cur_obj_move_y()` (`src/game/object_helpers.c`), and sets `OBJ_MOVE_IN_AIR`.

**Evidence:** Behaviors read these bits in `oMoveFlags` after the move. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Objects still stop at the floor. Only their flags change.
- An enemy or boss that waits to land can wait forever, so some stars may not be possible.

## Levels have no coins, boxes or small enemies

**Source diff:** `cheats/patches/levels-have-no-coins-boxes-or-small-enemies.diff`
**Changes:** built on the Mac with the base cheat (`untagged/levels-have-no-coins-boxes-or-small-enemies.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Everything on a level's macro object list is gone: most coins, boxes, signs and small enemies.

**Mechanism:** This is the SM64 version of the SMW cheat "Levels run with no enemies, items or Yoshi at all". `spawn_macro_objects()` (`src/game/macro_special_objects.c`) places everything on the list. The patch makes it return at once.

**Evidence:** Objects placed by the level script, such as warps, doors, most stars and bosses, use `spawn_objects_from_info()` and stay. Without the warp objects the game would crash, so the patch doesn't touch them. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- ! boxes, cannons and other things on the list are missing too, so some stars can't be reached.

## Goombas, Koopas and Lakitus come in threes

**Source diff:** `cheats/patches/each-small-enemy-spawns-three-copies.diff`
**Changes:** built on the Mac with the base cheat (`untagged/each-small-enemy-spawns-three-copies.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Each Goomba, Goomba group, Koopa and Lakitu on a level's macro object list gets two more copies, 200 units to each side.

**Mechanism:** This is the SM64 version of the SMW cheat "Each enemy spawns several copies". The patch adds a loop to `spawn_macro_objects()` (`src/game/macro_special_objects.c`) that spawns two more of each object in the `OBJ_LIST_PUSHABLE` list.

**Evidence:** Those four are the only macro objects in that list. The game stops for good when all 240 object slots are in use, so the patch adds at most 40 copies per area and doesn't copy coins or boxes. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- A copy can start inside a wall or over an edge.
- The three share one "already killed" mark, so killing one keeps all three away when you come back to the area.
- Each copied Goomba group makes three more Goombas, so a very full level could still run out of slots and freeze.

## Coins and enemies come back when you change areas

**Source diff:** `cheats/patches/coins-and-enemies-come-back-when-you-change-areas.diff`
**Changes:** built on the Mac with the base cheat (`untagged/coins-and-enemies-come-back-when-you-change-areas.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Go to another area of a course and back, and the coins you took and the enemies you killed are there again.

**Mechanism:** This is the SM64 version of the SMW cheat "Killing an enemy no longer keeps it away". The game marks a used macro object with `RESPAWN_INFO_DONT_RESPAWN`. The patch makes `spawn_macro_objects()` (`src/game/macro_special_objects.c`) clear the mark and spawn the object anyway.

**Evidence:** `respawnInfo` points at the number the patch clears, so an object can be marked and cleared again and again. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- It only shows in courses with more than one area, such as the volcano in Lethal Lava Land. Leaving a course resets the marks in the normal game too.
- You can collect the same coins again, so 100 coins get easier.
- Objects placed by the level script keep their marks.

## 5 of the 12 notes are out of place

**Source diff:** `cheats/patches/5-of-the-12-notes-are-out-of-place.diff`
**Changes:** 52 words of data in the ROM. Built on the Mac with the
base cheat (`untagged/5-of-the-12-notes-are-out-of-place.z64`). No single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Music and sound effects sound wrong: 5 of the 12 notes in each octave play a different note.

**Mechanism:** This is the SM64 version of the SMW cheat with the same idea. `gNoteFrequencies` (`src/audio/data.c`) holds the pitch of each note. The patch gives C#, E, F#, G# and B the pitch of another note, 3 to 6 half steps away.

**Evidence:** The other 7 notes keep their values. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Which notes move, and how far, is chosen for this patch. It is not the same as in SMW.
- Drums have their own pitch and don't change.

## Music and sounds play 2 whole tones higher

**Source diff:** `cheats/patches/music-and-sounds-play-2-whole-tones-higher.diff`
**Changes:** 127 words of data in the ROM. Built on the Mac with the
base cheat (`untagged/music-and-sounds-play-2-whole-tones-higher.z64`). No single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

All songs and most sound effects play 4 half steps higher, at the normal speed.

**Mechanism:** This is the SM64 version of the SMW cheat with the same name. `gNoteFrequencies` (`src/audio/data.c`) holds the pitch of each note. The patch moves the whole table by 4 notes.

**Evidence:** Each step in the table is one half step. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Drums have their own pitch and don't change.
- The last 4 notes in the table all get the same pitch.

## Your coin count picks where paintings lead

**Source diff:** `cheats/patches/paintings-lead-to-the-course-of-your-coin-count.diff`
**Changes:** built on the Mac with the base cheat (`untagged/paintings-lead-to-the-course-of-your-coin-count.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

A painting takes you to the course that matches the number of coins from your last course: 0 is course 1, 1 is course 2, up to 14 for course 15. Then it starts over (15 is course 1).

**Mechanism:** This is the SM64 version of a SMW cheat that reads RAM. `initiate_painting_warp()` (`src/game/level_update.c`) uses the painting's own level. The patch uses a table of the 15 courses and `numCoins`.

**Evidence:** It works like "Painting warps go to the course of your lives" and uses the same table. The game keeps `numCoins` in the castle, and sets it to 0 only when a course starts. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The coin count isn't shown in the castle.
- All paintings lead to the same course until the coin count changes.
- Holes and other warps that use painting nodes change too.

## Mario's speed is added to the speed of objects

**Source diff:** `cheats/patches/objects-move-at-marios-speed-on-top-of-their-own.diff`
**Changes:** built on the Mac with the base cheat (`untagged/objects-move-at-marios-speed-on-top-of-their-own.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

When Mario runs, enemies and other objects speed up by the same amount.

**Mechanism:** This is the SM64 version of the SMB1 cheat "Mario's speed pushes the enemies". `cur_obj_compute_vel_xz()` (`src/game/object_helpers.c`) turns an object's speed into movement. The patch adds Mario's forward speed.

**Evidence:** `cur_obj_move_standard()` works out the object's speed again after each move, so the patch takes Mario's speed out there. If not, the speed would grow every frame. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Objects move the way they face, not the way Mario runs.
- Objects that normally stand still can slide while Mario runs.
- Fast objects can go through walls or fall off the level, so some stars may be hard to get.
- Objects with their own movement code don't change.

## The way Mario faces sets the music speed

**Source diff:** `cheats/patches/the-way-mario-faces-sets-the-music-speed.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-way-mario-faces-sets-the-music-speed.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Turn Mario and the level music speeds up or slows down. It is between half and normal speed.

**Mechanism:** This is the SM64 version of a SMW cheat that reads RAM. `sequence_player_process_sequence()` (`src/audio/seqplayer.c`) adds the tempo to a counter. For the level music player, the patch adds 50% to 100% of it, from `faceAngle[1]`.

**Evidence:** Angle 0 gives half speed, and the opposite way (`0x8000`) gives full speed. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The pitch doesn't change.
- Jingles and sound effects play at normal speed.

## Mario's height sets the pitch

**Source diff:** `cheats/patches/marios-height-sets-the-pitch.diff`
**Changes:** built on the Mac with the base cheat (`untagged/marios-height-sets-the-pitch.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

The higher Mario is, the higher all music and sounds play.

**Mechanism:** This is the SM64 version of a SMW cheat that reads RAM. `process_notes()` (`src/audio/playback.c`) works out the pitch of each note. The patch multiplies it by `1 + height / 4096`.

**Evidence:** At height 0 the pitch is normal, and at 4096 it is one octave higher. The patch keeps the result between an octave lower and an octave higher. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Below height 0 the pitch is lower than normal.
- Drums and voices change too.
- Very high notes stop at the limit the game already has.

## Your lives pick what comes out of ! blocks

**Source diff:** `cheats/patches/your-lives-pick-what-comes-out-of-exclamation-blocks.diff`
**Changes:** built on the Mac with the base cheat (`untagged/your-lives-pick-what-comes-out-of-exclamation-blocks.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

The last 3 bits of the number of lives choose what a ! block holds, so a new life changes it.

**Mechanism:** This is the SM64 version of the SMW cheat "Your coin count picks what comes out of ! blocks". `exclamation_box_act_4()` (`src/game/behaviors/exclamation_box.inc.c`) uses the block's own number. The patch uses `numLives & 7`.

**Evidence:** The 8 results are: 0 Wing Cap, 1 Metal Cap, 2 Vanish Cap, 3 Koopa Shell, 4 one coin, 5 three coins, 6 ten coins, 7 a 1-Up. With the 4 lives of a new game it is one coin. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Blocks that hold a star don't give it, so those stars can't be reached.
- The game still decides by the block's own number if it comes back, so only cap blocks return.

## A hurt Mario jumps lower

**Source diff:** `cheats/patches/a-hurt-mario-jumps-lower.diff`
**Changes:** built on the Mac with the base cheat (`untagged/a-hurt-mario-jumps-lower.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

The less health Mario has, the lower he jumps.

**Mechanism:** This is the SM64 version of the SMW cheat "The more coins you have, the higher Mario jumps", with health. The patch changes the end of `set_mario_y_vel_based_on_fspeed()` (`src/game/mario.c`). It multiplies the jump speed by `0.5 + pieces / 16`.

**Evidence:** With all 8 pieces of the power meter it is 1, the normal speed. With 1 piece it is 0.56, which is about a third of the height. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Wall kicks, steep jumps and most other jumps that use this function change too.
- Bounces off enemies don't change.

## The hidden debug key codes work

**Source diff:** `cheats/patches/the-hidden-debug-key-codes-work.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-hidden-debug-key-codes-work.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

On the D-pad, press up, up, down, down, left, right, left, right to show or hide the speed bars. Press down, down, up, up, left, right, left, right to show or hide the debug text.

**Mechanism:** `handle_debug_key_sequences()` (`src/game/main.c`) is complete, but nothing calls it. The patch calls it once per frame from the main loop (`src/game/game_init.c`).

**Evidence:** The function reads `gPlayer3Controller`. `read_controller_inputs()` fills that with a copy of controller 1, so the codes work on controller 1 with no other change. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Any other button between two steps starts the code over.
- Some letters of the debug text may be missing, because the game's font doesn't have all of them.

## The developers' debug pages are on

**Source diff:** `cheats/patches/the-developers-debug-pages-are-on.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-developers-debug-pages-are-on.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Numbers about objects, the ground, the map and the stage are on the screen. Hold L or R and press D-pad left or right to change the page.

**Mechanism:** The pages are in `src/game/debug.c`, but `gDebugInfoFlags` is never set to show them, and three of the functions are never called. The patch sets the flags and calls all three, plus the object spawner.

**Evidence:** `reset_debug_objectinfo()` and `try_print_debug_mario_object_info()` already run every frame in the shipped game. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- On pages with a list, D-pad up and down choose a line, and left and right change the number (hold B for steps of 100). Z turns this on or off.
- The enemy and effect pages hold numbers that the developers used to adjust objects.
- The spawner in "D-pad spawns a Koopa Shell or a box" works here only on the stage page, after number 7 (counted from 0) on the enemy page is set to 1.
- The text covers part of the screen, and some letters may be missing.

## D-pad spawns a Koopa Shell or a box

**Source diff:** `cheats/patches/the-d-pad-spawns-a-koopa-shell-or-a-box.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-d-pad-spawns-a-koopa-shell-or-a-box.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-18 18:23:48

Press D-pad right for a Koopa Shell, left for a small jumping box, or down for an underwater Koopa Shell. It appears in front of Mario.

**Mechanism:** `try_do_mario_debug_object_spawn()` (`src/game/debug.c`) is a developers' function that nothing calls. The patch calls it every frame for Mario's object, and removes its check for a debug page.

**Evidence:** The three objects, the buttons and the distance (100 up and 200 in front) are the original ones. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Too many objects can fill all 240 slots and freeze the game.
- In a level that hasn't loaded the model, the object can be invisible.

## Water currents pull Mario the other way

**Source diff:** `cheats/patches/water-currents-pull-mario-the-other-way.diff`
**Changes:** built on the Mac with the base cheat (`untagged/water-currents-pull-mario-the-other-way.z64`).
ROM `0x0002B5A4: 46122180 → 46122181`.
ROM `0x0002B5D4: 46102480 → 46102481`.
No single-cheat BPS was made.
**Recorded:** 2026-12-19 05:58:02

Moving water pushes Mario against its flow, so streams carry him back to where they come from.

**Mechanism:** `apply_water_current()` (`src/game/mario_actions_submerged.c`) adds the current's speed (28, 12, 8 or 4, from `sWaterCurrentSpeeds`) to Mario's step, in the direction stored in the floor. The patch subtracts it: two `add.s` become `sub.s`.

**Evidence:** The table is read only here, and only over a floor of type `SURFACE_FLOWING_WATER`. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Whirlpools don't change. They use other code in the same function.
- The water still looks like it flows the normal way.
- It works together with "Water currents push as hard as your coin count", which changes another line.

## Moving sand pushes Mario the other way

**Source diff:** `cheats/patches/moving-sand-pushes-mario-the-other-way.diff`
**Changes:** built on the Mac with the base cheat (`untagged/moving-sand-pushes-mario-the-other-way.z64`).
ROM `0x000107B8: 46109100 → 46109101`.
ROM `0x000107E4: 460a9400 → 460a9401`.
No single-cheat BPS was made.
**Recorded:** 2026-12-19 05:58:03

Flowing quicksand pushes Mario against its flow.

**Mechanism:** `mario_update_moving_sand()` (`src/game/mario_step.c`) adds the sand's speed (12, 8, 4 or 0, from `sMovingSandSpeeds`) to Mario's speed, in the direction stored in the floor. The patch subtracts it: two `add.s` become `sub.s`.

**Evidence:** The table is read only here. The function checks for the four moving quicksand floor types. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Sand that kills at once still kills.
- The sand still looks like it flows the normal way.
- It works together with "Quicksand pushes as hard as your coin count", which changes another line.

## Tick Tock Clock belts run backwards and fast

**Source diff:** `cheats/patches/tick-tock-clock-belts-run-backwards-and-fast.diff`
**Changes:** built on the Mac with the base cheat (`untagged/tick-tock-clock-belts-run-backwards-and-fast.z64`).
ROM `0x000EDA94: 00320064 → ff6afed4`.
ROM `0x000EDA98: 00000000 → 0000ff6a`.
No single-cheat BPS was made.
**Recorded:** 2026-12-19 05:58:04

The moving belts in Tick Tock Clock run the other way, three times as fast. They also run when the clock is stopped.

**Mechanism:** `sTTCTreadmillSpeeds` (`src/game/behaviors/ttc_treadmill.inc.c`) holds one speed for each clock setting. The patch changes slow from 50 to -150, fast from 100 to -300, and stopped from 0 to -150.

**Evidence:** The number is also the scrolling speed of the belt's picture, so the picture matches. The random setting already uses negative speeds (-50), so running backwards is something the game allows. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- With the random setting (enter the clock when the long hand is at 6) the belts don't change.
- At the fast setting a belt moves about 25 units a frame, so Mario can be thrown off.

## The Tick Tock Clock hand sweeps backwards

**Source diff:** `cheats/patches/the-tick-tock-clock-hand-sweeps-backwards.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-tick-tock-clock-hand-sweeps-backwards.z64`).
ROM `0x000EDAE4: fbbcf334 → 4000f334`.
No single-cheat BPS was made.
**Recorded:** 2026-12-19 05:58:05

The big clock hand inside Tick Tock Clock turns the other way, a quarter of a circle at a time, instead of in small ticks.

**Mechanism:** `sTTC2DRotatorSpeeds[0]` (`src/game/behaviors/ttc_2d_rotator.inc.c`) is how far the hand turns each time: `-0x444` (6 degrees). The patch makes it `0x4000` (90 degrees, the other way). The hand moves `0xC8` a frame, so each quarter takes about 82 frames.

**Evidence:** The second value is for the flat cogs, which are only for looks. It doesn't change. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The wait between turns is shorter than a quarter turn, so on the slow and fast settings the hand almost never stops.
- With the clock stopped, the hand still doesn't move.
- On the random setting the hand still changes direction at random, but its usual direction is the new one.

## Tick Tock Clock spinners turn much faster

**Source diff:** `cheats/patches/tick-tock-clock-spinners-turn-much-faster.diff`
**Changes:** built on the Mac with the base cheat (`untagged/tick-tock-clock-spinners-turn-much-faster.z64`).
ROM `0x000EDAF8: 00c80258 → 03e80708`.
ROM `0x000EDAFC: 00c80000 → 03e803e8`.
No single-cheat BPS was made.
**Recorded:** 2026-12-19 05:58:06

The long turning platforms in Tick Tock Clock turn five times as fast on the slow setting and three times as fast on the fast one. They also turn when the clock is stopped.

**Mechanism:** `sTTCSpinnerSpeeds` (`src/game/behaviors/ttc_spinner.inc.c`) holds one speed for each clock setting: 200, 600, 200 and 0. The patch makes them 1000, 1800, 1000 and 1000.

**Evidence:** `bhv_ttc_spinner_update()` reads the table every frame and adds the speed to the platform's angle. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Mario may not stay on a platform that turns this fast, so parts of the level can be much harder.
- On the random setting the platforms still stop for a moment and change direction.

## Every Goomba is a random size

**Source diff:** `cheats/patches/every-goomba-is-a-random-size.diff`
**Changes:** built on the Mac with the base cheat (`untagged/every-goomba-is-a-random-size.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-19 05:58:07

Each Goomba gets its own size when it appears, from very small (0.4) to bigger than a huge Goomba (4.0). A normal one is 1.5 and a huge one is 3.5.

**Mechanism:** `bhv_goomba_init()` (`src/game/behaviors/goomba.inc.c`) takes the size from `sGoombaProperties`. The patch uses `0.4f + 3.6f * random_float()` instead.

**Evidence:** The game uses the same number for the Goomba's walking speed, jump height and gravity, so big ones also run faster and jump higher. `random_float()` gives 0 to 1. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- A Goomba gets a new size each time it loads again.
- Damage, sound and how it dies still come from its real kind. A big one that was a normal Goomba dies from one punch.
- The touch area grows or shrinks with the Goomba.

## Tiny and huge Goombas swap places

**Source diff:** `cheats/patches/tiny-and-huge-goombas-swap-places.diff`
**Changes:** built on the Mac with the base cheat (`untagged/tiny-and-huge-goombas-swap-places.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-19 05:58:08

Where the game has a tiny Goomba there is a huge one, and where it has a huge Goomba there is a tiny one. Most of them are on Tiny-Huge Island.

**Mechanism:** `bhv_goomba_init()` (`src/game/behaviors/goomba.inc.c`) reads the kind from the object's settings: 0 normal, 1 huge, 2 tiny. The patch turns 1 into 2 and 2 into 1.

**Evidence:** The size, sound, damage and the way it dies all come from this one number, so each Goomba is a full huge or tiny one. The bits that remember which Goombas of a group are dead are stored somewhere else and don't change. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Normal Goombas don't change.
- Ground-pound a huge one for a blue coin, as usual.
- A huge Goomba in a narrow place may get stuck or fall off.
- It can't be used with "Every Goomba is a random size"'s diff without merging them by hand, since the two change lines next to each other.

## The manta ray follows Mario

**Source diff:** `cheats/patches/the-manta-ray-follows-mario.diff`
**Changes:** built on the Mac with the base cheat (`untagged/the-manta-ray-follows-mario.z64`).
The patch changes the code size, so the functions after it move. No
single-cheat BPS was made.
**Recorded:** 2026-12-19 05:58:09

The manta ray in Dire, Dire Docks leaves its path and swims after Mario, up and down too. It still leaves its water rings behind.

**Mechanism:** `manta_ray_move()` (`src/game/behaviors/manta_ray.inc.c`) turns the ray toward the next point of `sMantaRayTraj`. The patch turns it toward Mario instead, with the same turning speed and swimming speed.

**Evidence:** The up and down angle uses the same formula as `cur_obj_follow_path()` (`src/game/object_helpers.c`), with Mario's position in place of the path's point. `git apply --check` passes against `master`, and it builds with
the base cheat.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The ray goes through walls and the ground, as it has no collision. It can also leave the water if Mario does.
- It turns slowly, so it often swims in circles around Mario.
- The star for 5 rings still appears at its normal place. The rings may be easier or harder to get.
