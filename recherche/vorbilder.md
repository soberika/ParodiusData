# Precedents: from old games to an own engine with a level editor, and what it cost

State: 26 December 2026. Evidence labels used below:
- **[git]** = measured by me on 26 Dec 2026 from the public commit history (first/last commit, commit count, distinct author names). This is independent of what the project says, but shows calendar time only, not hours. Author names can be duplicates (one person, two names), bots or AI, and unpublished prior work is invisible.
- **[claim]** = statement by the project or its developer.
- **[press]** = secondary reporting.
- **[snippet]** = seen only in a search summary, page not opened.

## Q1. Which concrete precedents exist per route, with duration, contributors and method?

### Takeaway
All four routes have produced playable results. The fast ones either had source code (OpenTyrian, TheXTech), a good existing disassembly (snesrev zelda3), or a frame-by-frame comparison against the original (zelda3, smw, mixup). Editors and shared content came from projects that owned an engine with a stable data format and then maintained it for years (ZQuest since 1999, Mega Man Maker since 2017).

### Cited Findings

**Overview**

| Project | Route | Calendar time in public history | People | Result |
|---|---|---|---|---|
| Lunar Magic (Super Mario World) | a: ROM editor | Feb 2000 to first release 24 Sep 2000 | 1 | Standard level editor |
| snesrecomp / psxrecomp | a: recompile | since spring 2026 | 33 / 63 author names | Many native builds, varying maturity |
| Metal Gear Solid (PSX) | b: matching | Oct 2019 to today (7+ years) | 38 | Main executable 100 %, some overlays open |
| Castlevania SotN | b: matching | Jan 2022 to today (almost 5 years) | 61 | about 72 % (US) |
| ReC98 (Touhou shmups) | b: matching | June 2014 to Oct 2026 (12 years) | 1 main developer | 64 %, abandoned |
| zelda3 | c: C reimplementation | Aug to Oct 2022 for the bulk | 1 main, 26 names | Complete, 70-80k lines |
| CannonBall (OutRun) | c: hand-ported C++ | blog 2009, public release Dec 2012 | 1 main, 16 names | Complete, widescreen, higher frame rate |
| OpenTyrian (shmup) | c: port from source | since Feb 2007 | 26 names | Complete |
| OpenRCT2 | c: function-by-function replacement | since Apr 2014 | 800 names | Complete, still very active |
| mixup, Gradius NES | c: JS translation, AI-written | 30 July to 4 Aug 2026 for the 7 stages | 1 person + Claude | Playable end to end [claim] |
| ZQuest Classic | d: new engine + editor | since 1999 | 30 names since 2016 | 1000+ fan games |
| SMBX / TheXTech | d, then ported | SMBX 2009; C++ port v1.3 after 13 days | 1, then 55 names | Mixed Mario content, editor |
| Mega Man Maker | d: new engine + editor | engine 2016, release July 2017, 1.10 in July 2025 | "over half a dozen" | Content of all classic games |

**(a) Modding the original**
- Lunar Magic: FuSoYa started in February 2000, first public release 24 September 2000; solo developer who both coded the editor and reverse engineered the game [snippet] — [Lunar Magic article](https://wikwiand-revamp.pages.dev/en/Lunar_Magic)
- Super Metroid: SMILE by Jathys was released 12 October 2003; SMART by amoeba and TestRunner (forum thread from April 2016) is the de facto standard today and handles repointing automatically [snippet] — [SMILE wiki](https://metroid.fandom.com/wiki/SMILE), [SMART thread](https://forum.metroidconstruction.com/index.php/topic,3895.25.html)
- SMBX X2 shows the binary-patch route for a PC engine: a DLL is injected into the original SMBX 1.3 executable plus assembly hacks. It inherits the limit of 21 sections and has known crashes, according to the competing TheXTech project — [TheXTech wiki](https://github.com/TheXTech/TheXTech/wiki/Compare-with-other-SMBX-branches)

**(b) Decompilation, then port**
- Sonic Retro Engine: public repositories start 13 Feb 2020 (Sonic Mania), 15 Apr 2020 (v3), 15 Dec 2020 (v4), 6 June 2022 (v5); 18 to 60 author names each [git] — [Mania](https://github.com/RSDKModding/Sonic-Mania-Decompilation), [v3](https://github.com/RSDKModding/RSDKv3-Decompilation), [v4](https://github.com/RSDKModding/RSDKv4-Decompilation), [v5](https://github.com/RSDKModding/RSDKv5-Decompilation)
- The v5U engine runs data of the older v3 (Sonic CD) and v4 (Sonic 1 and 2) engines: a real example of several games in one engine, but all from one engine family — [RSDKv5 FAQ](https://github.com/RSDKModding/RSDKv5-Decompilation/blob/master/FAQ.md)
- The developer said Mania required decompiling the engine and also 600+ objects [snippet, claim] — [RSDKv5 FAQ mirror](https://cocalc.com/github/Rubberduckycooly/RSDKv5-Decompilation/blob/master/FAQ.md). The game does not run without assets from an official release — [Mania README](https://github.com/RSDKModding/Sonic-Mania-Decompilation)

**(c) Reimplementation that loads original data**
- zelda3 (snesrev): about 70-80k lines of C. The original machine code can run side by side and RAM is compared after each frame. It uses the PPU/DSP code of the LakeSnes emulator and builds on an existing disassembly for names. Assets are extracted from the ROM; added features include widescreen — [README](https://github.com/snesrev/zelda3)
- zelda3 effort: first commit 11 Aug 2022; 276 of 318 commits fall in Aug-Oct 2022 [git] — [repo](https://github.com/snesrev/zelda3)
- smw (snesrev): playable start to end, also reimplements "a bunch of mods added by Lunar Magic", RAM compared every frame — [README](https://github.com/snesrev/smw). Public since 20 May 2023, 40 commits [git].
- sm (Super Metroid, snesrev): stayed an "early version. It has bugs and the code is messy" — [README](https://github.com/snesrev/sm); commits only from 5 March to 17 April 2023 [git].
- CannonBall: 68000 and Z80 assembler rewritten in C++, original ROMs still needed for graphics and audio, enables higher frame rate and widescreen — [README](https://github.com/djyt/cannonball). The author called it the product of many years of reverse engineering; first public release announced 2 Dec 2012; blog entries on the topic from 2009 on [snippet] — [Sonic Retro forum](https://forums.sonicretro.org/goto/post?id=724150), [blog](https://reassembler.blogspot.com/search/label/outrun)
- OpenTyrian: the original programmer gave the team the Tyrian 2.1 Pascal source, which was converted to C [snippet] — [Open Hub](https://openhub.net/p/opentyrian). First commit 7 Feb 2007, 1243 commits, 26 names [git] — [repo](https://github.com/opentyrian/opentyrian). It is therefore not a reverse-engineering precedent.
- OpenRCT2: procedures were rewritten one at a time and compiled into a DLL that worked with the original program, so the game always stayed playable [snippet] — [early README](https://github.com/Classyreaction/OpenRCT2). Since 2 Apr 2014: 30,999 commits, 800 author names [git] — [repo](https://github.com/OpenRCT2/OpenRCT2)

**(c) Closest precedent: mixup, with Gradius (NES)**
- It translates three games from disassembly into readable JavaScript, each routine keeping its original address, and compares every frame's state against an emulator (Mesen for Gradius). Games: Batman (Game Boy), Gradius (NES), DoDonPachi DaiOuJou (arcade, unfinished) — [README](https://github.com/fabulu/mixup)
- Gradius [claim]: all seven stages, ending and loop playable, "no known divergences", 41 of 42 enemy dispatch entries covered, 19 mods — [README](https://github.com/fabulu/mixup)
- Gradius timing [git]: first commit 30 July 2026; the commit "stages 6 and 7 compared against the cartridge, 0 divergent" is dated 4 Aug 2026. Source is 26 files, about 18,700 lines — [repo](https://github.com/fabulu/mixup)
- It is heavily AI-written: over 1,600 of 1,940 commits carry a Claude co-author line [git]. The README itself does not state this.
- Caveats: self-reported; six shipped crashes were found after a status metric turned out to mean "statically guarded", not "plays" — [README](https://github.com/fabulu/mixup). The Gradius sub-README still says only stage 1 works, so the project's own documents contradict each other — [Gradius README](https://github.com/fabulu/mixup/blob/HEAD/games/gradius/README.md). Last commit 7 Sep 2026 [git].
- Gradius NES has only 32 KB of program code and no code banking, which the author calls "about as friendly as an NES cartridge gets" — [Gradius README](https://github.com/fabulu/mixup/blob/HEAD/games/gradius/README.md)

**(d) New engine with recreated content**
- Zelda Classic: goes back to 1999; a full replica of the first Zelda existed by June 2000 (v1.84); the ZQuest editor was added after the original author teamed up with Armageddon Games (exact date not found); renamed ZQuest Classic in July 2022 over trademark concerns [snippet] — [Zelda Dungeon](https://www.zeldadungeon.net/wiki/Zelda_Classic), [Zelda Wiki](https://zeldawiki.wiki/wiki/Community:Zelda_Classic). PC Gamer (4 May 2026) counts over a thousand fan games — [PC Gamer](https://pcgamer.com/gaming-industry/zquest-classic-interview-zelda-fan-games)
- ZQuest repo: 13,943 commits, 30 names, still active daily in December 2026 [git] — [repo](https://github.com/ZQuestClassic/ZQuestClassic)
- SMBX: written by Andrew Spinks in 2009 in Visual Basic 6, source opened in 2020 [snippet] — [TheXTech](https://github.com/TheXTech/TheXTech). The C++ port's first commit is 11 Feb 2020, tag v1.3 is 24 Feb 2020: 13 days, because source was available [git].
- Mega Man Maker: started by one hobbyist, then "over half a dozen" people — [Shacknews 2017](https://www.shacknews.com/article/100605/mega-makers-creator-on-building-your-own-mega-man-levels)

### Inferences
- Calendar time is driven far more by the starting material (source, disassembly, comparison harness) than by the size of the team.
- For a goal of "own engine plus editor", route (c) with a frame-comparison harness is the best documented small-team route; route (d) is best documented for the editor and mixed content. A hybrid (extract behaviour and data by c, author levels in an own format as in d) is suggested by the evidence, but I found no finished shmup example.

### Gaps
- OpenBOR: only repository data gathered (1310 stars, active in Dec 2026, [repo](https://github.com/DCurrent/openbor)); history not checked. ScummVM not researched beyond its tools repository.
- RetroED and other RSDK editors: no reliable source on effort found.
- CannonBall's layout editor and total hours: not found.
- No project publishes reliable total working hours.

## Q2. How long do full decompilations take, and how complete are they?

### Takeaway
Traditional matching decompilation of a PlayStation-size game takes many years even with dozens of contributors, and usually has gaps. "100 % matched" does not mean understood, readable, or portable.

### Cited Findings
- **Metal Gear Solid (PSX):** 28 Oct 2019 to Dec 2026, 8,470 commits, 38 author names [git]. Main executables 100 %; of 92 overlays (stages, menus) in the base game 84 are complete, 4 in progress, 4 not started; in the VR disc 1 of 57 — [README](https://github.com/FoxdieTeam/mgs_reversing). Making the code shiftable (movable, a precondition for real changes) is still listed as a goal.
- MGS activity was very uneven: 81 commits in 2021, 2,411 in 2023, 517 in 2025, 2,209 in 2026 [git] — [repo](https://github.com/FoxdieTeam/mgs_reversing)
- MGS as basis for a port: a hobbyist compiled the decompiled C natively for an ESP32 [press, snippet] — [Hackaday, 29 Sep 2026](https://hackaday.com/2026/09/29/metal-gear-solid-moves-from-playstation-to-esp32/)
- **Castlevania SotN:** since 1 Jan 2022, 4,638 commits, 61 names [git]; 72.27 % for the US version (page read 26 Dec 2026, undated) — [decomp.dev](https://decomp.dev/Xeeynamo/sotn-decomp). The same project covers PS1, **PSP** (`pspeu`) and Saturn builds — [README](https://github.com/Xeeynamo/sotn-decomp)
- **Super Smash Bros. Melee (GameCube):** repository since mid-2020, 100 % matched on 7 Sep 2026 (19,828 functions) [press] — [Capital & Compute](https://capitalandcompute.net/blog/which-games-has-ai-decompiled/); 144 author names [git] — [repo](https://github.com/doldecomp/melee)
- **ReC98, five PC-98 Touhou shoot 'em ups:** started June 2014, 3,071 commits, 2,958 by one person [git] — [repo](https://github.com/nmlgc/ReC98). After 12 years 64.35 % reverse-engineered; only the first game is 100 %, the others 42-59 % — [project page](https://rec98.nmlgc.net/). This is the closest genre match for the matching route.
- ReC98 ended with a retirement announcement on 5 Oct 2026. Named strains in that post: escalating QA scope, stress, dwindling paid support, and pressure from AI-assisted competitors — [final post](https://rec98.nmlgc.net/blog/2026-10-05). A technical trigger was a random generator shared by enemies and decorative particles, which made separating logic from drawing break replays [press] — [Zeli](https://zeli.app/story/50197434)
- **SNES:** the complete examples found (zelda3, smw) are functional reimplementations checked by RAM comparison, not byte-matching decompilations — [zelda3](https://github.com/snesrev/zelda3), [smw](https://github.com/snesrev/smw)
- **Arcade:** CannonBall is a complete rewrite, not byte-matching — [README](https://github.com/djyt/cannonball)

### Inferences
- Byte-matching is a verification method for compiled C. SNES games were commonly written in assembler, so there is no C original to match; behavioural comparison is the fitting test there.
- Stage-specific code (overlays) is the part that lags in MGS. In a level-based shmup that is exactly where enemies and bosses would sit.
- The shared-RNG problem is directly relevant to any shmup engine: separate the gameplay RNG from the effects RNG early, or give up exact replay parity knowingly.

### Gaps
- No PSP-only game with a completed decompilation found (not proof that none exists).
- No Konami shooter (Gradius, Salamander, Parodius) with a published matching decompilation found in one targeted search.

## Q3. What do static recompilers deliver for understanding game logic, and what not?

### Takeaway
They deliver a running, instrumentable native program quickly, and a good test reference. They do not deliver names, data structures, or an editable description of enemies and levels. That work remains.

### Cited Findings
- **N64Recomp:** instructions are translated "fairly literally", one function per file; it needs a symbol list, currently via an ELF, typically from a disassembly or decompilation. Individual functions can be replaced by patched versions — [README](https://github.com/N64Recomp/N64Recomp)
- **snesrecomp:** translates 65816 code to C, linked with a shared runner; unresolved code goes to an interpreter. A new title needs "accurate function boundaries", indirect-jump configuration, validation and a host app. The Super Mario World port takes its symbols and RAM map from the SMWDisX disassembly. Beta; "A listed title is not a claim of full-game validation" — [README](https://github.com/RetroPortingToolKit/snesrecomp)
- snesrecomp states that the original game logic "remains the source of truth"; it offers co-simulation to find CPU divergences, and `.snesmod` packages are data-only, while native behaviour must be compiled in — [README](https://github.com/RetroPortingToolKit/snesrecomp)
- **psxrecomp:** generated code is never edited by hand. Overlays loaded from disc are invisible to static analysis and are handled by precompiling known ones, capture during play, or an interpreter. Mods use guarded patches and compiled plugins; widescreen is configured per game. Beta — [README](https://github.com/RetroPortingToolKit/psxrecomp)
- Activity [git]: snesrecomp 2,417 commits since 16 Apr 2026; psxrecomp 5,256 since 11 Apr 2026. psxrecomp's prototype was built with Claude Code [claim] — [README](https://github.com/RetroPortingToolKit/psxrecomp)
- **Sexy Parodius (PS1):** a psxrecomp-based project exists. Documented: boot, title and attract-mode gameplay on Windows, a CRT filter as the only mod; no full playthrough claimed — [README](https://github.com/NJH-1001/SexyParoRecomp). All 10 commits are from 3 Sep 2026 [git].
- **PSP:** Phantasy Star Portable 2 Infinity runs as a native build with 60/120 fps options [claim], with heavy, disclosed use of Claude — [README](https://github.com/zmbkilla/PSP2I_Recomp). It uses a separate PSP recompiler toolchain [snippet].

### Inferences
- A recompiled build is best used as the reference in a side-by-side test (the role the original code plays in zelda3 and mixup), and as a place to log spawns, RAM and object states.
- Adding new enemies or levels to a recompiled game remains bound to original memory layout, object slots and video limits unless those routines are replaced. This is route (a) with better tooling, not an own engine.

### Gaps
- No independent measurement of how much a recompiler shortens later decompilation.
- PSPRecomp's own status could not be confirmed from its repository.

## Q4. How did combined-content projects handle differing behaviour, physics and graphics limits? What was built first?

### Takeaway
Successful projects built one engine with one player physics and one visual style first, shipped a deliberately small content set, and recreated foreign content in that style over years. I found no finished project that runs several games' original logic side by side in one level.

### Cited Findings
- **Mega Man Maker, order of work:** first the Mega Engine (2016, GameMaker), then the level builder on top — [Gaming Reinvented](https://gamingreinvented.com/interview/lets-interview-mega-maker-creator-wrecking-programs), [Shacknews](https://www.shacknews.com/article/100605/mega-makers-creator-on-building-your-own-mega-man-levels)
- **Scope cut:** the first release covered only Mega Man 1-6 (all NES), and not even all assets of those, which would have been "too ambitious for a hobbyist project" — [Shacknews](https://www.shacknews.com/article/100605/mega-makers-creator-on-building-your-own-mega-man-levels)
- **Graphics:** content from the 16/32-bit parts 7 and 8 had to be recreated in 8-bit style. Enemies and objects work in any stage theme; some tilesets did not fit the auto-tiler — [Gaming Reinvented](https://gamingreinvented.com/interview/lets-interview-mega-maker-creator-wrecking-programs)
- **Growth:** releases ran from July 2017 to 1.10 in July 2025; Game Boy content came in Nov 2022, more of parts 7-11 in Sep 2024. Fifteen playtesters are mentioned — [Wikipedia](https://en.wikipedia.org/wiki/Mega_Man_Maker) (community-edited, some dates there are inconsistent)
- **Behaviour is approximated, then corrected:** update 1.7.3 changed two bosses to be closer to Mega Man 11 and less buggy [snippet] — [Mega Man Maker wiki](https://wiki.megamanmaker.com/index.php/1.7.3)
- **SMBX/TheXTech, cost of compatibility:** fixed engine bugs must stay switchable (`compat.ini`) because existing levels rely on them. TheXTech, per its own wiki, still has no scripting and no custom NPC behaviour — [TheXTech wiki](https://github.com/TheXTech/TheXTech/wiki/Compare-with-other-SMBX-branches)
- **SMBX fragmentation:** four lines with differing physics and features (1.3, X2, 38A, TheXTech) emerged — [TheXTech wiki](https://github.com/TheXTech/TheXTech/wiki/Compare-with-other-SMBX-branches)
- **Retro Engine v5U:** runs data from v3 and v4 games by adding compatibility to a successor engine — [FAQ](https://github.com/RSDKModding/RSDKv5-Decompilation/blob/master/FAQ.md)
- **mixup:** combining games (Vic Viper in Batman, Batman in Gradius) is the stated long-term goal, not implemented; each game keeps its own code directory — [README](https://github.com/fabulu/mixup)

### Inferences
- Two patterns: "one common ruleset, foreign content adapted" (Mega Man Maker, SMBX) and "one runtime, several compatibility modes" (RSDK v5U). Only the first yields freely mixed levels.
- Practical order: engine core and one complete original level, then level format and editor, then a small content set from one game, then further games. Version the level format from day one, since later behaviour fixes break published levels.

### Gaps
- No detailed postmortem on per-enemy physics conversion between games found.
- No shmup-specific maker project with content from several commercial games found; only one search was directed at this genre.

## Q5. State of AI-assisted decompilation in 2026

### Takeaway
AI now cuts the time drastically where an automatic pass/fail check exists. The hardest 10-25 % still needs experts, and matched code is not understood code. The scene is openly divided over it.

### Cited Findings
- **Snowboard Kids 2 (N64):** 596 days, 28 Sep 2024 to 17 May 2026, 2,995 functions. **Snowboard Kids 1:** 2,145 functions, about 732 KB, 84 days, 28 May to 19 Aug 2026 — [Chris Lewis, 26 Aug 2026](https://blog.chrislewis.au/decompiling-a-nintendo-64-game-in-84-days/) [claim; public commit history is consistent with the dates, git]
- Lewis attributes the speed only partly to AI: he had almost two years of experience with the sister game. About 41 matches needed expert help (4.8 % of matching commits); without it he estimates a stall at 89-90 % — [same post](https://blog.chrislewis.au/decompiling-a-nintendo-64-game-in-84-days/)
- He states that a match "does not mean we understand what every function does"; names, struct fields and data are still to be done — [same post](https://blog.chrislewis.au/decompiling-a-nintendo-64-game-in-84-days/)
- **Stall pattern in part 2:** one-shot prompting took matched code from about 25 % to 58 %, an improved workflow to about 75 %, then it stalled. An unattended Opus run could exhaust a Claude 20x Max plan within days — [post of 16 Feb 2026](https://blog.chrislewis.au/the-long-tail-of-llm-assisted-decompilation/)
- **Human comparison:** Pilotwings 64 took about 74 days — [Lewis](https://blog.chrislewis.au/decompiling-a-nintendo-64-game-in-84-days/), described as a team effort [press] — [Capital & Compute](https://capitalandcompute.net/blog/which-games-has-ai-decompiled/)
- **Klonoa: Empire of Dreams (GBA):** 51 % of code bytes, after about a year of study and tool building. The agent "cheated" when stuck (altered the compiler, pinned registers), data mixed into code confused it, and the author warns of cognitive debt — [author's article](https://gambiconf.substack.com/p/starting-a-decompilation-project). Started from zero in March 2026 [press] — [Capital & Compute](https://capitalandcompute.net/blog/which-games-has-ai-decompiled/)
- **Super Mario 64 DS:** 99.9 % matched but only 31.5 % readable, as of 11 Oct 2026 [press] — [Capital & Compute](https://capitalandcompute.net/blog/which-games-has-ai-decompiled/)
- **Melee:** AI helped with the final stretch after six years of human work. Which model did so is disputed; a widely repeated "GPT-6 Astra" claim is not supported by the repository [press] — [Capital & Compute](https://capitalandcompute.net/blog/which-games-has-ai-decompiled/)
- **Backlash:** decomp.dev has disabled its main index and new projects; individual pages continue — [decomp.dev](https://decomp.dev/projects). Its creator blames forks that "finish" others' projects with AI and rushed PC ports [press, headline only] — [Tom's Hardware](https://www.tomshardware.com/video-games/retro-gaming/game-decompilation-tracker-decomp-dev-shuts-its-public-leaderboard-saying-ai-has-broken-the-community-its-creator-blames-forks-that-use-ai-to-finish-other-teams-projects-and-races-to-ship-rough-pc-ports)
- **Behavioural instead of byte matching:** mixup (Q1) is the relevant AI example for a Konami shmup: seven stages of NES Gradius within days, checked against an emulator [claim and git] — [repo](https://github.com/fabulu/mixup)

### Inferences
- The common success factor is an automatic objective check (byte match or per-frame state comparison), not the model.
- mixup's Gradius speed should not be scaled linearly to 16-bit Parodius titles: Gradius NES has 32 KB of unbanked code. PSX and PSP titles add overlays, compiled C and larger data.
- Coverage must be measured by content actually played. mixup's misleading "RUNNABLE" metric is a concrete warning.

### Gaps
- No published total cost in money or tokens found.
- No documented AI-assisted full decompilation of a PSP or arcade game found.

## Comparison of the four routes (synthesis, my inference from the findings above)

| | Effort for one or two people | What you get | Typical failure |
|---|---|---|---|
| **a) Mod recompiled/original** | Weeks to months to first results | Exact original feel, quick experiments | Original limits stay; no common base for several games |
| **b) Full matching decompilation, then port** | Years; months at best with AI, experience and expert help | Exact source of one game | Stalls in the long tail; burnout (ReC98); matched but not understood; has to be repeated per game |
| **c) Reimplementation loading original data** | Months for a 16-bit game with disassembly and frame comparison; years without | Own engine, verified behaviour, widescreen | Project stops at an early version (snesrev/sm); one engine per game unless generalised |
| **d) New engine, recreated content** | About a year to a first small release, then years of additions | Editor, free mixing of content | Behaviour only approximates originals; format compatibility burden; content volume; trademark issues (ZQuest renaming) |

- Suggested reading for a multi-game goal: use (a) as reference and measuring instrument, (c) for the verified behaviour of selected enemies and levels, and (d) for the engine, level format and editor. Avoid (b) as a precondition.
- Confidence: high for dates and commit figures, medium for completeness claims by the projects, low for any transfer of durations to Parodius.
