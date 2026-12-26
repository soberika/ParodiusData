# Bisheriger Stand: what the local Parodius project has already learned

Snapshot 2026-12-26, about 14:30. Read-only analysis.

How to read this:

- **Cited Findings** without a tag: the project's docs state it as checked, or it is directly visible in source code.
- **[doc: read only]** = the docs say it was read in the game code, not tried. **[doc: guess]** = the docs mark it as presumed.
- **[own count]** = counted by me from the ROM lists or source tree with the project's own parsers (`tools/level_data.py`, `tools/guest_level.py`). The game itself was not run.
- **Inferences** = mine only.


Numbers that matter most:

| Fact | Value |
|---|---|
| Enemy types in SNES Parodius lists / used in more than one level | 203 / 24 |
| Enemy types in Gokujou lists / used in more than one list | 135 / 22 |
| Enemy types with a written meaning (name, look, meaning of the extra value) | no catalogue exists |
| Gokujou enemies rebuilt by hand | 1 mechanism (grabbing arm, 4 original types), about 15 min, 375 lines of C plus extraction code |
| Level event commands used / understood | 36 / "only a few" |
| Generated C for the original | about 743,000 lines |
| Bosses, music, level end logic | not investigated for reuse |

## 1. Which level data is decoded, and how similar are the formats across games?

### Takeaway
Terrain and enemy lists of SNES Parodius are fully parseable for all 12 levels, but only level 1 is verified byte for byte against the running game. Gokujou and Jikkyou (SNES) use the same terrain format and the same "list sorted by scroll position" principle, but different record layouts, and enemy type numbers are game-specific.

### Cited Findings

**Terrain (SNES Parodius)**
- Three stages: order of screens (1 byte per 256 px) → screen (8 x 8 blocks, 64 bytes) → block (4 x 4 tiles, 32 x 32 px, 16 tile words). `FFnn` means "mirror image of block nn". Front and back layer are stored separately — [LEVEL.md](../docs/LEVEL.md)
- Unpacked in RAM at fixed places: screens 7F:B000/F000, blocks 7F:9000/D000, order 7F:BF00/FF00 (front/back) — [LEVEL.md](../docs/LEVEL.md)
- Walls are one byte per *tile*, front layer only, 1024 values at 7E:4C00. Values: 0, 6, 9 free; 1, 7, 11 lower half solid; 2, 8, 12 upper half solid; everything else solid. Painting terrain therefore paints collision — [ERFAHRUNGEN.md §4](../docs/ERFAHRUNGEN.md)
- Limits: 60 screens and 256 blocks per layer; the longest level uses 42 order entries. Level 2 already uses block number 255 in the back layer, level 11 uses 254 in front — [ERFAHRUNGEN.md §4](../docs/ERFAHRUNGEN.md)
- Per-level pointer tables in bank 03: enemy list A651, load list A37B, screen order per restart point A3AB, level end A493, scroll start and scroll-speed pointer A4AB — [LEVEL.md](../docs/LEVEL.md)
- Compression is a byte-code scheme with a 1024-byte ring buffer. The unpacker works; repacking changed graphics does not exist — [GRAFIKEN.md](../docs/GRAFIKEN.md)

**Enemy and event list (SNES Parodius)**
- ROM record for an enemy: 7 bytes (scroll word, type word, x byte, y byte, extra byte). Command: 6 bytes (scroll, `8000`-`804A`, value). There is also a compact "group of three" record — [LEVEL.md](../docs/LEVEL.md)
- At level start the game expands this into six word tables from 7E:F000 (scroll, type, x, y, slot area, extra), room for 335 entries plus end mark — [ERFAHRUNGEN.md §4](../docs/ERFAHRUNGEN.md)
- [doc: read only] The list must be sorted by scroll; if no object slot is free the enemy is silently dropped; starting at a restart point skips all earlier entries, *including commands* — [ERFAHRUNGEN.md §4](../docs/ERFAHRUNGEN.md)
- Usage ranges from 87 entries (level 5) to 335 (level 6, completely full) — [ERFAHRUNGEN.md §4](../docs/ERFAHRUNGEN.md)

**Scroll events / commands**
- Commands control colours, music, graphics loading and scrolling. 36 different ones are used, only a few understood: `8004` does nothing, `8038` starts a load list, `800C` writes to `$B0` (stops scrolling or sets flags) — [ERFAHRUNGEN.md §4](../docs/ERFAHRUNGEN.md), [LEVEL.md](../docs/LEVEL.md)
- [own count] 310 command entries over 12 levels. The 10 most frequent commands make up 255 of them; 18 commands occur exactly once — parsed with `level_data.py`

**Verification level**
- Level 1: layout and all 167 entries match the running game byte for byte; back layer tiles identical, front layer 37,896 of 38,192. The differing tiles lie where types B2, B4 and AA appear — [LEVEL.md](../docs/LEVEL.md)
- Levels 2-12: all lists parse cleanly to the end but were not compared with the running game — [LEVEL.md](../docs/LEVEL.md)

**Similarity across the SNES games**

| | Parodius | Gokujou | Jikkyou |
|---|---|---|---|
| Terrain format and bank-7F addresses | base | same | same |
| Unpacker | base | same codes; bit 15 of the length = tiles stored plane by plane | same codes; bit 15 as a flag |
| Enemy record | 7 bytes, command 6 | 14 bytes (scroll, x, y, slot, type/command, +10, extra) | 13 bytes, command 8, fields mostly unread |
| Types in lists | 203 | 135 (cleanly parsed lists) | not counted |
| Hardware | plain | plain LoROM | SA-1 chip |

— [NACHFOLGER.md](../docs/NACHFOLGER.md)

- Terrain match was checked on three levels per successor game at level start: 840 of 840 tiles per layer in undisturbed frames — [NACHFOLGER.md](../docs/NACHFOLGER.md)
- Wall values differ and need mapping (Gokujou 1 → 3, 2 → 1). This was derived from pictures, not from code — [GAST_LEVEL.md](../docs/GAST_LEVEL.md)
- Of 778 longer Parodius routines, only 76 reappear nearly unchanged in Gokujou and 46 in Jikkyou — [NACHFOLGER.md](../docs/NACHFOLGER.md)
- Gokujou level 1 terrain runs in the SNES Parodius mod up to scroll 3040. Tiles matched Gokujou exactly at 15 scroll positions (1562 to 2962); the map differed in at most 32 of 8192 fields — [GAST_LEVEL.md](../docs/GAST_LEVEL.md)
- The Gokujou ROM locations (screens, blocks, order, walls, tiles, colours, claw data) are hard-coded constants for level 1, not a general level loader — `guest_level.py`
- [own count] The first ten Gokujou lists parse cleanly with 6 to 442 entries each, about 1,970 enemy entries in total. Lists 3 and 9 jump back in scroll position (the docs presume several sections per level) — parsed with `guest_level.py`; [NACHFOLGER.md](../docs/NACHFOLGER.md)

### Inferences
- One engine-level terrain model (order → screens → 32 px blocks → 8 px tiles with collision per tile) can hold all three SNES games without loss.
- A common event record (scroll, type, x, y, extra) also fits, but `type` must be namespaced per game.
- An own engine need not inherit the 335 / 256 / 60 limits. Gokujou list 8 (442 entries) would not even fit into the Parodius tables.
- Scroll control is data plus commands plus a scroll-speed table. The speed table format is only named, not described, so faithful level pacing still needs decoding.

### Gaps
- Meaning of most of the 36 commands; format of the scroll-speed data; Jikkyou record fields; Gokujou command set.
- Levels 2-12 are unverified against the running game.
- Docs disagree slightly on the list limit: 335 plus end mark (ERFAHRUNGEN.md) versus "at most 336" (LEVEL.md). The code uses 335.
- No doc gives per-level terrain locations in Gokujou beyond level 1.

## 2. How are enemies represented? What is data, what is code, and what did one rebuilt enemy cost?

### Takeaway
Placement, start values, animation tables and graphics are data; behaviour is code (a per-type state machine). Rebuilding the first Gokujou enemy took roughly a quarter of an hour, but it is one mechanically simple enemy. No catalogue of types exists for either game.

### Cited Findings

**Representation**
- 36 slots of `$50` bytes from `$0D60`, shared by enemies, their shots, bells and capsules. Up to 34 were in use at once — [ERFAHRUNGEN.md §5](../docs/ERFAHRUNGEN.md)
- Slot fields known: x, y, flags, type, half width/height, state (selects the routine), hit cooldown, explosion kind, hit points, extra value — [ERFAHRUNGEN.md §5](../docs/ERFAHRUNGEN.md)

| Data | Code |
|---|---|
| Position, scroll trigger, extra value (level list) | State routines per type: start list at `A37E`+type, bank at `A60C`+type/2 [doc: read only] |
| Start values per type in bank 02: flags, size, hit points, cooldown, explosion [doc: read only] | Meaning of the extra value, different for each type |
| Graphics blocks, sprite part lists, animation sequences | Movement, aiming, spawning of shots, terrain-painting enemies |

— [ERFAHRUNGEN.md §5](../docs/ERFAHRUNGEN.md), `guest_level.py`

- Enemies aim at a fixed address, the player 1 ship. The docs count 64 direct accesses in bank 01 (cutscenes and bosses), 47 in bank 04, 5 in bank 06, plus 44 places loading the address — [ZWEI_SPIELER.md](../docs/ZWEI_SPIELER.md)

**How many types**
- Parodius: 203 types in the lists, 24 in more than one level, 179 in exactly one. "What they are is not written down" is named as the first gap an editor needs filled — [ERFAHRUNGEN.md §5](../docs/ERFAHRUNGEN.md)
- Special cases among the 24: AA, B2, B4, B6 paint into the terrain and need its tiles — [ERFAHRUNGEN.md §5](../docs/ERFAHRUNGEN.md)
- An odd type number means the entry uses a fixed object slot (bosses and multi-part figures) — [LEVEL.md](../docs/LEVEL.md)
- [own count, confirms and extends the docs] The 24 shared types cover 1,192 of 2,306 placed objects (52 %). Type 50 alone has 353. 106 of the 203 types are odd (fixed slot), but these are only 226 placements. 78 types are placed exactly once in the whole game. Among the 97 normal types, 51 are used with more than one extra value — `level_data.py`
- [own count] Generated code names state routines for 244 object numbers with 754 state routines in total: median 2 per object, maximum 11. Not every object found this way appears in a level list, so there are spawned sub-objects too — `src/gen/*.c`, function names `ObjNNN_StateNN`
- Gokujou: 135 types — [NACHFOLGER.md](../docs/NACHFOLGER.md); the later document says "roughly 120 kinds" to rebuild — [ERFAHRUNGEN.md §6](../docs/ERFAHRUNGEN.md)
- [own count] Gokujou: 135 reproduced; 22 types occur in more than one list and cover about 940 of 1,990 placements — `guest_level.py`

**The grabbing arm (first and only rebuilt enemy)**
- Covers four Gokujou types: 50 (rides rail, drops figure), 52 (goes down a rope, fetches figure), 54 (the figure), 56 (rope) — [GAST_LEVEL.md](../docs/GAST_LEVEL.md)
- Work needed: find list entries, read the behaviour in assembly, extract values and pictures with a tool, write the sequence in C by hand, compare frame by frame with running Gokujou — [GAST_LEVEL.md](../docs/GAST_LEVEL.md)
- Code size: 375 lines in `guest_claw.c`, with 12 arm phases and 3 figure phases, plus roughly 100 lines of extraction in `guest_level.py`. Placements, speeds, hit boxes, animation steps and images come from the ROM; gravity, bounce, timing and the phase logic are constants and code in C
- Time: "about a quarter of an hour" — [ERFAHRUNGEN.md §6](../docs/ERFAHRUNGEN.md)
- Accuracy: 148 of 154 compared samples equal; 5 differ by one blink step, 1 figure appears a frame late — [GAST_LEVEL.md](../docs/GAST_LEVEL.md)
- Not reproduced: difficulty scaling (fixed at the lowest level), rope blocking shots, rope falling apart — [GAST_LEVEL.md](../docs/GAST_LEVEL.md)
- It occupies normal enemy slots, so the original game supplies hits, score, sound, explosion, second player and save states. It draws its own images from outside graphics memory — [GAST_LEVEL.md](../docs/GAST_LEVEL.md)
- It borrows type numbers 104 and E4 from later levels plus a mark in `+4C`; the docs say many new enemies need a proper number list — [ERFAHRUNGEN.md §6](../docs/ERFAHRUNGEN.md)
- Still missing in that one level piece: 12 of 14 kinds — [GAST_LEVEL.md](../docs/GAST_LEVEL.md)

### Inferences
- Reuse is concentrated. About 20 ordinary Parodius types (24 minus the 4 terrain painters, minus 41, which is odd and so fixed-slot) are the natural first engine toolkit.
- Naive extrapolation of 15 minutes x 135 types is about 34 hours of agent time. I would not plan with it: the arm neither shoots nor aims, and used the original game's hit, score and sound code. An own engine must first supply those services.
- The arm shows a workable split for a data-driven engine: generic slot, animation player, hit box and mover, plus a small phase script per type. Its phases (move to a goal, play animation, wait, spawn child, follow parent, fall and bounce) are candidates for reusable building blocks.
- The low median of 2 states per object suggests many simple types, but states can be long; this is a weak indicator only.

### Gaps
- No names, pictures or extra-value meanings for any type list; no effort data for a shooting or aiming enemy, or a boss.
- The "15 minutes" is a statement in the docs. I found no log to confirm it, and it is unclear whether it includes the frame comparison.
- "Roughly 120" versus 135 Gokujou types is unexplained (perhaps bosses are left out).

## 3. How does the mod hook into the recompiled original, and where are the limits?

### Takeaway
Twelve fixed hook points run C code before original routines, and working on the game's own RAM makes data swaps cheap. Limits appear exactly where a free editor wants to go: graphics per section, 36 slots, unknown commands, bosses, level ends, music. The generated C is no basis for readable engine code.

### Cited Findings

**Mechanism**
- `snesrecomp` translates the user's own ROM to C; original, mod and story mode are separate programs. The original contains no mod code — [ERFAHRUNGEN.md §1-2](../docs/ERFAHRUNGEN.md), [MODS.md](../docs/MODS.md)
- 12 hook points are inserted at code generation, listed in `mod_points.def`. A hook can change RAM and continue, or skip the original routine — `mod_api.h`
- Key hooks for levels: `level_draw` (swap terrain), `enemies_update` (swap list), `object_update` (replace behaviour), `object_hits`, `sprites_build` — [ERFAHRUNGEN.md §3](../docs/ERFAHRUNGEN.md)
- Most successful principle per the docs: let the game do the work and swap only data. Two-player mode runs the one player routine twice with swapped data instead of rewriting 525 accesses — [ERFAHRUNGEN.md §7](../docs/ERFAHRUNGEN.md)

**Limits**

| Area | Documented limit |
|---|---|
| Graphics memory | Enemy graphics are loaded per section. An enemy in a foreign section may look wrong; whether it can crash is unchecked. Way out: draw images outside graphics memory with `PpuSetExtraObjects` |
| Sprites | 128 at once; measured 77 alone, 115 with two players |
| Object slots | 36 shared, up to 34 used; overflow is dropped silently |
| Timing | Randomness depends on leftover CPU time per frame (`$8E`). Mod work must not be charged to the game, or random numbers change |
| Hook position | Only the start of routines called by JSR/JSL; no "after" hook |
| State / RAM | Everything a mod remembers must be in game RAM or `mods_state`; changing its size invalidates save states |
| Level end | Stop position is in ROM (03:A493), usually followed by the boss. The Gokujou piece avoids it by jumping onward at 3040 |
| Several custom levels | Mark, file and end are made for exactly one guest level |
| Test start | Only from the beginning of a level |
| Bosses, music | "Both not investigated"; bosses have fixed slots and their own sequences |
| Speed | Runs at 60 instead of 50 fps, about 20 % faster than the European original; never compared with an emulator or console |

— [ERFAHRUNGEN.md §3-9](../docs/ERFAHRUNGEN.md)

- Mods must be re-docked for every other game, since few routines are shared — [NACHFOLGER.md](../docs/NACHFOLGER.md)
- Whole game logic runs inside the frame interrupt and waits there for the next one; a framework patch (`nested-nmi.patch`) is mandatory — [ERFAHRUNGEN.md §2](../docs/ERFAHRUNGEN.md)

**Readability of generated code**
- [own count] `src/gen/*.c` has about 743,000 lines (37 MB); `src/gen-mod/*.c` about 745,000. A sample from bank 06 shows register, flag and cycle bookkeeping for every CPU instruction, with labels named after addresses. It is a simulation of the CPU, not game logic in readable form — `src/gen/bank06_v2.c`
- Enemy behaviour is therefore read with a disassembler (`disasm.py`), not from the C — [ERFAHRUNGEN.md §7](../docs/ERFAHRUNGEN.md)
- PlayStation tooling is no better: a trial produced about 2.2 million lines from a 300 KB program, "hardly readable" — `PSX/LIESMICH.md`

**What works and what it took**
- Working: two simultaneous players with own character and bar, autopilot, pause menu with level select, Aseprite sprite for player 2, Gokujou terrain piece with the arm, story mode chaining levels — [ERFAHRUNGEN.md §1](../docs/ERFAHRUNGEN.md)
- Tests: 20 fixed runs compare RAM, picture, sprites, colours and sound commands with stored results in about half a minute. They cover neither most bosses nor the ending, and show change, not correctness — [MODS.md](../docs/MODS.md)
- "Own engine from zero" was rejected earlier, because controls, weapons, hits and about 200 enemy types would have to be made anew — [ERFAHRUNGEN.md §7](../docs/ERFAHRUNGEN.md)

### Inferences
- The mod route is strong for "SNES Parodius levels rearranged" and as a reference to compare against. It gets worse with each foreign enemy, since each one must live inside Parodius' slots, RAM and timing.
- For an own engine, the recompiled game is most valuable as a test oracle: scripted input, memory dumps and frame comparison already exist.
- The earlier rejection of an own engine rests on the count of 200 types. The concentration on about 20 shared types weakens that argument for a *new* game, but not for full recreations of the originals.

### Gaps
- Player physics, weapon behaviour and scoring are not documented as rules, only as memory areas and routine addresses. An own engine needs them.
- Sound driver and music formats: nothing in the docs.
- Whether foreign enemies crash or only look wrong: the decisive experiment (put every type into level 1) is proposed, not done.

## 4. What does the Parodius Portable (PSP) analysis say about the event lists of the other games?

### Takeaway
Games 2 to 5 of the PSP collection all contain event lists ordered by scroll position, so the editor principle fits the series. This comes from file structure only; nothing was run, and behaviour is again code.

### Cited Findings
- The PSP collection is five separate programs behind a menu, with no shared engine — [PSP_PORTABLE.md](../docs/PSP_PORTABLE.md)
- [doc: interpreted, not checked in a running game] Event lists, 16-bit little-endian values, first word = scroll position, sorted:

| Game | Bytes per entry | Rough size |
|---|---|---|
| Parodius! | 16 | about 2,300 entries |
| Jikkyou | 16 | about 3,100 entries |
| Gokujou | 12 | region of about 30 KB |
| Sexy Parodius | 12 | region of about 38 KB |
| MSX Parodius | none found | - |

— [PSP_PORTABLE.md](../docs/PSP_PORTABLE.md)

- Jikkyou order: scroll, x, y, extra, type; types from `8000` are commands, as on SNES. The other three order the fields differently, and some entries contain pointers to code or data — [PSP_PORTABLE.md](../docs/PSP_PORTABLE.md)
- Jikkyou graphics are uncompressed and readable (images, palettes, sprite parts). Level 1 was output in colour and looks right. Block kind 6 is unknown, kind 8 presumably the terrain map — [PSP_PORTABLE.md](../docs/PSP_PORTABLE.md)
- Graphics of the other four games were not examined — [PSP_PORTABLE.md](../docs/PSP_PORTABLE.md)
- The document's own conclusion [doc: guess]: a common format of scroll, type, x, y and extra probably covers all four games, with one converter per game. Behaviour cannot be taken over and must be rebuilt like the arm — [PSP_PORTABLE.md](../docs/PSP_PORTABLE.md)
- For Gokujou terrain, the SNES version remains the closer source — [PSP_PORTABLE.md](../docs/PSP_PORTABLE.md)

### Inferences
- From the documented address ranges, Gokujou has room for about 2,500 and Sexy for about 3,200 entries of 12 bytes. This is division, not a count.
- Entries with pointers mean a plain numeric `extra` is not enough. A common format needs a free per-type parameter field.

### Gaps
- No type counts, no list-to-level mapping and no field meanings for the PSP versions.
- Terrain formats of the PSP versions are not decoded.

