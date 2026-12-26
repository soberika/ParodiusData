# Parodius shooters: releases, hardware, best study versions, public reverse engineering

State: 26 December 2026. Scope: scrolling shooters only. **Excluded:** Paro Wars (PlayStation, 1997, strategy spin-off) and the pachinko machines. No ROM download sites were used or linked.
Reliability marks: **[primary]** = source code or repository read directly; **[secondary]** = Wikipedia, Hardcore Gaming 101 (HG101) etc., read through a page summariser; **[snippet]** = seen only in search results, page itself not read. README claims were not independently tested.

## 1. Which shooters exist, on which platforms, and how do the versions differ?

### Takeaway
There are five original shooters (1988, 1990, 1994, 1995, 1996), plus the Deluxe Pack (Da! + Gokujou) and Parodius Portable (all five). Parodius Da! has by far the most ports, and those differ in stages; the later games differ mainly in extra stages, characters and modes.

### Cited Findings

**Catalogue**

| Game | Original | Other versions |
|---|---|---|
| Parodius: Tako wa Chikyuu o Sukuu | MSX, 28 Apr 1988 | PS and Saturn (Konami Antiques MSX Collection), PSP 2007 |
| Parodius Da! | Arcade, 1990 | Famicom/NES, Game Boy, X68000, PC Engine, SFC/SNES, PS, Saturn, Japanese mobile phones, PSP |
| Gokujou Parodius / Fantastic Journey | Arcade, 1994 | SFC, PS, Saturn, PSP |
| Jikkyou Oshaberi Parodius | Super Famicom, 15 Dec 1995 (no arcade version) | Saturn and PS ("Forever with me"), PSP |
| Sexy Parodius | Arcade, 1996 | PS, Saturn, PSP |

- Series list, Paro Wars as "spin-off strategy game", pachinko list, no release in the Americas — [Wikipedia: Parodius](https://en.wikipedia.org/wiki/Parodius)

**Parodius (MSX, 1988)**
- Cartridge RC-759, 128 KB MegaROM with Konami SCC mapper; **nine stages, three of them secret**; five characters [primary] — [antxiko/Parodius-disassembly](https://github.com/antxiko/Parodius-disassembly)
- Konami Antiques Vol. 3 (PS) and Ultra Pack (Saturn) contain the emulated ROM without changes. The PSP version has smoother scrolling, slightly enhanced graphics and music, and an optional 320- instead of 256-pixel playfield — [HG101](http://www.hardcoregaming101.net/parodius/)

**Parodius Da! (1990)**
- Dates: arcade Feb 1990 (JP); Famicom 30 Nov 1990 (EU 1992); Game Boy 5 Apr 1991 (EU 1992); X68000 19 Apr 1991; PC Engine 21 Feb 1992; SFC 3 Jul 1992 (EU 1992); PS 3 Dec 1994 (EU 1996); Saturn 19 May 1995 (EU 1996); mobile 2003/2004; PSP 25 Jan 2007 — [Wikipedia](https://en.wikipedia.org/wiki/Parodius_(1990_video_game))
- The arcade game has ten stages according to — [HG101](https://www.hardcoregaming101.net/parodius-da/)
- Port differences, from [HG101](https://www.hardcoregaming101.net/parodius-da/) unless marked W = [Wikipedia](https://en.wikipedia.org/wiki/Parodius_(1990_video_game)):

| Version | Difference from arcade |
|---|---|
| Super Famicom | Nearly identical, some slowdown; adds a bathhouse stage and "Omake" stage ("Lollipop" in Europe); dancer's hip sway removed |
| X68000 | Almost exact; music adapted for MIDI; opaque black status bar |
| PC Engine | Moai battleship and ice cavern missing (W: arcade stages 5 and 8); vertical scrolling to fit the playfield; flicker; adds an intro, a score attack mode (HG101) and a "SPECIAL" stage (W) |
| Famicom/NES | Japanese mountain, pachinko and cloud stages missing, graveyard shortened; adds a carnival stage, two bosses, bonus stages |
| Game Boy | Ice cavern, pink clouds, graveyard missing; adds a crystal cavern and hidden bonus zone; stage select |
| PS / Saturn (Deluxe Pack) | Very close to arcade, easier settings available. PS has a hidden extra stage; Saturn has extra background layers in places and less slowdown |
| Mobile (2003) | Arcade stages 3, 4, 7, 8, 9 missing (W) |
| PSP | Arcade port without the extra stage; stage 4 music replaced |

- **Conflict, Game Boy:** Wikipedia says it contains arcade stages 1–6 and 10 plus others (eight stages); HG101 says ice cavern, clouds and graveyard are missing.
- **Conflict, hidden stage:** Sega-16 says both games in the Saturn pack have a hidden extra stage [snippet] — [Sega-16](https://www.sega-16.com/?p=32338); HG101 mentions one for Da! only on PlayStation.

**Gokujou Parodius (1994)**
- Arcade Apr 1994; SFC 25 Nov 1994; PS 1994 and Saturn 1995 in the Deluxe Pack (JP and EU). Seven stages — [Wikipedia](https://en.wikipedia.org/wiki/Gokujo_Parodius)
- Additional Moai battleship stage (appears by a score formula, at the latest after stage 6) and a Special Stage; the page also documents the rank formula (total capped at 47) — [Shmups Wiki](https://shmups.wiki/library/Gokujou_Parodius)
- SFC: adds Goemon, Kid Dracula, Upa and their partners; loses simultaneous two-player play; changes some weapons; more slowdown — [HG101](https://www.hardcoregaming101.net/gokujou-parodius/), [Wikipedia](https://en.wikipedia.org/wiki/Gokujo_Parodius)
- Arcade picture is 288 pixels wide. PS shows side bars and has some loading, slowdown and glitches; Saturn and PSP can stretch the picture; PSP replaces some boss music — [HG101](https://www.hardcoregaming101.net/gokujou-parodius/)

**Jikkyou Oshaberi Parodius (1995)**
- SFC 15 Dec 1995 (SA-1 chip); Saturn 13 Dec 1996; PS 20 Dec 1996; PSP 25 Jan 2007, based on the PS version without multiplayer — [Wikipedia](https://en.wikipedia.org/wiki/Jikkyou_Oshaberi_Parodius)
- SFC: eight stages, 16 characters, second loop [primary] — [parodius-recomp README](https://github.com/parodius-project/parodius-recomp)
- Saturn/PS add simultaneous two-player play, rearranged music, a second announcer and more fairies. PS: "Accident" mode with polygon stages, new Omake modes (block stage, race track), altered mid-bosses. Saturn: "Extra" mode with changed enemy formations, 320×240 instead of 256×240, Puzzle Dama bosses — [HG101](https://www.hardcoregaming101.net/jikkyou-oshaberi-parodius/)

**Sexy Parodius (1996)**
- Arcade March 1996; PS and Saturn 1 Nov 1996. Home versions: Special Stage selectable after full completion, unlimited continues. PSP contains the PS version, without co-op and with some music replaced — [Wikipedia](https://en.wikipedia.org/wiki/Sexy_Parodius)
- Nine stages, seven per run; meeting or missing a stage goal selects the A or B route; epilogue after all goals — [HG101](https://www.hardcoregaming101.net/sexy-parodius/)

**Compilations**
- Gokujou Parodius Da! Deluxe Pack (EU title "Parodius"): Da! + Gokujou, PS and Saturn. Parodius Portable (PSP, 2007): all games except Paro Wars — [Wikipedia](https://en.wikipedia.org/wiki/Parodius)

### Inferences
- No single version holds all content of a title. For Da!, the arcade stages plus the SFC additions (bathhouse, Omake) and the PS hidden stage come closest to a full set.
- Parodius Portable is the only official package with all five shooters, but it has replaced music and lacks some extras.

### Gaps
- No reliable stage-by-stage comparison of Sexy Parodius arcade vs. PS vs. Saturn found.
- Shmups forum threads on PS/Saturn Deluxe Pack differences and on Parodius Portable exist but returned HTTP 403; Sega Retro was blocked too.
- Whether the MSX title on PSP is a remake or an enhanced port is described inconsistently.

## 2. Arcade hardware and MAME status

### Takeaway
Parodius Da! runs on an 8-bit Konami custom CPU board and is emulated in MAME without a defect flag. Gokujou and Sexy Parodius run on Konami System GX (68EC020), are playable in MAME, but carry imperfect-graphics flags. Jikkyou Oshaberi Parodius has no arcade version.

### Cited Findings

| | Parodius Da! (GX955) | Gokujou / Fantastic Journey (GX321) | Sexy Parodius (GX533) |
|---|---|---|---|
| Main CPU | Konami custom CPU, 24 MHz crystal / 2; source notes "053248" | MC68EC020, 24 MHz | same |
| Sound CPU | Z80, 3.58 MHz | 68000, 8 MHz | same |
| Sound | YM2151 + K053260 | 2× K054539 + TMS57002 DSP | same |
| Tilemaps | K052109 | K056832 (with K054156) | same, with alpha tile callback |
| Sprites | K053245/K053244 | K055673 | same |
| Priority / mixing | K053251 | K055555, K054338 | same |
| Protection | none listed | K056734 "ESC" | K056734 "ESC" |
| Colours | 2048 palette entries | 8192 | 8192 |
| MAME sets | parodius, parodiuse, parodiusj, parodiusa | fantjour, fantjoura, gokuparo | sexyparo, sexyparoa, sexyparoebl (bootleg) |
| MAME flags | save states supported, no defect flag | IMPERFECT_GRAPHICS | IMPERFECT_GRAPHICS + IMPERFECT_SOUND; bootleg also NOT_WORKING |

- Da!: visible picture 288×224 — [MAME parodius.cpp](https://github.com/mamedev/mame/blob/master/src/mame/konami/parodius.cpp) [primary]
- System GX data, flags and the ESC description — [MAME konamigx.cpp](https://github.com/mamedev/mame/blob/master/src/mame/konami/konamigx.cpp) [primary]
- The ESC chip boots from code in the game ROM, then runs encrypted programs the game uploads; these build the sprite list, copy blocks to sprite RAM or compute table pointers. MAME executes it with a per-title key — [MAME konamigx.cpp](https://github.com/mamedev/mame/blob/master/src/mame/konami/konamigx.cpp) [primary]
- An FPGA core for System GX Type 2 (GPL-3.0, Oct 2026) reports all five regular Gokujou/Sexy sets running on real MiSTer hardware — [Arcade-KonamiGX_MiSTer](https://github.com/yaguboo/Arcade-KonamiGX_MiSTer) [primary, author's claim]
- **Conflict:** that core's table lists Gokujou/Fantastic Journey as having no ESC; MAME lists and configures one for them.
- Related: Gradius III arcade uses two 68000 at 10 MHz, a Z80, K052109 tiles, K051960 sprites — [MAME gradius3.cpp](https://github.com/mamedev/mame/blob/master/src/mame/konami/gradius3.cpp) [primary]

### Inferences
- On the GX games, part of the sprite and pointer logic sits in ESC programs. Analysing only the 68020 code would therefore leave holes.
- MAME's K052109, K053245, K053251 and GX chip devices double as the best public documentation of the graphics formats.

### Gaps
- MAME does not state which visible defects cause the "imperfect graphics" flags for these titles.

## 3. Best version of each title for study

### Takeaway
The MSX original is the best starting point because it is already fully documented. For the rest: SFC for Da! and Jikkyou, SFC or PlayStation for Gokujou, PlayStation for Sexy; use the arcade versions as the visual and gameplay reference.

### Cited Findings
- MSX Parodius: 100% of the binary assigned, byte-exact rebuild — [antxiko/Parodius-disassembly](https://github.com/antxiko/Parodius-disassembly)
- SFC Da! is described as about as close to arcade as possible, with two additional stages — [HG101](https://www.hardcoregaming101.net/parodius-da/); it is LoROM without coprocessor — [parodius-da-recomp](https://github.com/parodius-project/parodius-da-recomp)
- SFC Jikkyou is the original version; 3 MB ROM, 8 KB battery RAM, SA-1 as second 65816 CPU — [parodius-recomp notes](https://github.com/parodius-project/parodius-recomp/blob/HEAD/docs/NOTES.md)
- Sexy Parodius on PS already boots as a static recompilation — [SexyParoRecomp](https://github.com/NJH-1001/SexyParoRecomp)

### Inferences (recommendations; the CPU judgements are general technical knowledge, not sourced)

| Title | Study version | Reason | Reference |
|---|---|---|---|
| Parodius 1988 | MSX | Original, Z80, 128 KB, complete public listing | none needed |
| Parodius Da! | SFC | Near-arcade, extra stages, no coprocessor, 65816 tools available | Arcade; X68000 as an alternative if 68000 code is preferred |
| Gokujou | SFC for data formats and extra characters; PS for closeness to arcade | Avoids ESC. PS: MIPS suits Ghidra-type decompilers | Arcade (original content, but ESC) |
| Jikkyou | SFC | Original, playable recompilation and notes exist; difficulty is the two-CPU design | PS for additional modes |
| Sexy | PS | MIPS, no ESC, extra options | Arcade |

- PSP is useful for comparison (all five games in one product), but is a derived version.

### Gaps
- No published comparison of the PS and arcade program code was found, so whether the PS ports share source or data formats with the arcade games is unknown.
- No public technical analysis of the X68000 version found.

## 4. Public disassemblies, recompilations, maps, tools, editors

### Takeaway
2026 changed the picture: a complete MSX Parodius disassembly, a playable Jikkyou SFC recompilation, a Sexy Parodius PS recompilation and a PC Engine graphics toolkit now exist. **No level editor for any Parodius game was found**, and no public description of the level format for the SFC, arcade or PS games.

### Cited Findings

**Parodius itself** (GitHub search for "parodius" on 26 Dec 2026: 30 repositories, all listed ones reviewed by title)

| Project | What it is | State |
|---|---|---|
| [antxiko/Parodius-disassembly](https://github.com/antxiko/Parodius-disassembly) | MSX, commented Z80 listing | 100% assigned, 40.1% of instructions commented, 2,385 routines, byte-exact; tools draw all nine stage maps, enemies, bosses from the ROM. [Technical document](https://github.com/antxiko/Parodius-disassembly/blob/HEAD/docs/UNDER-THE-HOOD.md): banks 14/15 hold maps and objects; 12 enemy records of 0x40 bytes at 0xE500; boss at 0xE980 |
| [parodius-project/parodius-recomp](https://github.com/parodius-project/parodius-recomp) | Jikkyou (SFC), native recompilation on snesrecomp | v2.0.0, 3 Dec 2026: playable start to ending, English subtitles, stage select |
| [parodius-project/parodius-da-recomp](https://github.com/parodius-project/parodius-da-recomp) | Da! (SFC) on snesrecomp | Scaffold only, "not yet a working port" |
| [NJH-1001/SexyParoRecomp](https://github.com/NJH-1001/SexyParoRecomp) | Sexy (PS, SLPM-86009) on PSXRecomp | Reaches title and attract-mode gameplay on Windows; expressly no claim of completion |
| [Turboxray/Parodius_tools](https://github.com/Turboxray/Parodius_tools) | Da! (PC Engine) hack kit | Table of 603 compressed graphics streams, bit-exact reimplementation of the decompressor, palette editor |
| [alamone/gokuparo-mod](https://github.com/alamone/gokuparo-mod) | Gokujou arcade patch | Stage skip and maximum rank |

- Technical notes on Jikkyou (SFC): graphics decompressor at 80:EF0C, an LZSS variant with 1 KB window; remote-call scheme between main CPU and SA-1; stage list including a test map (stage 10); slowdown is caused by the main CPU, not the SA-1 — [NOTES.md](https://github.com/parodius-project/parodius-recomp/blob/HEAD/docs/NOTES.md) [primary]
- Sexy Parodius arcade: debug tool code at 0x2990FC (invincibility, power-ups, broken graphics viewer), sprite definition structure, MAME cheats to enable it — [sudden-desu](https://sudden-desu.net/entry/sexy-parodius-debug-tool/)
- TCRF has pages on the NES, SNES, Game Boy and arcade versions. Snippets mention debug menus and test maps in the SNES games, e.g. a test level in Gokujou via code 7E009009 [snippet, not verified] — [TCRF Gokujou SNES](https://tcrf.net/Gokujou_Parodius_(SNES)). See the note under Gaps.

**Maps and sprites**
- VGMaps has a map set for MSX Parodius — [VGMaps MSX](https://www.vgmaps.com/Atlas/MSX/index.htm). No "Parodius" entry on its SNES, NES, Game Boy, Arcade or PlayStation index pages (full page text searched).
- Spriters Resource: a snippet names a "Sexy Parodius (JPN)" sheet — [submitter page](https://www.spriters-resource.com/submitter/Davias/). The site's own search returned HTTP 403, so the full holdings are unknown.

**Related Konami shooters**

| Game | Project |
|---|---|
| Gradius/Nemesis 1, 2, 3 (MSX) | Commented byte-exact disassemblies: [1](https://github.com/antxiko/Nemesis-disassembly), [2](https://github.com/antxiko/Nemesis2-disassembly), [3](https://github.com/antxiko/Nemesis3-disassembly) (256 KB, same SCC mapper type as Parodius) |
| Salamander, TwinBee, Space Manbow (MSX) | Same author: [Salamander](https://github.com/antxiko/Salamander-disassembly), [TwinBee](https://github.com/antxiko/TwinBee-disassembly), [Space Manbow](https://github.com/antxiko/SpaceManbow-disassembly) |
| Gradius 2 (MSX) | [ptro46/Reverse-Gradius-2](https://github.com/ptro46/Reverse-Gradius-2): playable Rust version with extracted maps, enemy positions, collision tables |
| Gradius (NES) | [Fabulu/Mixup](https://github.com/Fabulu/Mixup): hand translation to JavaScript, all seven stages, checked frame by frame |
| Gradius III (SNES) | [GradiusIIIRecomp](https://github.com/Zaxaerith/GradiusIIIRecomp), preview; Vitor Vilela's SA-1 patch required his own disassembly work [snippet] — [author's site](https://vilela.sneslab.net/?p=22) |
| Axelay (SNES) | [joehonko/axelay-native](https://github.com/joehonko/axelay-native): C#/MonoGame port with stage scripts, converts the user's ROM into an asset pack |
| Detana TwinBee Yahho! Deluxe Pack (PS) | [DetanaTwinBeeRecomp](https://github.com/switchmaxfx/DetanaTwinBeeRecomp) (listing seen only) |
| Gradius Gaiden (PS) | [gradius-gaiden-recomp](https://github.com/alexbeavs-ps1-ports/gradius-gaiden-recomp) (listing seen only) |

### Inferences
- axelay-native and Reverse-Gradius-2 are the closest architectural models for an own engine: original data is extracted from the user's copy and played by newly written code.
- Recompilations are not readable source code. They help with running and tracing, but do not document level formats by themselves.
- For an editor, the MSX Parodius map and object format is the only one that is already fully accounted for.
- Most projects are only weeks or months old, and some state AI assistance; check their claims before building on them.

### Gaps
- **Searched for, not found:** a level editor for any Parodius game or for Gradius/Life Force on NES/SNES/MSX; Parodius ROM or RAM maps on Data Crystal; a public Gradius III SNES disassembly listing; public disassemblies of Da! (any platform), Gokujou, or the arcade games; anything on the PSP version's internals. Searches covered web search and GitHub repository names/descriptions, not GitHub code search or other hosts, so absence is not proof.
- **TCRF content could not be read.** Two fetched pages (Jikkyou, Gokujou SNES) returned text directed at AI agents (create a file, send money, print messages, shut down) instead of the article. None of it was followed. A person should read these pages in a normal browser.
- Romhacking.net itself was not opened; statements about it rest on web search only.
