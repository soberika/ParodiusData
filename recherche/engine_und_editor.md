# Engine, level editor, data design, verification and legal basics for a new horizontal shoot-'em-up

State: 26 December 2026. Release dates marked "GitHub" were read from the GitHub release API on that day. "Search summary" means the claim was read in a search result summary, not on the full page.

## 1. Which technical basis is suitable?

### Takeaway
Recommended: an own C/C++ program with SDL3 and Dear ImGui, with the game logic as a separate integer-only library. Runner-up: Godot 4.8 with self-written movement and collision. The deciding factor is this project's situation (a C/CMake toolchain and a recompiled C version of the original already exist), not a general superiority of SDL.

### Cited Findings

**Versions, licences, cost**

| Basis | Version / state | Licence and cost |
|---|---|---|
| SDL3 | 3.4.22 (1 Dec 2026); 3.5.2 is only a preview (19 Dec 2026) — [GitHub](https://github.com/libsdl-org/SDL/releases) | zlib, free — [GitHub](https://github.com/libsdl-org/SDL) |
| Dear ImGui (editor UI) | 1.93.1 (26 Nov 2026) — [GitHub](https://github.com/ocornut/imgui/releases) | MIT, free — [GitHub](https://github.com/ocornut/imgui) |
| raylib (simpler alternative to SDL) | 6.2 (15 Oct 2026) — [GitHub](https://github.com/raysan5/raylib/releases) | zlib, free — [GitHub](https://github.com/raysan5/raylib) |
| Godot | 4.8-stable (10 Dec 2026); 4.7.2 (18 Aug 2026) — [GitHub](https://github.com/godotengine/godot/releases) | MIT, free — [GitHub](https://github.com/godotengine/godot) |
| MonoGame | 3.8.6.1 (4 Nov 2026) — [GitHub](https://github.com/MonoGame/MonoGame/releases) | Ms-PL, free — [LICENSE](https://github.com/MonoGame/MonoGame/blob/develop/LICENSE.txt) |
| LÖVE | Last release 11.5 (3 Dec 2023); repository still active in Dec 2026 — [GitHub](https://github.com/love2d/love/releases) | zlib — [license.txt](https://github.com/love2d/love/blob/main/license.txt) |
| GameMaker | Version not checked; new runtime GMRT free for commercial use from 1 Jan 2027 — [GamingOnLinux, Oct 2026](https://www.gamingonlinux.com/2026/10/gamemaker-announce-their-next-gen-runtime-gmrt-will-be-free-for-commercial-use/) | Free for non-commercial use; commercial licence 99.99 USD once, read 26 Dec 2026 — [gamemaker.io](https://gamemaker.io/en/get) |
| Unity | Version not checked | Personal free up to 200,000 USD revenue and funding; Pro from 2,310 USD per seat and year (search summary) — [Unity](https://unity.com/products/pricing-updates) |
| SHMUP Creator | Released 15 Mar 2022; 93% of 86 reviews positive — [Steam](https://store.steampowered.com/app/1289520) | 58.99 EUR, on offer at 47.19 EUR until 4 January (read 26 Dec 2026) — [Steam](https://store.steampowered.com/app/1289520) |
| OpenBOR | Last release v7533 (1 Jan 2024); repository active Dec 2026 — [GitHub](https://github.com/DCurrent/openbor/releases) | BSD-3-Clause — [GitHub](https://github.com/DCurrent/openbor) |

**256x224 and pixel-perfect scaling**
- SDL3 has a device-independent logical resolution with an integer-scale mode (search summary) — [SDL wiki](https://wiki.libsdl.org/SDL3/SDL_SetRenderLogicalPresentation)
- Godot: stretch mode `viewport` renders at the base size and then scales. Since 4.2, stretch scale mode `integer` rounds the factor down, with black bars around the picture — [Godot docs](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html)
- Godot can snap 2D nodes to whole pixels. The docs warn this can make movement less smooth — [Godot ProjectSettings](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html)

**Fixed 60 Hz and determinism**
- Godot runs `_physics_process()` at a fixed rate, 60 per second by default — [Godot ProjectSettings](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html)
- Community sources, mostly 2022 to 2024, say Godot's built-in physics is not deterministic; the fixed-point add-on SG Physics 2D was made for that reason (search summary) — [Godot forums](https://godotforums.org/d/28338-getting-started-with-sg-physics-2d-and-deterministic-physics-in-godot-good-for-rollback-netcode)
- Godot can run without a window (`--headless`) and with a forced frame step (`--fixed-fps`), which helps automated tests — [Godot command line](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)

**Hot reload and in-game editor**
- Godot can reload changed scripts and scenes in the running project ("Synchronize Script Changes" and "Synchronize Scene Changes") — [Godot debugging tools](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/overview_of_debugging_tools.html)
- Godot scripts marked `@tool` run inside the Godot editor, so custom editing tools can be built there — [Godot docs](https://docs.godotengine.org/en/stable/tutorials/plugins/running_code_in_the_editor.html)
- Dear ImGui is designed for content creation and debug tools, not for end-user interfaces. It names full right-to-left text support among the features it lacks — [ImGui README](https://github.com/ocornut/imgui/blob/master/docs/README.md)
- SDL3 can load a code library at runtime, the building block for swapping game logic in a running program — [SDL_LoadObject](https://wiki.libsdl.org/SDL3/SDL_LoadObject)

**Shmup-specific kits**
- SHMUP Creator has a level editor, horizontal levels, and editors for enemies, explosions, menus and HUD. It advertises "no code, no scripts" and exports to Windows and Steam Deck without royalties. The store page does not mention co-op — [Steam](https://store.steampowered.com/app/1289520)
- Danmakufu ph3 is a script-driven bullet-hell engine; the fork DNH-V is based on ph3.5 and adds netplay (search summary) — [DNH-V](https://github.com/gmestanley/DNH-V), [ph3 tutorials](https://sparen.github.io/ph3tutorials/ph3tutorials.html)

### Inferences

Suitability for this project (my assessment, no benchmark or prototype was made):

| Basis | Exact original behaviour | Editor inside the game | Work before first playable | Verdict |
|---|---|---|---|---|
| C/C++ + SDL3 + ImGui | Best: integer logic, can be linked or run beside the recompiled C game | Built by us, fully tailored | High: sound, menus, input, assets are our job | **Recommended** |
| Godot 4.8 | Good if its physics is avoided and positions are integers | Easy to build with its UI nodes | Low to medium | **Runner-up** |
| MonoGame | Good, C# with integers | Built by us | High | No clear advantage over SDL3 here |
| LÖVE | Possible, Lua reloads easily | Built by us | Medium | Last release is three years old |
| GameMaker | Possible | Built by us, in a proprietary tool | Low to medium | Proprietary dependency |
| Unity | Possible | Possible | Medium | Heavy for 256x224 sprites |
| SHMUP Creator | Poor: no scripts for special behaviour | Included | Very low | Useful as an inspiration for the editor UI |
| Danmakufu, OpenBOR | Poor fit: vertical bullet hell and beat-'em-up respectively | No | Medium | Not recommended |

- Local co-op is no selection criterion: every general-purpose basis can read two controllers. It must be designed into the data from the start (list of players, target choice per enemy, respawn rules).
- For a non-programmer, text-based code and data matter most, because AI can edit, compare and test them. This speaks for SDL3, Godot, MonoGame and LÖVE.
- Proposed structure for the recommended route:
  1. `core`: game logic without graphics, sound, clock or file access. Input: two controller states. Output: new state, once per 1/60 s. Only integers and fixed-point numbers, own random generator stored in the state.
  2. `app`: SDL3 window, 256x224 picture, integer scaling, sound, controllers.
  3. `editor`: Dear ImGui in the same program, using the same `core`. Test from the current position by fast-forwarding or from a snapshot.
  4. `tests`: run `core` without a window against recordings.
- Data hot reload (levels, enemies, patterns) gives most of the benefit. Code hot reload through a swappable library is optional.
- What would change the recommendation: if exact original behaviour is not a goal, Godot is the better choice because it saves the infrastructure work.
- Suggested decision test: build the same short section (one enemy wave, scrolling, one player) in both SDL3 and Godot, then compare effort and trace accuracy.

### Gaps
- No tested comparison of input latency or pixel output between the engines was found or made.
- "SHMUP Construction Kit" was not researched. For SHMUP Creator, co-op support and underlying engine are not stated on the store page.
- GameMaker and Unity were not checked for determinism. The Unity version was not checked.
- Danmakufu: no confirmed current version, date or licence.

## 2. Existing level editors or an own in-game editor?

### Takeaway
Tiled and LDtk can store spawn events as objects with extra fields, but nothing in the pages read describes a timeline or autoscroll preview. Recommended: an own editor for events, paths and testing, with optional Tiled import for landscape only.

### Cited Findings
- **Tiled** 1.12.2 (27 May 2026), actively developed — [GitHub](https://github.com/mapeditor/tiled/releases)
- Tiled offers points, polygons, polylines, tiles and templates. All objects can have custom properties and can refer to other objects, shown as arrows. The page mentions no timeline — [Tiled manual](https://doc.mapeditor.org/en/stable/manual/objects/)
- **LDtk** 1.5.3 (15 Jan 2024) is the last release; the repository received commits in Nov 2026 — [GitHub](https://github.com/deepnight/ldtk/releases). MIT licence — [GitHub](https://github.com/deepnight/ldtk)
- LDtk entities have typed custom fields with limits (numbers, enums, arrays) — [LDtk entities](https://ldtk.io/docs/general/editor-components/entities/)
- LDtk stores levels as JSON with world coordinates, pixel positions and typed field values including grid points — [LDtk JSON doc](https://github.com/deepnight/ldtk/blob/master/docs/JSON_DOC.md). The format "evolves on each app update" — [LDtk JSON](https://ldtk.io/json/)
- **Ogmo Editor 3**: last release 3.4.0 (31 Dec 2020), last repository push June 2024, MIT — [GitHub](https://github.com/Ogmo-Editor-3/OgmoEditor3-CE)

### Inferences
- A spawn can be modelled in Tiled or LDtk as a point whose x position is the scroll position. That covers simple waves.
- It does not cover what matters in this genre: seeing what is on screen at scroll position X, flight paths over time, changes of scroll speed, boss phases, and "test from here with two players". These need the real game logic, so the editor should run inside the game.
- Ogmo is not advisable for a new project because of its age.
- LDtk is usable, but its last release is almost two years old. Tiled is the safer import source.
- Smallest useful editor: scrollable level strip, event list below it, place/move/delete enemies, property panel, play from the current position, undo, automatic backup. Paths, patterns and bosses come later.

### Gaps
- No existing open-source editor with an autoscroll timeline for horizontal shooters was found, but no dedicated search was made for one.
- Tiled extensions (scripts) could add a preview; this was not examined.

## 3. How are shoot-'em-up stages described as data?

### Takeaway
Released games use compact tables: position plus type plus a few parameters, with behaviour in code as a state machine per enemy. A new engine should keep this split and add readable files, reusable paths, and a small script language only where needed.

### Cited Findings

**Scroll-position event lists**
- **Tyrian** (vertical shooter, open source port): an event record holds `eventtime`, `eventtype` and six data values — [varz.h](https://github.com/opentyrian/opentyrian/blob/master/src/varz.h)
- Each frame it processes all events with `eventtime <= curLoc`. `curLoc` grows with the background movement, so the list follows scroll position rather than clock time. Events also change scroll speed, and some jump within the list — [tyrian2.c](https://github.com/opentyrian/opentyrian/blob/master/src/tyrian2.c)
- A special mode (`forceEvents`) advances the position when the background stands still — [tyrian2.c](https://github.com/opentyrian/opentyrian/blob/master/src/tyrian2.c)
- **Contra (NES, Konami)**, annotated disassembly: enemies are listed per screen in at least three bytes: x offset, repeat count plus type, y offset plus three attribute bits. Each enemy type interprets the attribute bits itself — [Enemy Routines](https://github.com/vermiceli/nes-contra-us/blob/main/docs/Enemy%20Routines.md)
- **This project's original** works the same way: scroll position, type or command, x, y, slot range and extra value; up to 335 sorted entries; types from `8000` upwards are commands for colours, music, loading and scrolling — `docs/ERFAHRUNGEN.md`, sections 4 and 5 (no URL)

**Behaviour, hitboxes, bosses**
- In Contra every enemy has a list of routines and executes its current one each frame. When it is destroyed, it is switched to a defined "destroyed" routine — [Enemy Routines](https://github.com/vermiceli/nes-contra-us/blob/main/docs/Enemy%20Routines.md)
- The project's original stores per object: position, half width, half height, hit points, invulnerability time, explosion type and a state number that selects the routine — local file `ERFAHRUNGEN.md`, section 5 (no URL)

**Bullet patterns**
- **BulletML** 0.21 by Kenta Cho is an XML language for bullet barrages with a `horizontal` type. Building blocks: `fire`, `bullet`, `action`, `repeat`, `wait`, `changeDirection`, `changeSpeed`, `accel`, `vanish`. Direction types include `aim`, `absolute` and `relative`. Times are frames of 1/60 s — [BulletML Reference](https://www.asahi-net.or.jp/~cs8k-cyu/bulletml/bulletml_ref_e.html)
- A C++ library (libBulletML) exists; a maintained fork needs C++11 (search summary) — [libbulletml](https://hacktivis.me/git/libbulletml/file/README.en.html)
- A Python port documents a known bug in the reference implementation concerning relative speed (search summary) — [python-bulletml](https://yukkurigames.com/python-bulletml/)

**Script language**
- Lua 5.5.1 (5 Aug 2026) is current — [GitHub](https://github.com/lua/lua/releases)

### Inferences

Proposed data design, everything as text files with a version number:

| File | Content |
|---|---|
| `level.json` | Landscape reference, scroll segments (speed, direction, stop), checkpoints, music, end |
| `events` in the level | Sorted by trigger; each with a stable ID, type, x, y, parameters, optional difficulty and player count |
| `enemy.json` | Graphics, animation, hitboxes (hurts player / can be hit / blocks), hit points, points, drop, behaviour name, allowed parameters |
| `path.json` | Points plus speed in frames; sampled to fixed-point positions |
| `pattern.json` | Bullet patterns with the BulletML ideas, not necessarily its XML |
| `boss.json` | Phases with entry condition (hit points, time), attacks, destructible parts, next phase |

Example event:

```json
{"id": 17, "trigger": {"scroll": 1024}, "type": "penguin_wave", "x": 256, "y": 96, "params": {"count": 5, "gap": 12}}
```

- Triggers need three kinds: scroll position, frames since another event, and condition (for example "miniboss defeated"). Scroll position alone fails when scrolling stops, which is why Tyrian needs `forceEvents`.
- Behaviour in three levels: (1) fixed building blocks with parameters, enough for most enemies; (2) state tables for enemies and bosses; (3) code or Lua for special cases. Starting with a self-made virtual machine is not advisable, since it needs its own debugger.
- If Lua is used in the deterministic core, it should only use integers and the core's own random generator.
- The engine should list parameters and limits per enemy type in `enemy.json`; the editor can then generate its input fields automatically.
- Unknown original commands should be imported and displayed, not silently discarded.

### Gaps
- No systematic survey of many shooters: the evidence is Tyrian, Contra and the project's own analysis.
- No source found for spline paths or boss data formats in commercial shooters; that part of the design is inference.

## 4. How can original behaviour be verified?

### Takeaway
Proven method: run original and reimplementation with identical inputs and compare the state after every frame. The snesrev projects do exactly this for SNES games. For an engine with a different memory layout, compare selected fields rather than all RAM.

### Cited Findings
- **zelda3** (reimplementation of a SNES game in C): can run the original machine code side by side and compares the RAM after each frame — [zelda3 README](https://github.com/snesrev/zelda3/blob/master/README.md)
- zelda3 snapshots also contain the controller history, so a playthrough can be replayed in turbo mode as a check — [zelda3 README](https://github.com/snesrev/zelda3/blob/master/README.md)
- **snesrev/smw** runs both versions and compares frame by frame; its README calls it an early version with bugs (search summary) — [copy of the smw repository](https://github.com/CowSoftware/smw)
- **BizHawk** Lua: `event.onframeend` runs a function after every frame, `mainmemory.read_*` reads memory, `movie.getinput(frame)` returns the recorded buttons — [BizHawk Lua functions](https://tasvideos.org/BizHawk/LuaFunctions)
- **Mesen** offers Lua callbacks for events through `emu.addEventCallback` (documentation read is for the old version 0.9.9) — [Mesen docs](https://www.mesen.ca/docs/apireference/callbacks.html); a third-party mirror shows the `endFrame` event for Mesen 2 (search summary) — [Context7](https://context7.com/sourmesen/mesen2/llms.txt)
- Project-specific trap: the original's random numbers depend on leftover CPU time per frame (`$8E`), and the recompiled version runs at 60 instead of 50 frames per second and has never been compared with an emulator or real console — local file `ERFAHRUNGEN.md`, sections 3 and 9 (no URL)

### Inferences

Proposed procedure:
1. Record per frame from the recompiled game: frame number, both controllers, scroll position, random value, player state, and for all 36 object slots type, state, x, y, half sizes, hit points. A simple binary or CSV file is enough.
2. Give the new engine the same inputs and the same starting state.
3. Compare automatically and stop at the **first** difference with frame, object and field. Later differences are mostly consequences.
4. Feed the recorded random values into the new engine at first. This separates "wrong movement" from "different randomness".
5. Match objects by spawn event ID, not by slot number, because the new engine may assign slots differently.
6. Start with a single enemy without a player, then a wave, a level section, and a boss last.
7. Define tolerance per field: exact for position, state and hit points; graphics only by visual comparison.
8. Run the comparisons after every AI code change. This is the most important safety net for someone who does not read the code.

- First validate the reference itself: compare the recompiled game with an emulator over a short recording, otherwise errors of the recompilation become the target.
- The comparison only proves behaviour that occurs in the recordings. A list of enemy types and states covered is needed.
- Recordings contain derived game data. Keeping them local, like the ROM, is the cautious choice.

### Gaps
- No example found of a shoot-'em-up rebuilt in a new engine and checked by field-by-field traces. The cited examples keep the original memory layout, which makes comparison easier.
- Not tested whether the existing recompiled program already offers a suitable recording output.

## 5. Legal basics in Germany and the EU (facts, no legal advice)

### Takeaway
The risk lies mainly in publication, and in names, characters, graphics and music rather than in game ideas. The decompilation exception is narrow and does not permit building a substantially similar program from the results. Konami has stopped fan remakes, including non-commercial ones.

### Cited Findings

**Software law**
- Ideas and principles of a program, including those of its interfaces, are not protected; all forms of expression are — [§ 69a UrhG](https://www.gesetze-im-internet.de/urhg/__69a.html)
- Anyone entitled to use a copy may observe, study and test the program while running it to determine its underlying ideas — [§ 69d (3) UrhG](https://www.gesetze-im-internet.de/urhg/__69d.html), [Directive 2009/24/EC Art. 5(3)](https://www.legislation.gov.uk/eudr/2009/24/article/5)
- A needed backup copy cannot be prohibited by contract — [§ 69d (2) UrhG](https://www.gesetze-im-internet.de/urhg/__69d.html)
- Decompilation without consent is allowed only where indispensable for **interoperability** of an independently created program, by an authorised user, if the information is not readily available, and only for the necessary parts — [Art. 6](https://www.legislation.gov.uk/eudr/2009/24/article/6), [§ 69e UrhG](https://www.gesetze-im-internet.de/urhg/__69e.html)
- The information gained may not be used for other goals, passed on unnecessarily, or used for a program "substantially similar in its expression" — [Art. 6(2)](https://www.legislation.gov.uk/eudr/2009/24/article/6)
- Contract terms contrary to § 69d (2), (3) or § 69e are void — [§ 69g UrhG](https://www.gesetze-im-internet.de/urhg/__69g.html)
- CJEU C-13/20 *Top System* (6 Oct 2021): a lawful purchaser may also decompile to correct errors, without meeting Art. 6, but only as far as needed and not for other purposes (search summary) — [CMS](https://cms.law/en/gbr/legal-updates/decompilation-defences-and-copyright-cjeu-top-system-decision)
- CJEU C-159/23 *Sony v Datel* (17 Oct 2024): changing variables in working memory at runtime does not infringe protection under the Software Directive, if the code is not altered (search summary) — [CJEU press release](https://curia.europa.eu/jcms/upload/docs/application/pdf/2024-10/cp240181en.pdf), [EU IP Helpdesk](https://intellectual-property-helpdesk.ec.europa.eu/news-events/news/cjeu-clarifies-modifying-variables-ram-does-not-infringe-copyright-eu-trade-mark-dispute-support-fit-2024-10-25_en)

**Graphics, music, characters, own versions**
- Adaptations may be published or exploited only with the author's consent, unless the new work keeps sufficient distance from the original. Only in listed cases does the making itself already need consent — [§ 23 UrhG](https://www.gesetze-im-internet.de/urhg/__23.html)
- Private copies for non-commercial private use are allowed, but not from an obviously unlawful source, and they may not be distributed or shown publicly — [§ 53 UrhG](https://www.gesetze-im-internet.de/urhg/__53.html)
- Caricature, parody and pastiche of a published work are permitted — [§ 51a UrhG](https://www.gesetze-im-internet.de/urhg/__51a.html)
- CJEU C-590/23 *Pelham II* (14 Apr 2026): pastiche covers works that evoke existing ones but are noticeably different from them. Humour is not required. Hidden imitation and plagiarism are not covered (search summary) — [CMS](https://cms.law/en/gbr/legal-updates/no-hidden-tracks-cjeu-rules-that-pastiche-must-be-recognisable), [IRIS Merlin](https://merlin.obs.coe.int/article/10546)
- Trade mark and unfair competition law apply in addition — [§ 69g (1) UrhG](https://www.gesetze-im-internet.de/urhg/__69g.html)
- Unauthorised copying, distribution or public communication is a criminal offence with up to three years' imprisonment or a fine — [§ 106 UrhG](https://www.gesetze-im-internet.de/urhg/__106.html)

**Konami's behaviour**
- December 2016: cease and desist against an Unreal Engine remake of the first *Castlevania*. Existing files could stay online for the time being, development had to stop, and a licence was to be looked into — [MCV](https://www.mcvuk.com/development/konami-hit-unreal-engine-castlevania-remake-with-cease-and-desist-)
- *Metal Gear* fan remake: Konami reportedly first allowed it on a non-profit basis, then it was stopped (search summary) — [Techdirt](https://www.techdirt.com/tag/metal-gear/)
- *P.T.* PC remake: taken down after contact from Konami (search summary) — [PCGamesN](https://pcgamesn.com/silent-hills-pt-remake)
- Newer Konami guidelines for individual games, such as *Contra: Operation Galuga* (2024), concern videos and screenshots, not fan games (search summary) — [Konami](https://www.konami.com/games/contra/og/eu/en/guideline/)

### Inferences

| Situation | Risk (my assessment) |
|---|---|
| Private use, own copy, nothing passed on | Low in practice, but not automatically lawful in every step |
| Publishing engine and editor with own graphics, own names, no game data | Lowest risk of the publication options |
| Same, plus import from the user's own ROM | Better than shipping data; does not settle whether the import tool and code derived from decompilation are allowed |
| Publishing recompiled or decompiled original code | High |
| Publishing Konami graphics, music, level data, characters or the name Parodius | High, also without charge |

- § 69e fits a new engine poorly: its purpose is interoperability, not reproduction. The safer route is to describe observed behaviour (tables, measurements) and write new code from that description.
- Practical separation: the engine repository contains no ROM, no generated C code, no extracted graphics or level data. An importer reads the user's own file and stores results locally. A test should block accidental commits.
- Being free of charge is no protection, as the Konami cases show.
- A parody or pastiche argument is possible for a clearly different own work, but uncertain. It should not be planned for a faithful remake.
- Before any publication, a lawyer for copyright and media law should be consulted.

### Gaps
- No Konami statement on fan games from 2024 to 2026 was found, and no case concerning Parodius or Gradius. Absence in the search is not evidence of tolerance.
- Not clarified: how private copying (§ 53) and the special rules for programs (§§ 69a ff.) interact for ROM copies, and how copy protection rules (§ 95a) apply. Games combine software with images and music, so several regimes can apply at once.
- EUR-Lex returned an empty page. The directive text was read on legislation.gov.uk, which publishes the EU text as of 31 Dec 2020. Court rulings were read only as summaries, not in full.
