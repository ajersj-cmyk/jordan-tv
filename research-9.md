# Jordan TV: Research 9 (Pokémon / X-Men vibe + millennial Disney Channel)

Research only, Monday, Nov 30, 2026, America/New_York. The import was **not** edited and nothing was committed or pushed.

Starting point: `/workspace/jordantv/jordan-tv-import-full.json` — **36 stations, 16,274 videos**. I only listed shows that are **not already in the lineup**, or **real upgrades** to a partial set. Counts and URLs below were taken from Internet Archive metadata and mid-file checks this round. I did not invent episode totals or links.

Verification, same as prior rounds: original playable video files only; mid-file HTTP Range (206) on a sample; `ffprobe` for codec and default audio where I could; English as the default / first audio track; real durations from metadata. h264/MP4 preferred. Formats that may not play in WebView/HTML5 (AVI, MPEG-2, MJPEG) or that are picky on some Android boxes (AV1, sometimes HEVC) are flagged, not hidden.

Suggested homes use **existing channels** where they already fit. A new **’90s Action / Anime** channel and a tighter **Disney Channel 2000s** channel are optional if you do not want to keep stuffing Toonami Anime (35), X-Men/TMNT/SuperHeroShows (23), Fox Kids (25), Retro Saturday Morning (36), or Disney Channel 2003-2008 era (10).

---

## Already in the lineup (so they are not “new finds”)

These were checked and are already present, complete or close enough that I would not treat them as a new add:

**Pokémon / heroes / tokusatsu / Toonami already on:** Indigo League (81/82 — the banned EP38 “Electric Soldier Porygon” is missing, which is normal) plus Orange Islands (36/36) on station 24, and movies 1–5 (Mewtwo through Heroes); X-Men TAS (76, as a 152-file 1080p upscale with duplicates); X-Men Evolution 49/52; Spider-Man TAS 65/65; Spider-Man Unlimited 13/13; Batman TAS 85/85; The Batman (2004) 65/65; Batman Beyond 52/52; Static Shock 52/52; Fantastic Four (1994) 26/26; Iron Man (1994) 26/26; Silver Surfer 13; TMNT (2003) only through S01 and the first 15 of S02, plus a lot of promos (upgrade below); MMPR seasons 1–3 (148 files; Alien Rangers is the gap, below); Beetleborgs 88/88; Digimon Adventure + 02 (54+50); Cardcaptors (70) already on Toonami Anime; Gargoyles; Jackie Chan Adventures 95/95; Captain Planet **season 1 only** (26/113 — upgrade below).

**Millennial Disney already on:** Lizzie McGuire 65/65 (plus extras); Even Stevens 65/65 plus *The Even Stevens Movie* (already on station 10); That’s So Raven S01–S02 complete and most of S03 (76 unique, official 100 — S04 not found); The Proud Family 52/52; Kim Possible only ~37 unique episodes of 87 (upgrade below); Recess, Lloyd in Space 39/39, Fillmore! 26/26, Dave the Barbarian 21/21, American Dragon (complete, with some duplicate encodes), Phil of the Future 43/43, The Suite Life of Zack & Cody S01 and S02 through E26 (official S02 is 39 and S03 is missing); Hannah Montana S01–S02 (later seasons not found); Wizards of Waverly Place S01–S02 (S03–S04 not found); Emperor’s New School 52/52; Pepper Ann; Teamo Supremo 38; Book of Pooh and Rolie Polie Olie already large on the Pooh / Preschool stations; Boy Meets World already on Sitcoms. *Kim Possible: A Sitch in Time* is already split across VHS Kids Movies and Disney Channel. Station 20 already has a solid early-DCOM run (Halloweentown through HSM 3, Cadet Kelly, Cheetah Girls 1, Twitches, Wendy Wu, etc.).

Holiday-only strays (one or two Christmas/Halloween episodes) were not counted as “the show is already in.”

---

## A) Pokémon / X-Men vibe — suggested adds

### Pokémon: Indigo League (station 24) — later seasons and movies

| Show | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Pokémon: Advanced (Hoenn, first Advanced season) | **40/40** (AG001–AG040, series nos. 277–316) | 640×480 h264 / English AC3 MKV, ~21.5m | https://archive.org/details/pokemon-advanced-the-complete-collection-4kids-entertainment-english-dub | Mid-file HTTP 206, default audio `eng`. This is the first Advanced season only. I did **not** find a playable English Johto Journeys / League Champions / Master Quest set (one 69-file “Pokemon: Johto” item is Vietnamese). Advanced Challenge / Battle Frontier were not in the items I could verify this round. |
| Pokémon movies 6–20 (optional, low-res) | 28 files in one item, including shorts; movies 1–5 are already on station 24 / 90s Classics | 360p MP4, English-titled, ~20–100m | https://archive.org/details/pokemon-s-07-m-01-destiny-deoxys-2004-360p-re-dvdrip | Goes through *Volcanion* (2016) and *I Choose You* (2017). Soft 360p. Only worth it if you want the later theatrical films and can live with the quality. |

### Toonami Anime (station 35), or a new ’90s Action / Anime channel

| Show | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Digimon Tamers (Saban English) | **51/51** | 720×480 h264 / AAC untagged, ~24m | https://archive.org/details/digimon-tamers-the-complete-collection-saban-entertainment-edited-version | Mid HTTP 206. This is the US Saban dub (same family as the Adventure/02 set you already have). A Singaporean-English set also exists; I would use the Saban item. |
| Dragon Ball Z, item titled “ocean dub Mastered {COMPLETE}” | **276** episode-length files, 001 *The Arrival of Raditz* through 276 *Goku’s Next Journey* | 1280×720 h264 / untagged AAC, ~21m | https://archive.org/details/dragon-ball-z-ocean-dub-mastered-complete | Mid HTTP 206 on **episode 1 and episode 200**. English episode titles, item language `eng`. **Caveat:** the US Ocean/Westwood dub did not originally cover the whole 276-episode run, so later episodes here may be Funimation or a fan sync even though the item is labeled Ocean. I could not confirm the late-series voice cast from tags alone (`und`). The older `dbz-westwood-remaster` item is still incomplete (filenames start at episode 108). |
| Sailor Moon, original English dubs (DIC + Cloverway) | **S01 40/40 + R 42 + S 38 + SuperS 39** (the pre-Viz English run; Stars was not dubbed then) | S01+R also exist as one 82-file MPEG-2 set; separate season items are easier to play | S01: https://archive.org/details/sailor-moon-complete-s01-dic-dub — R: https://archive.org/details/sailor-moon-r-s-01-dic-dub — S: https://archive.org/details/sailor-moon-s-s03_202609 — SuperS: https://archive.org/details/sailor-moon-super-s-s04 — or the 82-file combo: https://archive.org/details/sailor-moon-dic-complete | Mid HTTP 206 on the combo (MPEG-2 / English AC3 — same WebView caveat as The Nanny), on R (mpeg4 / `eng`), S (h264 / `eng`), and SuperS (mpeg4 / untagged AAC). A 203-file “dual audio, Eng sub” 1080p set looks like Japanese audio with subtitles — I would not use that as an English-default set. |
| Medabots, English, S01–S03 (includes *Medabots Spirits*) | **91/91** (26+26+39) | 718×480 HEVC / untagged AAC | https://archive.org/details/medabots-seasons-1-3-english-dub | Mid HTTP 206. US original run is 52; season 3 is Spirits (39). HEVC plays on the TV-box ExoPlayer; WebView may not. |
| Zoids: Chaotic Century | **67/67** | Safer: 480p MP4, English, ~22m. Sharper: 1080p AV1 / English AAC | 480p: https://archive.org/details/zoids-chaotic-century — 1080p: https://archive.org/details/zoids-chaotic-century-s-01e-03 | 1080p mid HTTP 206, audio `eng`, but **AV1** may not play on every Android box. I would prefer the 480p MP4 set for the onn. |
| Zoids: New Century Zero | **26/26** | 1920×1080 HEVC / English AAC | https://archive.org/details/zoids-new-century-zero_HD | Mid HTTP 206, audio `eng`. *Zoids: Fuzors* (26) also exists if you want the follow-up. |
| Gundam Wing (Cartoon Network English dub) | **49/49** | 968×720 h264 / English MP3 (one ident); a 360p English-titled set also exists | https://archive.org/details/20240812_20240812_2223 (CN English) — alt 360p: https://archive.org/details/new-mobile-report-gundam-wing-english-dub | Mid HTTP 206 on both. I would use the CN 720p item. A Latino “HD remaster” and a sub-only item are also on Archive; skip those. |
| Tenchi in Tokyo | **26/26** | 512×384 h264 / untagged AAC, ~23m | https://archive.org/details/tenchi-in-tokyo-episode-7 | Mid HTTP 206. *Tenchi Universe* (Toonami version) exists but the file I Range-checked returned **HTTP 401**, so I am not recommending that ident. *Tenchi Muyo! Ryo-Ohki* Toonami (26 files, 1080p, metadata language English) is a possible OVA add I did not mid-probe this round: https://archive.org/details/tenchi-muyo-ryo-ohki-toonami-semi-remaster |
| Ronin Warriors (English) | **39/39** | 512×384 mpeg4/mp3 AVI, ~22m | https://archive.org/details/RoninWarriorsUSSeries | Mid HTTP 206. AVI — ExoPlayer typically plays this; WebView/HTML5 may not. A 360p MP4 set of the same 39 also exists. |

### X-Men / TMNT / SuperHeroShows (station 23)

| Show | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Justice League (2001) | **46/52** (S01 26/26, S02 20/26) | 480×360 h264 / untagged AAC, ~22m | https://archive.org/details/justice-league-complete-season | Mid HTTP 206, item language `eng`. Missing the last six S02 episodes (the usual gap is *Wild Cards* 1–2, *Comfort and Joy*, and the *Starcrossed* three-parter). No playable **Justice League Unlimited** set turned up. |
| TMNT (2003) **upgrade** | **156 unique SxxExx** across 7 season numbers (26+26+26+26+12+26+14), vs the 41 series episodes you already have (S01 + S02 E01–E15) plus promos | 480p x265 MKV / untagged E-AC-3, ~22m | https://archive.org/details/teenage-mutant-ninja-turtles-2003-complete | Mid HTTP 206. This is the full 2003 run plus Fast Forward and Back to the Sewer / Ninja Tribunal numbering. HEVC — ExoPlayer should play it; WebView may not. The video stream did not show up in a short ffprobe (moov likely at the end of the file), but the Range check and audio stream succeeded. |
| X-Men Evolution (small gap fill only) | You already have **49/52** from the 1080p AI item. Other “complete series” items I opened are also 49 files. | — | S02 17/17 1080p WEBRip: https://archive.org/details/x-men.-evolution.-s-02-1080p.-hmax.-webrip.-dd.-2.0.x-265-edge-2020 — S03 13/13: https://archive.org/details/x-men-evolution-s03-1080p-hmax-webrip-dd.-2.0-x265-edge-2020 | Only worth it if you want the three missing episodes (one each in S01–S03). Not a new show. |

**Superman: The Animated Series** — I found S01 (13), S02 (28), and S03 (10) as 480p AVI packs (51/54; S04’s 3 episodes were not in the items I opened). Mid HTTP 206, but **each file has two untagged MP3 tracks**, and the S01 item’s Archive language field is `por`. I would **not** add this as an English-default set without a listen to confirm which track is first. Link only if you want to review: https://archive.org/details/superman-s-01-e-01-the-last-son-of-krypton-part-i and the matching S02 / S03 items.

### Fox Kids (station 25)

| Show | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| VR Troopers | **92/92** unique episodes (+ 1 short “Cybertron pilot” extra, 93 files) | Mix of AVI and MP4; the mid WEBRip I checked was 832×468 h264 / mp2, ~21m | https://archive.org/details/sabans-vr-troopers | Mid HTTP 206. Item language `eng`. |
| Mighty Morphin Alien Rangers | **10/10** | 720×480 HEVC / English AC3, ~20m | https://archive.org/details/mighty-morphin-alien-rangers | Mid HTTP 206, audio `eng`. This is the MMPR continuation that is not in your S01–S03 Fox Kids run. |
| Mummies Alive! | **42/42** | 1440×1080 h264 / untagged AAC, ~22m | https://archive.org/details/mummies-alive-1x-16-the-face-in-the-mirror | Mid HTTP 206. Several other 42-file encodes exist (720p and 1080p). |

### Retro Saturday Morning (station 36) — Captain Planet upgrade, plus Fox Kids-style action

| Show | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Captain Planet **upgrade** | **113/113** (26+26+13+22+13+13). You already have S01 (26) from `captain-planet-and-the-planeteers-480p`, which actually contains the whole series. | Best: 1080p HEVC / English AAC | https://archive.org/details/captain-planet-s-04-e-15-you-bet-your-planet | Mid HTTP 206, audio `eng`. You could also finish the add from the ident already in the lineup. |
| Biker Mice from Mars (1993) | **65/65** (13+39+13) | 704×480 HEVC / English AAC, ~21m | https://archive.org/details/biker-mice-from-mars_202507 | Mid HTTP 206, audio `eng`. A 2006 revival (28 files) also exists if you want it separately. |
| SWAT Kats | **25/25** official (26 files: episode 18 and 21 split a/b, plus a short *Kat’s Eye News* extra) | 640×480 mpeg4/mp3 AVI | https://archive.org/details/swat-kats-moonsong | Mid HTTP 206. AVI caveat (ExoPlayer yes, WebView maybe not). |
| Street Sharks | **40/40** (13+19+8) | 484×360 h264 / untagged AAC, ~22m | https://archive.org/details/street-sharks_202107 | Mid HTTP 206, item language `eng`. A combo item also bundles *Extreme Dinosaurs* if you want that too. |
| Exosquad | **52/52** (13+39) | 640×480 h264 / untagged AAC, ~22m | https://archive.org/details/exosquad-s-02-e-06-mind-set | Mid HTTP 206, item language `eng`. |
| ReBoot | **47 unique** episode titles (13+10+16+8) in a 63-file pack that also has folder duplicates; official totals are usually given as 48 or 52 | 1920×1080 h264 / English AAC, ~24m | https://archive.org/details/reboot-complete-series | Mid HTTP 206, audio `eng`. S01 looks 3 short and S02 2 short of some official lists. `Reboot-HD` (50 files, also English) is a second option: https://archive.org/details/Reboot-HD |

### Disney-adjacent action already in the “vibe” list

| Show | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| W.I.T.C.H. | **52/52** (S01 + S02, 26+26 files) | 600×480 h264 / English AAC, ~22m | https://archive.org/details/witchseason1and2full | Mid HTTP 206, audio `eng`. This is the Jetix / Toon Disney series, not *The Worst Witch*. Natural home: Toon Disney (14) or Disney Channel. |
| Totally Spies! | **156** episode-length files, item titled “The Complete Series,” ~22m each | 854×480 h264 / English AAC | https://archive.org/details/totally-spies-the-complete-series | Mid HTTP 206, audio `eng`. Filenames are messy, so I could not uniquely parse every season number, but the file count matches a full S01–S06-style run (6×26). A UK TV-rip set of 162 and a Russian-dub set also exist — I would use this English one. |
| Kim Possible **upgrade** | Ident `kim-possible-complete-show` has **85 unique SxxExx** (S01 21, S02 30, S03 12, S04 22) plus extras, 91 files; you currently have about **37 unique episodes** plus *So the Drama* / *Sitch in Time* | 1080p h264 / English AAC on the mid S02 file I checked | https://archive.org/details/kim-possible-complete-show | Mid HTTP 206, audio `eng`. Official series is 87; the two “missing” S03 numbers are likely the *So the Drama* movie you already have. This is the same ident that already holds that movie in the import — the rest of the series on it was never added. |

---

## B) Millennial Disney Channel — suggested adds

### Disney Channel 2003-2008 era (station 10), or a new Disney Channel 2000s channel

| Show | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| So Weird | **65/65** (13+26+26) | 640×480 HEVC / **English first**, then Spanish, French, Portuguese AAC | https://archive.org/details/SoWeird | Mid HTTP 206. English is the default track. |
| Smart Guy | **50 episode-length files / 51 official** (unique SxxExx still a little messy; S01 is at least one short) | 480×360 h264 / English AAC, ~22m | https://archive.org/details/SmartGuySeason3Episode18Crushed | Mid HTTP 206, audio `eng`. Same leftover set as research-7. Sitcoms or Disney Channel both work. |
| The Replacements | **52** files, item titled complete series | 720×480 h264 / untagged AAC, ~22m | https://archive.org/details/the-replacements-complete-series-2006_202607 | Mid HTTP 206. Official is 52. You only have holiday episodes today. |
| Brandy & Mr. Whiskers | **39/39** (21+18) | 640×480 h264 / untagged MP3, ~22m (half-hours with two stories) | https://archive.org/details/BrandyAndMrWhiskers-LivBs | Mid HTTP 206. |
| The Suite Life on Deck | **71 files across 3 items** (S01 21, S02 28, S03 22) | S01 mid-probe: 640×480 h264 / untagged AAC, ~23m | S01: https://archive.org/details/the-suite-life-on-deck-s-1-ep-01-the-suite-life-sets-sail — S02: https://archive.org/details/the.-suite.-life.on.-deck.-s-02-e-20.360p.-once.-upon.a.-suite.-life — S03: https://archive.org/details/the-suite-life-on-deck-s-03-e-16-the-plays-the-thing | S01 mid HTTP 206. Official is commonly 71 (21+28+22). This is a new show for you (you only have a holiday *On Deck* episode). I did **not** find a clean pack of the missing *Zack & Cody* S02 E27–E39 or S03. |
| Cory in the House | **34/34** (S01 21 + S02 13, two items) | 480×480 MP4, English AAC; the mid S01 file probed as **MJPEG** video, ~23m | S01: https://archive.org/details/cory-in-the-house-2007-s-01e-09-bahavian-idol-2007-03-09-480p.-avc.-8bit.-2ch.-aac-rated-tv-ma — S02: https://archive.org/details/cory-in-the-house-2007-s-02e-10-sittin-pretty-2008-07-05-480p.-avc.-8bit.-2ch.-aac-rated-tv-ma | Mid HTTP 206, audio `eng`. MJPEG is unusual and may be picky; worth a trial play on the box before a full add. |

That’s So Raven S04, Hannah Montana S03–S04, Wizards of Waverly Place S03–S04, and a complete *Lilo & Stitch: The Series* were **not** found as playable, mostly complete English sets. The big Disney Channel ident already in the import (`the-suite-life-of-zack-cody-s-01-e-09-band-in-boston`) does not hold those later seasons either — I compared its 453 files to what is already imported.

### Playhouse / Preschool (station 37) or PBS-adjacent kids

| Show | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Bear in the Big Blue House | **106 unique** episode numbers in a 108-file English set (S01 23, S02 35, S03 24, S04 24, with a few gaps). Official is commonly 118. | 640×480 h264 / English AAC, ~24m | https://archive.org/details/s-02.-e-02-raiders-of-the-lost-cheese | Mid HTTP 206, audio `eng`. A 117-file Polish-titled set also exists; I would use this English one. |
| PB&J Otter | **65/65** (13+26+26) | 640×480 h264 / untagged AAC, ~24m | https://archive.org/details/pb-j-otter-complete-series | Mid HTTP 206. Another 67-file encode exists if this one ever disappears. |
| JoJo’s Circus | **59** files labeled complete series (S01 26, S02 26, S03 7). Official lists are often 63–73 depending on whether 11-minute segments are counted separately. | 640×480 h264 / untagged E-AC-3, ~24m | https://archive.org/details/jojos-circus | Mid HTTP 206. Mostly complete; S03 looks short. |
| Higglytown Heroes | **61** files (40 unique SxxExx; 18 are sub-10-minute segments). Official is commonly 65. | 640×480 h264 / English AAC | https://archive.org/details/higglytown-heroes_202506 | Mid HTTP 206, audio `eng`. |
| Out of the Box | **79/79 unique** (S01 21, S02 32, S03 26). Official is often listed around 86, so this may be a few short. | 640×480 h264 / English AAC, ~23m | https://archive.org/details/s-01.-e-06-out-of-the-box-high-fliers | Mid HTTP 206, audio `eng`. |

### Disney Channel Original Movies (station 20) — not already on that channel

These seven are already sitting in the collection ident you used for the early DCOMs, but they were never added to station 20:

| Title | Year | Format (probed where noted) | Link |
|---|---|---|---|
| A Ring of Endless Light | 2002 | MP4, in the existing collection | https://archive.org/details/disney-channel-original-movies |
| Get a Clue | 2002 | Mid HTTP 206; **MJPEG** 720×405 / untagged AAC | same ident, file `Get a Clue (2002).mp4` |
| Gotta Kick It Up! | 2002 | Mid HTTP 206; MJPEG 720×405 / untagged AAC | same ident |
| Right on Track | 2003 | MP4, in the collection (not mid-probed separately) | same ident |
| The Jennie Project | 2001 | MP4, in the collection | same ident |
| The Scream Team | 2002 | **WebM** in the collection — try it on the box before relying on it | same ident |
| Tru Confessions | 2002 | Mid HTTP 206; MJPEG 720×405 / untagged AAC | same ident |

Plus two stand-alone items that are not in station 20:

| Title | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Life-Size (2000) | 1 feature | MPEG-2 720×576 / **English AC3 first**, then French and Spanish | https://archive.org/details/disney-lifesize | Mid HTTP 206. Same WebView caveat as other MPEG-2. |
| Full-Court Miracle (2003) | 1 feature | 1920×1080 h264 / untagged AAC | https://archive.org/details/full-court-miracle_2003 | Mid HTTP 206. |

MJPEG and WebM may be picky on the box; Life-Size is MPEG-2.

---

## What I could not find (playable, mostly complete, English-default)

- **Pokémon Johto** (Journeys / League Champions / Master Quest) in English. The large “Pokemon: Johto” item is Vietnamese. Advanced Challenge / Battle Frontier English packs were not verified this round.
- **Justice League Unlimited** as a playable series pack.
- **Superman: The Animated Series** as a trustworthy English-default set (dual untagged audio, S01 language tagged Portuguese).
- **Yu-Gi-Oh! Duel Monsters** in English. Still only Season 0 / Toei-era Japanese (and similar) items, same conclusion as research-5.
- **Original 2002 Beyblade** (and V-Force / G-Revolution) as a clean English series. What I found was later **Metal Fusion / Masters / Fury**, often low-res YouTube-style rips, not the 2002 show.
- **Monster Rancher** as its own English series (only scraps inside Fox Kids blocks / mixed tapes).
- **TMNT (1987)** as a complete English set. I found some later-season 1080p upscale chunks (S03 part 2, S05, S09–S10) and a lot of non-English dubs, not a start-to-finish English run.
- **Zoog Disney** as a show (only commercial/block tapes).
- **Bug Juice** (1998 Disney Channel). The complete item I opened is the **2018** revival *Bug Juice: My Adventures at Camp*.
- **That’s So Raven S04**, **Hannah Montana S03–S04**, **Wizards of Waverly Place S03–S04**, and a complete **Lilo & Stitch: The Series** (only incomplete S01 rips beyond what you already have).
- **Missing Suite Life of Zack & Cody** S02 E27–E39 and S03 as a clean pack.
- These DCOMs, as playable standalone features (not clips, openings, or the wrong show): *Jump In!*, *Twitches Too*, *The Cheetah Girls 2*, *The Cheetah Girls: One World*, *Pixel Perfect* (the 160-file “Pixel Perfect - Complete Series” item is a different show), *Stuck in the Suburbs*, *Tiger Cruise*, *Go Figure*, *The Lizzie McGuire Movie*, *The Proud Family Movie*, *Camp Rock*, *Minutemen*, *Motocrossed*, *Princess Protection Program*, *Wizards of Waverly Place: The Movie*, *Johnny Kapahala: Back on Board*, *Eddie’s Million Dollar Cook-Off*, *Now You See It*, *Buffalo Dreams*, *Going to the Mat*, *The Poof Point*, *Model Behavior*. *The Even Stevens Movie* and *A Sitch in Time* are already in the import.
- **Spawn** was left out on purpose (not kid-friendly).

---

## If you want a short “add these first” list

The strongest vibe matches that are complete (or very close), English, and already Range-checked:

1. Digimon Tamers 51, Pokémon Advanced 40, Gundam Wing 49, Sailor Moon DIC+Cloverway, Medabots 91, Zoids Chaotic Century + New Century  
2. TMNT 2003 completion, VR Troopers 92, Alien Rangers 10, Mummies Alive 42, Captain Planet 113, Justice League 46/52 (gap noted)  
3. Biker Mice 65, SWAT Kats 25, Street Sharks 40, Exosquad 52, ReBoot ~47, W.I.T.C.H. 52, Totally Spies 156, Kim Possible completion  
4. So Weird 65, Smart Guy ~50, The Replacements 52, Brandy 39, Suite Life on Deck 71, Cory in the House 34 (trial play first)  
5. Bear in the Big Blue House ~106, PB&J Otter 65, JoJo’s Circus 59, Higglytown Heroes 61, Out of the Box 79  
6. The seven leftover DCOMs in your existing collection, plus *Life-Size* and *Full-Court Miracle*

Dragon Ball Z is a big one if you want it, with the Ocean-label caveat above.

Say which of these you want added and I will implement only those, with the usual backup / checks / PR on a new branch.
