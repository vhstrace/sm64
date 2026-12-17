# Super Mario 64 (US) GameShark codes

GameShark codes only. Patches (BPS, from C source diffs) are in
`sm64_hacks.md`. Codes are for the US ROM (rev 0). Addresses come from the
matching build's map (`sm64.us.map`) and ELF. The main copy is the gist; a
copy is in `cheats/sm64_gameshark.md` on the `cheat-hunt` branch of
`vhstrace/sm64`. Newest entry last.

None of the codes that change instructions need `D1` check lines. They
only touch the `main` segment, which is loaded at power on and stays at
the same address.

## Start a new game with 99 lives

**Codes:** `8125501A 0063`
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:19

**Mechanism:** `init_mario_from_save_file()` (`src/game/mario.c`) does
`gMarioState->numLives = 4;`. The code changes the 4 in the instruction to
99 (0x63).

**Evidence:** `numLives` is stored by the `sb t2,173(t3)` right after it. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x80255018: 240a0004 li t2,4 => 240a0063 li t2,99
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- It runs on every file load, so every time you pick a file you start
  with 99 lives. Turn the code on before you pick the file.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Mario never loses a life

**Codes:** `81259CA6 0000` + `81259D36 0000` + `81259DC2 0000` + `81259F7A 0000` (use all 4)
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:20

**Mechanism:** The four death-exit actions in `src/game/mario_actions_cutscene.c` do
`m->numLives--;`. The code changes each `-1` to `0`, so the same life count
is stored back.

**Evidence:** One line each for `act_death_exit`, `act_unused_death_exit`,
`act_falling_death_exit` and `act_special_death_exit`. Those are the only
`numLives--` lines in `src/`. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x80259ca4: 254bffff addiu t3,t2,-1 => 254b0000 addiu t3,t2,0
0x80259d34: 2719ffff addiu t9,t8,-1 => 27190000 addiu t9,t8,0
0x80259dc0: 2719ffff addiu t9,t8,-1 => 27190000 addiu t9,t8,0
0x80259f78: 25cfffff addiu t7,t6,-1 => 25cf0000 addiu t7,t6,0
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Mario still dies and is thrown out of the course. Only the life count
  is kept, so game over can no longer happen.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Enemies do no damage

**Codes:** `8124D964 0000`
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:21

**Mechanism:** `take_damage_from_interact_object()` (`src/game/interaction.c`) does
`m->hurtCounter += 4 * damage;`. The `4 *` is a shift of the damage register.
The code makes it shift the zero register instead, so it adds 0.

**Evidence:** The next instructions add `t8` to `hurtCounter` (offset 0xB2) and
store it. The function still returns the real damage, so knockback is as
before. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x8024d964: 000ec080 sll t8,t6,0x2 => 0000c080 sll t8,zero,0x2
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Fall damage, lava, flames, drowning and falling out of the level still
  hurt or kill Mario.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## The Wing Cap lasts four times as long

**Codes:** `8124FC22 1C20`
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:22

**Mechanism:** `interact_cap()` (`src/game/interaction.c`) does `capTime = 1800;` for the
Wing Cap. The code makes it 7200 (0x1C20), which is 4 minutes.

**Evidence:** The `li t5,1800` is in the branch taken for cap flag 8
(`MARIO_WING_CAP`). Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x8024fc20: 240d0708 li t5,1800 => 240d1c20 li t5,7200
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Only caps taken from a block. The Wing Cap that Mario starts with in
  Tower of the Wing Cap is not changed.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## The Metal and Vanish Caps last four times as long

**Codes:** `8124FBF2 0960` + `8124FC0A 0960` (use both)
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:23

**Mechanism:** `interact_cap()` (`src/game/interaction.c`) does `capTime = 600;` for each of
these caps. The code makes both 2400 (0x960), which is 80 seconds.

**Evidence:** The first line is the branch for cap flag 2 (`MARIO_VANISH_CAP`), the
second for flag 4 (`MARIO_METAL_CAP`). Each line also works by itself, for
only that cap. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x8024fbf0: 24080258 li t0,600 => 24080960 li t0,2400
0x8024fc08: 240a0258 li t2,600 => 240a0960 li t2,2400
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Only caps taken from a block. Caps that Mario starts a level with are
  not changed.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Caps never run out

**Codes:** `8125443C 1000`
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:24

**Mechanism:** `update_and_return_cap_flags()` (`src/game/mario.c`) counts the cap timer down
when it is 60 or less, or when Mario is not reading or in a cannon. The
machine code tests `capTimer <= 60` first and jumps to the countdown. If
that is false, it compares the action with four values. The code makes the
first of those compares always skip the countdown. So the timer never
counts down while it is above 60.

**Evidence:** The `beq` becomes `b` to the same place, just past
`m->capTimer -= 1;`. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x8025443c: 1181000f beq t4,at,0x8025447c => 1000000f b 0x8025447c
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The cap lasts until you collect a star that exits the course, die or
  leave the level. The cap music keeps playing.
- Small difference from the patch: once the timer is at 60 or less, it
  counts down even while Mario is reading, as in the normal game. The
  patch stops it there.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## The 100-coin star appears at 50 coins

**Codes:** `8124DBB2 0032` + `8124DBBE 0032` (use both)
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:25

**Mechanism:** `interact_coin()` (`src/game/interaction.c`) spawns the star when a coin takes
the count from below 100 to 100 or more. The code changes both 100s to 50
(0x32).

**Evidence:** Both `slti` instructions are the two halves of that test. Use both
lines. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x8024dbb0: 29a10064 slti at,t5,100 => 29a10032 slti at,t5,50
0x8024dbbc: 29610064 slti at,t3,100 => 29610032 slti at,t3,50
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Reaching 100 coins no longer spawns a star.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Mario runs twice as fast

**Codes:** `812652A0 4608` + `812652A2 4200` + `812652B4 460A` + `812652B6 5400` + `81265366 42AC` + `812653CE 4280` + `812653EA 4280` (use all 7)
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:26

**Mechanism:** `update_walking_speed()` (`src/game/mario_actions_moving.c`) sets
`targetSpeed` to `intendedMag` or `maxTargetSpeed`, whichever is smaller. The
patch doubles it, changes `43.0f` to `86.0f`, and raises the 48 cap to 64.
The code does the same three things:

- An empty slot after the compare now doubles `$f8` (`intendedMag`), which
  the next branch stores.
- In the other branch, the reload of `maxTargetSpeed` becomes
  `$f16 = $f10 + $f10`, since `$f10` already holds it.
- The constants change: 43.0 to 86.0, and 48.0 to 64.0 in two places (the
  test and the store).

**Evidence:** The compare (`c.lt.s $f8,$f10` at 0x8026529C) runs before the doubling, so
it still compares the normal values. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x802652a0: 00000000 nop => 46084200 add.s $f8,$f8,$f8
0x802652b4: c7b0001c lwc1 $f16,28(sp) => 460a5400 add.s $f16,$f10,$f10
0x80265364: 3c01422c lui at,0x422c => 3c0142ac lui at,0x42ac
0x802653cc: 3c014240 lui at,0x4240 => 3c014280 lui at,0x4280
0x802653e8: 3c014240 lui at,0x4240 => 3c014280 lui at,0x4280
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Tested by the user on real GameShark hardware, 2026-12-16. It works.
- Long jumps still cap at 48, so a long jump from a full run is slower
  than the run.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Star doors and the endless stairs need no stars

**Codes:** `8124E498 1400` + `8124A3AC 1400` + `812490B4 1000` (use all 3)
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:27

**Mechanism:** Three star tests always pass:

- `play_infinite_stairs_music()` (`src/game/sound_init.c`): the stairs music
  test (`numStars < 70`) always skips the music.
- `check_instant_warp()` (`src/game/level_update.c`): the stairs' warp-back
  test (`>= 70`) always returns, so the stairs end.
- `interact_door()` (`src/game/interaction.c`): the branch to the "you need
  more stars" part is never taken.

**Evidence:** `bnez at` becomes `bne zero,zero`, which is never true, and `beqz at`
becomes a plain branch. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x802490b4: 10200015 beqz at,0x8024910c => 10000015 b 0x8024910c
0x8024a3ac: 14200003 bnez at,0x8024a3bc => 14000003 bnez zero,0x8024a3bc
0x8024e498: 14200031 bnez at,0x8024e560 => 14000031 bnez zero,0x8024e560
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The key doors still need the Bowser keys.
- For only the star doors, use just `8124E498 1400`.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Yoshi is on the castle roof without 120 stars

**Codes:** `812F8EC8 1400`
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:28

**Mechanism:** `bhv_yoshi_init()` (`src/game/behaviors/yoshi.inc.c`) removes Yoshi when the
file has less than 120 stars. The code makes that branch never taken.

**Evidence:** The `sYoshiDead` test after it is unchanged, so Yoshi still leaves after
you talk to him once, until you pick a file again. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x802f8ec8: 14200006 bnez at,0x802f8ee4 => 14000006 bnez zero,0x802f8ee4
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Turn the code on before you enter the castle grounds.
- The cannon to the roof also needs 120 stars. Use "The castle grounds
  cannon grate is always open" too, or fly up with the Wing Cap.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## The castle grounds cannon grate is always open

**Codes:** `812F0A14 1400`
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:29

**Mechanism:** `bhv_castle_cannon_grate_init()`
(`src/game/behaviors/castle_cannon_grate.inc.c`) removes the grate when the
file has 120 stars. The code makes the branch that skips this never
taken.

**Evidence:** This is the only test in the function. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x802f0a14: 14200004 bnez at,0x802f0a28 => 14000004 bnez zero,0x802f0a28
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- Turn the code on before you enter the castle grounds.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## MIPS appears with no stars

**Codes:** `812F84CC 1400` + `812F8524 1400` (use both)
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:30

**Mechanism:** `bhv_mips_init()` (`src/game/behaviors/mips.inc.c`) needs 15 stars for MIPS's
first star and 50 for his second. The code makes both "not enough stars"
branches never taken.

**Evidence:** The tests for stars already collected from MIPS are unchanged, so he
gives the first star, then the second, then stays away. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x802f84cc: 1420000e bnez at,0x802f8508 => 1400000e bnez zero,0x802f8508
0x802f8524: 1420000f bnez at,0x802f8564 => 1400000f bnez zero,0x802f8564
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- MIPS is in the castle basement, so you still need the first Bowser
  key to reach him.
- Turn the code on before you enter the basement.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Dialog pages turn instantly

**Codes:** `812DA432 C100`
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:31

**Mechanism:** `render_dialog_entries()` (`src/game/ingame_menu.c`) scrolls the text by
`linesPerBox * 2` each frame until it reaches `linesPerBox * 16`. The `* 2` is
a shift by 1. The code makes it a shift by 4 (`* 16`), so the scroll is
done in one frame.

**Evidence:** The test after it uses `sll t2,t1,0x4` on the same value, so it is
met right away. Original and new instructions (read from the
ROM, RAM = ROM + 0x80245000):

```
0x802da430: 000fc040 sll t8,t7,0x1 => 000fc100 sll t8,t7,0x4
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Not tested.
- The box still opens and closes at the normal speed, and you still
  press A or B for each page.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Superhot mode: time moves only while the controller is active

**Codes:** `8124B4B4 8DCF` + `8124B4B6 AF9C` + `8124B4B8 95C1` + `8124B4BA AFA0` + `8124B4BC 11E1` + `8124B4BE 000C` + `8124B4C8 81C1` + `8124B4CA B25E` (use all 8)
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:32

**Mechanism:** `play_mode_normal()` (`src/game/level_update.c`) counts the course timer and
then calls `area_update_objects()`. The code skips both when controller 1
has no button held and the stick is centered:

- The old `sTimerRunning` test (3 instructions) becomes: load `stickMag`,
  load `buttonDown`, and jump past `area_update_objects()` if they are equal.
  They can only be equal when both are 0.
- The old test for the timer's limit (17999) becomes the `sTimerRunning`
  test, so the timer still runs only when it should.

**Evidence:** `gControllers[0]` is at 0x8033AF90 (map), and `gPlayer1Controller` always
points to it (`game_init.c`). `stickMag` (`f32`) is at offset 0xC and
`buttonDown` (`u16`) at 0x10 (`struct Controller`). `adjust_analog_stick()` makes
`stickMag` exactly 0.0 (all bits 0) inside the dead zone, and 2.0 or more
outside it. Those bits are 0x40000000 or more, and `buttonDown` is never
above 0xFFFF. The old and new instructions were compared in a small
simulation of this block (108 input cases below the timer limit): same
results, apart from the skip. Original and new instructions (read from
the ROM, RAM = ROM + 0x80245000):

```
0x8024b4b4: 81ceb25e lb t6,-19874(t6) => 8dcfaf9c lw t7,-20580(t6)
0x8024b4b8: 11c0000b beqz t6,0x8024b4e8 => 95c1afa0 lhu at,-20576(t6)
0x8024b4bc: 00000000 nop => 11e1000c beq t7,at,0x8024b4f0
0x8024b4c8: 29e1464f slti at,t7,17999 => 81c1b25e lb at,-19874(t6)
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Tested by the user on real GameShark hardware, 2026-12-16. It works.
- All 8 lines are needed. With only some of them on, the game will
  probably crash.
- The camera, the HUD, warps and fades already started, the pause check,
  music and sound still run with no input.
- The course timer no longer stops at its limit (about 10 minutes). It
  keeps counting, and goes back to 0 after about 36 minutes.
- Only controller 1 counts. A stick that drifts past the dead zone keeps
  time running.
- Changes instructions in `main`. The N64's instruction cache can keep
  running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Level songs play on the wrong instruments

**Codes:** `8131917A 0001`
**Optional instead, only the level songs, sound effects stay normal (7 lines):** `811D0376 0062` + `811D037A 0056` + `811D037C 0069` + `811D0380 005A` + `811D0382 005C` + `811D0384 0060` + `811D0388 0064`
**Optional instead, mostly sound-effect instruments:** `81319150 25D0` + `81319152 0047`
**Optional instead, all songs on sound-effect instruments:** `81319108 0000`
**Optional instead, each song gets the instruments of the track with twice its number, sound effects stay normal (tested):** `8131910A 7080`
**Patch version:** see the entry with the same title in `sm64_hacks.md`
**Recorded:** 2026-12-16 15:59:33

Use only one version at a time.

**Mechanism:** `load_banks_immediate()` (`src/audio/load.c`) reads a song's list of
instrument banks from `gAlBankSets` and loads each one. The main code makes
it read 2 bytes further on. Most songs have a list of 2 bytes (a count and
one bank), so each song gets the next track's bank:

| Track number and song | Normal bank | New bank |
|---|---|---|
| 03 grass | 22 | 0E (castle's) |
| 05 water | 13 | 0F (hot's) |
| 06 hot | 0F | 12 |
| 08 snow | 0B | 0D (slide's) |
| 09 slide | 0D | 21 (spooky's) |
| 0A spooky | 21, 10 | 01, 14 |
| 0C underground | 15 | 16 |

The castle, title, menus, Bowser and jingles change the same way. The
Lakitu cutscene song gets sound-effect bank 00.

The sound effects (track 0) normally load banks 00 to 0A. Now they load 00
to 08, 01 again, and 22. Effects that ask for bank 09 or 0A don't find it
and keep the bank of the last effect on that channel, so they play a wrong
sample. That is about 80 of the 414 named effects in `include/sounds.h`:
coins, 1-ups, the pause and menu sounds, sign and message sounds, Goomba
alerts, and some of Mario's shouts ("yah/wah/hoo", "hoohoo", "Mama mia").

The 7-line version swaps entries in the `gAlBankSets` table in RAM. The
patch moves the songs and leaves this table alone; this does it the other
way around, so each level keeps its own song. Each song gets the same wrong
instruments as in the patch:

| Track number and song | Now uses the instruments of |
|---|---|
| 03 grass | 09 slide |
| 05 water | 03 grass |
| 06 hot | 0C underground |
| 08 snow | 05 water |
| 09 slide | 06 hot |
| 0A spooky | 08 snow |
| 0C underground | 0A spooky |

The last three versions also change `load_banks_immediate()`, and every song.
Sound effects stay normal in all of them.

- Mostly sound-effect instruments: the lookup starts at the wrong place in
  the bank list. Grass, water and spooky get sound-effect banks (04, 00, 01).
  Hot and snow get grass's bank, slide gets the castle's and underground
  gets the bank of track 07 (Bowser). Most jingles get sound-effect bank 01.
- All songs on sound-effect instruments: the lookup always uses track 0, so
  every song plays with sound-effect bank 00.
- Twice the track number: the lookup uses track 2 * N. Grass gets hot's bank
  (0F), the castle gets snow's (0B), water gets spooky's (21, 10), hot gets
  underground's (15), snow gets 12, slide gets 1F, spooky gets 1A and
  underground gets 1C. Tracks 12 and up read past the end of the table and
  get a junk bank. In a check in an emulator, the music had stopped for the
  file select song and for tracks 12 to 19, but the game kept running.

**Evidence:** original and new instructions (read from the ROM, RAM = ROM +
0x80245000):

```
0x80319178: 9142ffff lbu v0,-1(t2) => 91420001 lbu v0,1(t2)
0x80319150: 03008025 move s0,t8 => 25d00047 addiu s0,t6,71
0x80319108: 00047040 sll t6,a0,0x1 => 00007040 sll t6,zero,0x1
0x80319108: 00047040 sll t6,a0,0x1 => 00047080 sll t6,a0,0x2
```

The function was run in a small simulation for all 35 tracks with the
first three of these. Every track got banks that exist, and none of them reads outside the
table's 0x100 bytes. The main code's sound-effect banks take 23808 bytes;
the normal ones take 25152. `chan_setbank` in `src/audio/seqplayer.c` keeps
the old bank when the new one is not loaded.

For the 7-line version, the table address is worked out, not read from a
running game. `audio_init()` always makes the same allocations from
`gAudioInitPool`, which starts at `gAudioHeap` (0x801CE000, map): three 0xA00
audio buffers, then 0x120, 0x1D0, 0x140 and 0x140 bytes. That puts
`gAlBankSets` at 0x801D0370. Its end (0x801D0470) is inside the pool (it ends
at 0x801D0500), and nothing clears the pool later. Entries are 2 bytes, at
0x801D0370 + 2 * track. The values are from the table in the ROM
(0x7CC620):

```
track 03: 0056 (bank 22)      => 0062
track 05: 005a (bank 13)      => 0056
track 06: 005c (bank 0F)      => 0069
track 08: 0060 (bank 0B)      => 005a
track 09: 0062 (bank 0D)      => 005c
track 0A: 0064 (banks 21, 10) => 0060
track 0C: 0069 (bank 15)      => 0064
```

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- `8131910A 7080`: tested by the user in RetroArch (Mupen64Plus-Next),
  2026-12-16. It works. Not tested on real hardware, where the tracks that
  read past the table could act differently.
- The other versions are not tested.
- Main code: also changes some sound effects (see above). The 7-line version
  doesn't.
- Have the code on before a level loads. A song already playing keeps its
  instruments until the next song starts. For the main code, turn it on
  before you start the game.
- 7-line version: the table address was not checked in a running game. If
  the code does nothing, check that first.
- Some songs may be quiet or have missing or strange parts.
- The 7-line version changes data, so the instruction cache doesn't matter.
  The others change instructions in `main`. The N64's instruction cache can
  keep running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.

## Sound effects are swapped between events

**Codes:** `8131FED0 3B15` + `8131FED2 000F`

**Optional, a different swap:** change the last digit of the second code to
`1` through `F` (`8131FED2 0004`, for example). Each digit is a different
set of swaps.

**Optional 1-line version, events share sounds instead:** `8131FECA 00F8`

**Recorded:** 2026-12-16 19:00:10

**Mechanism:** Sounds are kept in groups (actions, Mario's voice, general,
objects, menu and so on). Each sound has a number in its group. When the game
starts a sound, `update_game_sound()` takes the number out of the request and
sends it to the sound script. The main code flips the low 4 bits of the
number on the way. So sounds trade places in pairs inside each block of 16.
Both sounds in a pair swap, and it is the same every time. 411 of the 414
named sounds change. The game still uses the old number for volume and
priority.

Some of the swaps with `F`:

- Mario's "here we go" and "hoo hoo"
- Mario's jump shout ("yah") and a snore
- Mario's "yahoo" and "ooof"
- The sound of collecting a 1-Up and the sound of a star appearing
- The pause sound and the power meter sound
- The message opening sound and a hand sound from the title screen
- A coin becomes a short pound. A red coin becomes a door opening.

With `4`, "yahoo" trades with the jump shouts, "whoa" with "here we go",
"haha" with the dying shout, and "mama mia" with a punch shout.

The 1-line version rounds the number down to a multiple of 8, so each group
of 8 events plays the same sound. It changes 340 of the 414 named sounds.

**Evidence:** original and new instructions (read from the ROM, RAM = ROM +
0x80245000):

```
0x8031fec4: 0003ac02 srl  s5,v1,0x10    (sound number, not changed)
0x8031fec8: 32b800ff andi t8,s5,0xff => 32b800f8 andi t8,s5,0xf8 (1-line version)
0x8031fed0: 0300a825 move s5,t8      => 3b15000f xori s5,t8,0xf
0x8031ff2c: a1f50058 sb   s5,88(t7)     (soundScriptIO[4], not changed)
```

`s5` is used only for that store. The sizes in `sNumSoundsPerBank` (ROM: 70
30 40 80 20 80 20 40 80 80) are all multiples of 16, and every table in
`sound/sequences/00_sound_player.s` is at least that long. So a changed
number never goes past the end of a table.

**Revisions:** US (rev 0) only. Others not checked.

**Caveats:**

- Main code (`F`): tested by the user in RetroArch (Mupen64Plus-Next),
  2026-12-16. It works. Not tested on real hardware.
- The other digits and the 1-line version are not tested.
- A few events get a sound that never ends by itself, such as bird song or a
  ticking switch. It can keep playing until another sound takes its channel.
  With `F` these are 12 named sounds: the low-priority button press, elevator
  move, swish, the two haunted chair sounds, soft landing, water level
  trigger, enemy alert, vanish, the high Wiggler sound, the Heave-Ho toss and
  Bowser's intro laugh. With `4` to `7`, a star appearing is one of them.
- Music is not changed. The jingles are songs, not sound effects.
- It uses different addresses from "Level songs play on the wrong
  instruments", so both can be on. Use either the main code or the 1-line
  version, not both.
- These codes change instructions in `main`. The N64's instruction cache can
  keep running the old instructions for a short time. Emulators with a
  recompiler (dynarec) may not see the change; if the code does nothing,
  try an interpreter core.
