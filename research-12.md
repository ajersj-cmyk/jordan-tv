# Jordan TV: Research 12 (movies like Jordan's picks — not added)

Research only. Nothing in this file was added to the import, and no new channels were created. Jordan's series picks (Johnny Bravo, Codename: Kids Next Door, The Wild Thornberrys, Rocket Power, and the Garfield movies) are recorded under “Jordan's picks, to add later” in `research-11.md`. This round answers “what other movies like that are there”: family / kids live-action, live-action/animated-hybrid, and talking-animal features from the 90s and 2000s, in the same neighborhood as Garfield, Scooby-Doo live-action, *The Cat in the Hat*, Inspector Gadget, Dr. Dolittle, Stuart Little, Babe, Beethoven, Air Bud, Marmaduke, Alvin and the Chipmunks, and the Rugrats / Wild Thornberrys / Hey Arnold / SpongeBob movies.

Skipped: anything already in `jordan-tv-import-full.json`, anything already listed in `research-9.md`, `research-10.md`, or `research-11.md`, and titles those rounds already marked unfound (a retry was allowed for user-named titles such as Stuart Little). No ISOs, RARs, or non-English-default copies.

Verification this round: mid-file HTTP 206 plus ffprobe on the feature (39 probes, all mid HTTP 206). English is the default/first audio unless noted. Most recommended files have a single untagged AAC track and an English title — same pattern as earlier rounds. The import is unchanged at 36 stations / 17,211 videos.

Codec flags that matter for the onn box: **HEVC**, **MPEG-2**, **MPEG-4 ASP / AVI**, **VP8 / Vorbis / WebM**, **VP9**, **Opus**, **EAC3**, and **FLAC**. h264 + AAC in MP4/MKV is the safest.

---

## Already in the import (do not re-add)

These came up in the same search and must stay skipped:

- Station 9 (VHS Kids Movies): *Garfield: The Movie* (2004), *Garfield: A Tail of Two Kitties* (2006), *Garfield Gets Real* (2007, two copies), *Garfield's Fun Fest* (2008), *Garfield's Pet Force* (2009); *The Rugrats Movie*, *Rugrats in Paris*, *Rugrats Go Wild*; *The SpongeBob SquarePants Movie* (2004, UK VHS).
- Station 1: *A Garfield Christmas Special* (1987).
- Station 39: *Garfield's Halloween Adventure* (1985); *Pooh's Heffalump Halloween Movie*; animated Scooby (*Zombie Island*, *Witch's Ghost*, *Ghoul School*); Casper sequels (*Meets Wendy*, *A Spirited Beginning*, *A Haunted Christmas*).
- Station 38 (90s Classics): *Scooby-Doo* (2002 live-action), *Air Bud* (1997), *Inspector Gadget* (1999), *George of the Jungle* (1997), *Homeward Bound* (1993). (*Inspector Gadget* and *George of the Jungle* were listed as new in research-11's movie-night shortlist; they are already on 38 and should not be treated as new.)
- Station 17: *The Tigger Movie* (2000), *Piglet's Big Movie* (2003).
- Animated *101 Dalmatians* is already in the import; the 1996 live-action film below is not.

---

## A) Garfield — confirmation

The five live-action/CGI features Jordan asked for are already on station 9 and should not be re-added. Christmas is already on station 1; Halloween is already on station 39.

What was missing, and is now verified, is the complete classic animated-specials pack:

| Title | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Garfield specials (1982–1991) | **12/12** official specials | 640×480 h264 / untagged AAC MP4. Most ~23–24m; *His 9 Lives* ~48m (2896s) | https://archive.org/details/garfield-specials | Mid HTTP 206 on *On the Town*. Files: 1982 *Here Comes Garfield*; 1983 *On the Town*; 1984 *In the Rough*; 1985 *Halloween Adventure*; 1986 *In Paradise*; 1987 *A Garfield Christmas*; 1987 *Goes Hollywood*; 1988 *His 9 Lives*; 1989 *Babes and Bullets*; 1989 *Thanksgiving*; 1990 *Feline Fantasies*; 1991 *Gets a Life*. Sibling ident `garfield-specials_1982-1991` is the same 12. If added later, skip or replace the Christmas (station 1) and Halloween (station 39) copies already in the import. |

No additional complete English Garfield theatrical features were found beyond the five already on station 9.

---

## B) Nickelodeon theatrical movies

The Rugrats trilogy and the 2004 *SpongeBob* movie are already on station 9. *Rugrats Go Wild* is also in the Thornberrys series pack recorded in research-11, but the copy on station 9 should be kept if that series is added later.

| Title | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| The Wild Thornberrys Movie (2002) | Feature, 5121s (~85m official) | 640×272 h264 / untagged AAC MP4 | https://archive.org/details/the-wild-thornberrys-movie_360_202607 | Mid HTTP 206. Not in the series AVI pack. Soft / very letterboxed 360p-class encode. |
| Hey Arnold! The Movie (2002 VHS) | Feature, 5232s (official ~76m; this file is longer, likely VHS previews) | 480×360 h264 / untagged AAC MP4 | https://archive.org/details/fb-vid-4708886546897568925 | Mid HTTP 206. Soft VHS; awkward ident/filename. |
| The SpongeBob Movie: Sponge Out of Water (2015) | Feature, 5554s (~92m official) | 1920×1080 **HEVC / untagged EAC3** MKV | https://archive.org/details/the-spongebob-movie-sponge-out-of-water_202506 | Mid HTTP 206. Later than the 2004 movie already on station 9. **HEVC + EAC3** caveat. *Sponge on the Run* (2020) also exists as a complete file (~91m) but is outside the 90s/2000s window, so it is not recommended here. |

---

## C) Live-action / talking-animal and family comedies

| Title | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Scooby-Doo 2: Monsters Unleashed (2004) | Feature. Prefer 6060s (~101m; official ~93m, a bit long) | 1618×1078 h264 / untagged AAC MP4 | https://archive.org/details/scooby-doo-2-monsters-unleashed_202501 | Mid HTTP 206. Alternate SD copy: https://archive.org/details/scooby-doo-2-monsters-unleashed_202411 (720×480 h264/AAC, 5879s). 2002 *Scooby-Doo* is already on station 38. |
| The Cat in the Hat (2003) | Feature, 4911s (matches official ~82m) | 1280×720 h264 / untagged AAC MP4 | https://archive.org/details/Popcornarchive-theCatInTheHat2003FullMovie | Mid HTTP 206. Same Popcornarchive pattern as *A Cinderella Story* in research-11. Skip any fan-edit ident. |
| Beethoven (1992) | Feature, 5299s (~official 87m) | 720×576 h264 / untagged AAC MP4 | https://archive.org/details/beethoven_202411 | Mid HTTP 206. PAL-framed. VHS sibling `beethoven-1992-vhs` (5292s) also exists. |
| Air Bud: Seventh Inning Fetch (2002) | Feature, 5831s (~97m; official often listed ~93m) | 720×540 h264 / untagged AAC MP4 | https://archive.org/details/air-bud-seventh-inning-fetch | Mid HTTP 206. The 1997 *Air Bud* is already on station 38 — do not re-add `air-bud-official-movie`. |
| Alvin and the Chipmunks live-action pack (2007 / Squeakquel / Chipwrecked) | 3 original MP4s, mid-checked 5230s; pack lengths 5314s / 5230s / 5474s (fit the ~87–92m official runtimes) | Mid file 1062×576 h264 / untagged AAC | https://archive.org/details/alvin-and-the-chipmunks-movies | Mid HTTP 206 on `getvid (3).mp4`. Filenames are generic `getvid (2/3/4).mp4` — titles would need cleanup if added, and the (2)/(3)/(4) order is not a confirmed 2007→2009→2011 mapping. |
| Alvin and the Chipmunks Meet the Wolfman (2000) | Feature, 4427s (~74m) | 500×360 h264 / untagged AAC MP4 | https://archive.org/details/alvin-and-the-chipmunks-meet-the-wolfman-2000 | Mid HTTP 206. Soft 360p; awkward filename. |
| Underdog (2007) | Feature, 4919s (~82m vs official ~84m) | 1920×800 h264 / untagged AAC MKV | https://archive.org/details/underdog_202405 | Mid HTTP 206. Filename is just `Underdog.mkv`. |
| Paulie (1998) | Feature, 5484s (~91m official) | 1920×1080 h264 / untagged AAC MP4 | https://archive.org/details/1080-2_202204 | Mid HTTP 206. Awkward ident. A VHS 480p sibling also exists. |
| Mouse Hunt (1997) | Feature, 5852s (~official 98m) | 1280×720 h264 / untagged AAC MP4 | https://archive.org/details/mousehunt1997_202001 | Mid HTTP 206. |
| The Country Bears (2002) | Feature, 5306s (~88m official) | 1920×1040 **HEVC / untagged EAC3** MKV | https://archive.org/details/the-country-bears-2002-1080p | Mid HTTP 206. **HEVC + EAC3** caveat. A VHS h264 copy also exists. |
| Snow Dogs (2002 VHS) | Feature, 6287s (a bit long vs official ~99m; previews likely) | 720×480 h264 / untagged AAC MP4 | https://archive.org/details/snow-dogs-2002-vhs_202601 | Mid HTTP 206. |
| The Shaggy Dog (2006) | Feature, 5916s (matches official ~98m) | 1920×1080 **HEVC** / untagged AAC MP4 | https://archive.org/details/the-shaggy-dog-2006 | Mid HTTP 206. Prefer this named ident over the untitled `shaggy_202108`. **HEVC** caveat. |
| 101 Dalmatians (1996 live-action) | Feature, 6543s (a bit long vs official ~103m; previews likely) | 720×480 h264 / untagged AAC MP4 | https://archive.org/details/disney-s-101-dalmatians-1-1996-live-action-movie | Mid HTTP 206. This is the live-action film, not the animated classic already in the import. *102 Dalmatians* was not found as a playable English feature. |
| Because of Winn-Dixie (2005 VHS) | Feature, 6775s (long vs official ~106m; previews likely) | 640×480 h264 / untagged AAC MP4 | https://archive.org/details/wd_20240531 | Mid HTTP 206. Awkward ident/`wd.mp4` filename. |
| The Flintstones (1994, labeled Extended Cut) | Feature, 5512s (~92m; theatrical ~91m) | 1280×720 h264 / untagged AAC MP4 | https://archive.org/details/the-flintstones-1994_20260222 | Mid HTTP 206. |
| Flipper (1996 VHS) | Feature, 6047s (a bit long vs official ~96m; previews likely) | 720×486 h264 / untagged AAC MP4 | https://archive.org/details/1996-flipper-1996-mca-universal-vhs-480p-h-264 | Mid HTTP 206. |

---

## D) Live-action / animated hybrids

| Title | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Looney Tunes: Back in Action (2003) | Feature file, 5753s (a bit long vs official ~91m) | 704×576 h264 / untagged AAC MP4 | https://archive.org/details/looney-tunes-back-in-action-2003 | Mid HTTP 206. Use only the feature `Looney Tunes Back in Action  (2005).mp4` — the item also has extras. Filename year is wrong (the film is 2003). |
| Osmosis Jones (2001) | Feature, 5724s (~official 95m) | 1134×480 h264 / untagged AAC MP4 | https://archive.org/details/osmosis-jones_202407 | Mid HTTP 206. Odd widescreen SD frame. |
| Who Framed Roger Rabbit (1988) | Feature, 6212s (~official 104m) | 1920×1080 h264 / untagged **FLAC** MKV | https://archive.org/details/who.-framed.-roger.-rabbit.-1988.-uncensored.-35mm.-1080p.-remux.-avc.-flac.-2.0-shiza_202409 | Mid HTTP 206. Slightly earlier than the 90s, but it is the millennial live-action/animated hybrid. Flag **FLAC** (ExoPlayer usually plays it). Ident is long / “uncensored 35mm remux.” |

---

## E) 2000s CG animal comedies

| Title | Verified | Quality | Archive link | Notes |
|---|---|---|---|---|
| Ice Age (2002) | Feature, 4869s (matches official ~81m) | 3840×2160 **HEVC** / untagged AAC MKV | https://archive.org/details/ice-age-2002-2160p | Mid HTTP 206. **4K HEVC** caveat — heavy for a TV box, but duration and English-default checks pass. |
| Ice Age: The Meltdown (2006) | Feature, 5436s (~official 91m) | 1920×1024 h264 / untagged AAC MP4 | https://archive.org/details/ice-age-the-meltdown-2006-full-movie-game-of-thrones-1080_202403 | Mid HTTP 206. Filename is noisy; the file itself is a clean 1080p-class h264 encode. |
| Madagascar (2005) | Feature. Prefer the shorter 4818s 480p copy (a bit short vs official ~86m, possible missing credits) | 854×480 h264 / untagged AAC MP4 | https://archive.org/details/madagascar-2005_20240816 | Mid HTTP 206. Alternate: https://archive.org/details/madagascar-2005-vhs is 1280×720 h264/AAC but 6430s (~107m), likely VHS previews or recording padding. |
| Madagascar: Escape 2 Africa (2008) | Feature, 5365s (~official 89m) | 852×480 h264 / untagged AAC MP4 | https://archive.org/details/madagascar.-escape.-2.-africa.-2008.720p.-brrip.x-264.-yify_202506 | Mid HTTP 206. Filename says 720p; the actual frame is 480p-class. |
| Shark Tale (2004) | Feature, 5384s (~official 90m) | 854×480 h264 / untagged AAC MP4 | https://archive.org/details/shark-tale-english-dub | Mid HTTP 206. Item title says “English dub”; the file is one untagged AAC track. |
| Horton Hears a Who! (2008) | Feature, 5171s (~official 86m) | 1920×1036 h264 / untagged AAC MP4 | https://archive.org/details/horton-hears-a-who_202410 | Mid HTTP 206. |
| Open Season pack (2006, 2, 3, and 2015 *Scared Silly*) | Mid-checked *Open Season* 5175s (~official 86m). Pack also has *Open Season 2* 4582s, *Open Season 3* 4475s, and *Scared Silly* 5091s | Mid file 884×480 h264 / untagged AAC MP4 | https://archive.org/details/picsart-25-10-29-16-49-21-779 | Mid HTTP 206 on `1x01 Open Season.mp4`. Awkward ident and “1x0N” filenames. *Scared Silly* (2015) is later than the rest of the pack. |
| Finding Nemo (2003) | Feature, 6060s (matches official ~100m) | 1280×720 h264 / untagged AAC MP4 | https://archive.org/details/Popcornarchive-findingNemo2003_ej7bm | Mid HTTP 206. Sibling `_4t0w5` is the same duration. |
| Pooh's Heffalump Movie (2005 theatrical) | Feature, 4081s (exact official ~68m) | 1600×900 h264 / untagged AAC MP4 | https://archive.org/details/pooh-heffalump-movie-2005-full-movie | Mid HTTP 206. Awkward filename `jhrt9x6cxte7.mp4`. The Halloween Heffalump movie is already on station 39; this is the theatrical feature. |

---

## F) Marginal / not a clean English-default recommend

| Title | What was found | Why it is not a clean recommend |
|---|---|---|
| Dr. Dolittle (1998) | https://archive.org/details/dr-dolittle-full-movie — 640×352 **VP8 / Vorbis WebM**, 4912s (a bit short vs official ~85m), mid HTTP 206, one untagged audio track | Playability is weaker than h264/AAC. Mention only with a strong **VP8 / Vorbis / WebM** caveat. *Dr. Dolittle 2* was ISO / making-of only. |
| Stuart Little (1999) | In https://archive.org/details/stuart-little-1-1999_202208, *Stuart Little 1 (1999).mkv* is 1920×1080 h264, 5091s, mid HTTP 206 | **Two untagged audio tracks** (EAC3 5.1 + AC3 5.1 on a deep probe). Language order is unverified, so this is not safe as English-default. A clean single-audio English *Stuart Little 1* was still not found (research-11 unfound stands for a safe SL1). |
| Stuart Little 2 (2002), collection copy | Same pack, 1920×1080 h264, 4670s, two untagged audio tracks | Same English-default problem. Prefer the YIFY copy below. |
| Stuart Little 2 (2002), YIFY | https://archive.org/details/stuart.-little.-2.2002.-br-rip.-720p.x-264.-yify — 1280×688 h264 / single untagged AAC, 4663s (~official 77m), mid HTTP 206 | Safer than the 1080p collection copy. This is the one to use if SL2 is added later. |
| Stuart Little 3: Call of the Wild (2005) | Same collection pack, 1920×1080 h264 / single untagged AAC, 4523s (~official 75m), mid HTTP 206 | Safer than SL1/SL2 in that pack. Direct-to-video, but a complete English-default feature. |

---

## G) What I could not find (this round)

No playable complete English feature, or the hit was unusable (empty item, ISO, parts only, wrong title, or junk dump):

- *Babe* (1995) and *Babe: Pig in the City* (only part-1 files / messy recordings)
- *Homeward Bound II: Lost in San Francisco* (empty or a ~30-second file)
- *Cats & Dogs* (2001) (no feature; one ident was a 187-file junk dump)
- *Racing Stripes*
- *Marmaduke*
- *Good Boy!* (2003)
- *The Adventures of Rocky and Bullwinkle* (2000)
- *Beverly Hills Chihuahua*
- *Agent Cody Banks*, *Like Mike*, *Dudley Do-Right*, *Mighty Joe Young* (1998), *MVP: Most Valuable Primate*, *Hotel for Dogs*
- *Dr. Dolittle 2* (ISO / making-of only)
- *102 Dalmatians*
- *Stuart Little* (1999) as a single-audio English encode (the 1080p collection copy is dual untagged audio)

Previously unfound research-11 movie titles were not re-listed as new finds (*Space Jam*, *Sky High*, *The Princess Diaries*, *Freaky Friday* 2003, *The Parent Trap* 1998, *Good Burger*, *Spy Kids* 1–3, *Mrs. Doubtfire*, *Home Alone 2*, and the rest of that list).

---

## H) Suggested first movie picks if you only want a short list

Cleanest h264 / single untagged AAC features that fit the theme and are not already in the import:

1. **Garfield specials 12-pack** — the actual remaining Garfield gap.
2. **The Wild Thornberrys Movie** and **Hey Arnold! The Movie** — the missing Nick theatricals (soft encodes).
3. **The Cat in the Hat**, **Beethoven**, **Scooby-Doo 2** (prefer the 1618×1078 copy), **Paulie**, **Mouse Hunt**, **Underdog**, **The Flintstones** (1994), **Horton Hears a Who!**, **Finding Nemo**, **Pooh's Heffalump Movie** (theatrical), **Ice Age: The Meltdown**.
4. With codec caveats: **Sponge Out of Water** (HEVC/EAC3), **The Country Bears** (HEVC/EAC3), **The Shaggy Dog** (2006, HEVC), **Ice Age** (4K HEVC), **Who Framed Roger Rabbit** (FLAC).
5. If you still want Stuart Little: **Stuart Little 2 (YIFY)** and **Stuart Little 3** only — not the dual-audio 1080p SL1/SL2 files.

Do not add any of this until Jordan says to add it. Do not create a new movies channel unless he asks.
