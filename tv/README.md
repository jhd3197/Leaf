# Leaf Cut · TV edition

[Choose a route](#choose-a-route) · [Build one film](#build-one-film) · [Update](#updating-an-older-build) · [Plex](#plex) · [Full viewing order](#full-viewing-order) · [Leaf Cut](../README.md)

<p align="center">
  <a href="#season-1"><img src="art/N01.jpg" width="29%" alt="Season 1 · The Hidden Leaf"></a>
  <a href="#season-2"><img src="art/S01.jpg" width="29%" alt="Season 2 · Homecoming"></a>
  <a href="#specials"><img src="art/specials.jpg" width="29%" alt="Specials · A bowl of ramen at dusk"></a>
</p>

<p align="center">
  <a href="#season-1"><strong>Season 1</strong> · 14 films</a> &nbsp; · &nbsp;
  <a href="#season-2"><strong>Season 2</strong> · 33 films</a> &nbsp; · &nbsp;
  <a href="#specials"><strong>Specials</strong> · 41 films</a>
</p>

Each TV episode is one film. **S01E01 · The Hidden Leaf** covers the first five episodes in 1:32:56 with songs or 1:31:20 in Standard. For the second series, start with **S02E01 · Homecoming**.

## Choose a route

**Main story · 47 films.** Play S01E01–S01E14, then S02E01–S02E33. The last film of Season 1, *The Road Ahead*, closes this route. Allow 136 h 03 min with songs or 133 h 48 min in Standard.

**Full journey · 87 films.** Follow the [playlist order](#full-viewing-order) or the **Full** column below. All 41 specials fit into the story. Skip S01E14 because S00E03, S00E04 and S00E13 already include its scenes. This route uses all 720 source episodes and runs 231 h 54 min with songs or 227 h 38 min in Standard.

**One film.** Pick any title from [Season 1](#season-1), [Season 2](#season-2) or [Specials](#specials). To watch *The Reunion*, search for **S02E05**. You'll need episodes **45–56** of the second series.

## Build one film

1. **Add your episodes** to [FansCut](https://fanscut.com/install/). For plain folders, use **Settings → All → Sources** and give each series its own folder.
2. **Open Community** in FansCut 0.1.24 or newer. Paste `https://github.com/jhd3197/leaf` into search and press Enter. Choose a season or viewing order, or search by title or TV slot.
3. **Choose the credits.** The default, **With songs**, plays one opening and one closing from your own files. An opening can follow a short scene. **Standard** skips most songs and preserves the ones already in the edit. If your episodes omit the credits, try Standard and check the timing.
4. **Select a film.** Check for missing episodes, preview the joins and choose **Sound** if available. We timed the cuts in English. Source episodes use aired numbering, so episode 215 of the second series appears as `S10E19`.
5. **Check the estimate** and choose **Make this movie**. Only the selected film builds. To organize it as a [Plex TV episode](#plex), leave **Put it in Plex as a movie** unchecked and review the result outside the folders Plex scans.

**Older versions and manual imports.** Older Community versions open Volume I. In the tables below, click the runtime under **With songs** or **Standard** and download the raw JSON for that film. Open the matching source show in FansCut and choose **Cuts → Open a cut file**. Use **Match them to my files** to check uncertain joins. For TV, select **Build → Keep the file**, clear **Add it to Plex when it’s done** if shown and choose **Start build**.

| Leaf Cut destination | Recipe IDs | Source show in FansCut |
| --- | --- | --- |
| Season 1 and S00E01–S00E13 | N01–N13, NE and A–M | First series · [TVDB 78857](https://thetvdb.com/?tab=series&id=78857) |
| Season 2 and S00E14–S00E41 | S01–S33 and X01–X28 | Second series · [TVDB 79824](https://thetvdb.com/?tab=series&id=79824) |

## Updating an older build

Check the `version` in your film's recipe. Both song choices share a version number and the same story edits.

| Current version | Films | What changed |
| --- | ---: | --- |
| `0.1.2-draft` | 43 | The [latest revisions](../README.md#tv-update) trim 88 repeated passages. |
| `0.1.1-draft` | 8 | The earlier replay edit is current for S01E09, S00E03, S00E18, S00E24, S00E26, S00E27, S00E38 and S00E39. |
| `0.1.0-draft` | 37 | The other films still use their first TV recipes. |

Rebuild only the films you want to update. Import a fresh copy using the manual steps above to keep any personal edits. Compare it with the [revised timestamps](edits.md#replay-edit) and review the finished file before replacing your copy.

## Plex

The TV edition gives you a naming plan and artwork for one show. Each film builds as a movie. Choose one version per TV slot. **Setting up the show and its playlists is a separate step.** For a private review, build outside folders Plex scans. Plex can pick up changes to watched folders on its own.

Place each approved film under its **TV slot** in a TV Shows library. Keep matching subtitle files beside the video. For example, a library containing three of the films could look like this.

```text
Leaf Cut/
  Season 01/
    Leaf Cut - S01E01 - The Hidden Leaf.mkv
    Leaf Cut - S01E01 - The Hidden Leaf.eng.srt
  Season 02/
    Leaf Cut - S02E05 - The Reunion.mkv
  Season 00/
    Leaf Cut - S00E01 - A Stop at the Springs.mkv
```

Use **Season 00** for Specials. After scanning, check that Plex shows the right season and episode numbers. Set the [show poster](art/poster.jpg), [background](art/background.jpg) and covers for [Season 1](art/N01.jpg), [Season 2](art/S01.jpg) and [Specials](art/specials.jpg). The **Cover** links below open each film's illustration. You can use a still from your own build as the episode thumbnail.

Create **Main Story** and **Full Journey** as playlists referencing the same library items. You only need one copy of each film. The [episode map](episodes.json) gives the positions in `main` and `full`. Count from 1 and leave out a film when its position is 0. Paths in that file start in this `tv/` directory.

## Review status

All 88 films are drafts. S02E03 is the longest at **4:18:27** with songs or **4:15:27** in Standard. Each viewing order uses each selected source interval once.

Both versions passed import, timing and build plan checks. We compared repeated dialogue across all 88 Standard films and checked picture and English audio at the 88 new joins. This was a review of flagged passages. Some recaps, title cards and repeated shots may remain.

We checked the added opening and closing timings against chapters and build plans. Those transitions still need a viewing and listening pass. Your files may have different credits.

Some first-series chapters have no labels. A closing may include a studio logo, especially in S01E07. In S02E31, keep watching after the closing for a final scene.

FansCut 0.1.25 can [check the whole film for repeats](https://github.com/jhd3197/FansCut/blob/main/docs/timelines.md#check-for-repeated-scenes-before-plex) before it requests a Plex update. It compares moving images, the first audio track and repeated phrases in a matching SRT file. Check both marked times before trimming. A later scene can add a reply or show another perspective.

**Reading the tables.** Each linked length opens the corresponding recipe. Times are hours, minutes and seconds before encoding. A dagger (†) marks a partial episode or a scene shared across films. The [edit notes](edits.md) explain where those scenes go. Titles, artwork and notes may contain spoilers.

## Season 1

First series · TVDB 78857. For the main story, finish with NE. For the full journey, follow the **Full** column across both seasons and Specials.

| TV slot | Film | Source episodes | With songs | Standard | Full | ID | Cover |
| --- | --- | --- | ---: | ---: | ---: | --- | --- |
| S01E01 | The Hidden Leaf | 1–5 | [1:32:56](songs/N01.cut.json) | [1:31:20](cuts/N01.cut.json) | 1 | N01 | [Art](art/N01.jpg) |
| S01E02 | The Land of Waves | 6–19 | [4:05:59](songs/N02.cut.json) | [4:04:28](cuts/N02.cut.json) | 2 | N02 | [Art](art/N02.jpg) |
| S01E03 | The Chunin Exams | 20–26 [†](edits.md) | [1:50:33](songs/N03.cut.json) | [1:48:58](cuts/N03.cut.json) | 3 | N03 | [Art](art/N03.jpg) |
| S01E04 | The Forest of Death | 27–37 | [3:18:38](songs/N04.cut.json) | [3:15:32](cuts/N04.cut.json) | 4 | N04 | [Art](art/N04.jpg) |
| S01E05 | The Preliminary Fights | 38–50 | [3:46:46](songs/N05.cut.json) | [3:43:39](cuts/N05.cut.json) | 5 | N05 | [Art](art/N05.jpg) |
| S01E06 | The Month of Training | 51–59 | [2:49:28](songs/N06.cut.json) | [2:46:20](cuts/N06.cut.json) | 6 | N06 | [Art](art/N06.jpg) |
| S01E07 | The Finals | 60–67 | [2:29:56](songs/N07.cut.json) | [2:26:40](cuts/N07.cut.json) | 7 | N07 | [Art](art/N07.jpg) |
| S01E08 | The Invasion | 68–80 | [3:52:49](songs/N08.cut.json) | [3:51:18](cuts/N08.cut.json) | 8 | N08 | [Art](art/N08.jpg) |
| S01E09 | The Two Visitors | 81–89 | [2:57:03](songs/N09.cut.json) | [2:53:57](cuts/N09.cut.json) | 9 | N09 | [Art](art/N09.jpg) |
| S01E10 | The Fifth Seat | 90–96, 98–100 | [3:15:18](songs/N10.cut.json) | [3:12:12](cuts/N10.cut.json) | 10 | N10 | [Art](art/N10.jpg) |
| S01E11 | A Promise to Keep | 107–117 | [3:32:35](songs/N11.cut.json) | [3:29:31](cuts/N11.cut.json) | 13 | N11 | [Art](art/N11.jpg) |
| S01E12 | The Pursuit | 118–127 | [3:08:50](songs/N12.cut.json) | [3:05:46](cuts/N12.cut.json) | 14 | N12 | [Art](art/N12.jpg) |
| S01E13 | The Final Valley | 128–135 | [2:37:37](songs/N13.cut.json) | [2:34:31](cuts/N13.cut.json) | 15 | N13 | [Art](art/N13.jpg) |
| S01E14 | The Road Ahead | 141–142, 220 [†](edits.md) | [0:19:42](songs/NE.cut.json) | [0:16:37](cuts/NE.cut.json) | — | NE | [Art](art/NE.jpg) |

[Back to routes](#choose-a-route) · [Specials](#specials)

## Season 2

Second series · TVDB 79824. Source numbers start again at 1. The gaps in the main story lead to the optional [specials](#specials).

| TV slot | Film | Source episodes | With songs | Standard | Full | ID | Cover |
| --- | --- | --- | ---: | ---: | ---: | --- | --- |
| S02E01 | Homecoming | 1–8 | [2:28:37](songs/S01.cut.json) | [2:25:37](cuts/S01.cut.json) | 27 | S01 | [Art](art/S01.jpg) |
| S02E02 | The Rescue Mission | 9–18 | [3:05:58](songs/S02.cut.json) | [3:02:58](cuts/S02.cut.json) | 28 | S02 | [Art](art/S02.jpg) |
| S02E03 | The Hundred Puppets | 19–32 | [4:18:27](songs/S03.cut.json) | [4:15:27](cuts/S03.cut.json) | 29 | S03 | [Art](art/S03.jpg) |
| S02E04 | Tenchi Bridge | 33–44 | [3:41:53](songs/S04.cut.json) | [3:38:53](cuts/S04.cut.json) | 30 | S04 | [Art](art/S04.jpg) |
| S02E05 | The Reunion | 45–56 | [3:42:56](songs/S05.cut.json) | [3:39:56](cuts/S05.cut.json) | 31 | S05 | [Art](art/S05.jpg) |
| S02E06 | The Two Kings | 72–82 | [3:29:32](songs/S06.cut.json) | [3:26:31](cuts/S06.cut.json) | 34 | S06 | [Art](art/S06.jpg) |
| S02E07 | Shikamaru’s Plan | 83–89 | [2:07:16](songs/S07.cut.json) | [2:04:15](cuts/S07.cut.json) | 35 | S07 | [Art](art/S07.jpg) |
| S02E08 | The Serpent’s Pupil | 113–120 | [2:36:09](songs/S08.cut.json) | [2:33:09](cuts/S08.cut.json) | 38 | S08 | [Art](art/S08.jpg) |
| S02E09 | The Hunt | 121–126 | [1:53:48](songs/S09.cut.json) | [1:50:48](cuts/S09.cut.json) | 39 | S09 | [Art](art/S09.jpg) |
| S02E10 | The Gallant | 127–133 | [2:17:27](songs/S10.cut.json) | [2:14:27](cuts/S10.cut.json) | 40 | S10 | [Art](art/S10.jpg) |
| S02E11 | The Uchiha Brothers | 134–143 | [3:08:24](songs/S11.cut.json) | [3:05:24](cuts/S11.cut.json) | 41 | S11 | [Art](art/S11.jpg) |
| S02E12 | The Siege of the Leaf | 152–162 | [3:34:59](songs/S12.cut.json) | [3:31:59](cuts/S12.cut.json) | 43 | S12 | [Art](art/S12.jpg) |
| S02E13 | The Two Students | 163–169, 172–175 | [3:27:17](songs/S13.cut.json) | [3:24:16](cuts/S13.cut.json) | 44 | S13 | [Art](art/S13.jpg) |
| S02E14 | The Five Kage Summit | 197–205 | [2:57:35](songs/S14.cut.json) | [2:54:36](cuts/S14.cut.json) | 48 | S14 | [Art](art/S14.jpg) |
| S02E15 | The Weight of a Choice | 206–216 | [3:32:35](songs/S15.cut.json) | [3:29:37](cuts/S15.cut.json) | 49 | S15 | [Art](art/S15.jpg) |
| S02E16 | The Five Nations | 217–222 | [2:00:27](songs/S16.cut.json) | [1:57:27](cuts/S16.cut.json) | 50 | S16 | [Art](art/S16.jpg) |
| S02E17 | The Island | 243–249 | [2:19:54](songs/S17.cut.json) | [2:16:54](cuts/S17.cut.json) | 53 | S17 | [Art](art/S17.jpg) |
| S02E18 | The Last Orders | 250–256 | [2:17:33](songs/S18.cut.json) | [2:14:34](cuts/S18.cut.json) | 54 | S18 | [Art](art/S18.jpg) |
| S02E19 | The First Front | 261–270 | [3:15:54](songs/S19.cut.json) | [3:12:55](cuts/S19.cut.json) | 56 | S19 | [Art](art/S19.jpg) |
| S02E20 | Two Suns | 272–278, 282–283 | [2:57:44](songs/S20.cut.json) | [2:54:45](cuts/S20.cut.json) | 58 | S20 | [Art](art/S20.jpg) |
| S02E21 | The Reanimated Kage | 296–302 | [2:19:26](songs/S21.cut.json) | [2:16:27](cuts/S21.cut.json) | 61 | S21 | [Art](art/S21.jpg) |
| S02E22 | The Masked Man | 321, 323–330 [†](edits.md) | [2:34:56](songs/S22.cut.json) | [2:31:56](cuts/S22.cut.json) | 64 | S22 | [Art](art/S22.jpg) |
| S02E23 | Brothers in Arms | 322–323, 331–340 [†](edits.md) | [3:53:34](songs/S23.cut.json) | [3:50:35](cuts/S23.cut.json) | 65 | S23 | [Art](art/S23.jpg) |
| S02E24 | Behind the Mask | 341–348 | [2:39:20](songs/S24.cut.json) | [2:36:21](cuts/S24.cut.json) | 66 | S24 | [Art](art/S24.jpg) |
| S02E25 | The Founders | 362–370 | [2:58:01](songs/S25.cut.json) | [2:55:01](cuts/S25.cut.json) | 68 | S25 | [Art](art/S25.jpg) |
| S02E26 | Team Seven | 371–375, 416–417 [†](edits.md) | [2:10:23](songs/S26.cut.json) | [2:07:23](cuts/S26.cut.json) | 69 | S26 | [Art](art/S26.jpg) |
| S02E27 | The Ten-Tails | 378–388 | [3:32:11](songs/S27.cut.json) | [3:29:12](cuts/S27.cut.json) | 71 | S27 | [Art](art/S27.jpg) |
| S02E28 | The Eighth Gate | 391–393, 414–415, 417–421, 424–426 [†](edits.md) | [3:54:51](songs/S28.cut.json) | [3:51:52](cuts/S28.cut.json) | 75 | S28 | [Art](art/S28.jpg) |
| S02E29 | Itachi’s Story | 451–458 [†](edits.md) | [2:27:42](songs/S29.cut.json) | [2:24:42](cuts/S29.cut.json) | 80 | S29 | [Art](art/S29.jpg) |
| S02E30 | The First Chakra | 458–463, 470–474 [†](edits.md) | [3:21:01](songs/S30.cut.json) | [3:18:00](cuts/S30.cut.json) | 81 | S30 | [Art](art/S30.jpg) |
| S02E31 | The Final Battle | 475–479 | [1:40:33](songs/S31.cut.json) | [1:37:34](cuts/S31.cut.json) | 84 | S31 | [Art](art/S31.jpg) |
| S02E32 | Sunrise and Drifting Clouds | 484–493 | [3:18:07](songs/S32.cut.json) | [3:15:08](cuts/S32.cut.json) | 86 | S32 | [Art](art/S32.jpg) |
| S02E33 | A Perfect Day | 494–500 | [2:20:13](songs/S33.cut.json) | [2:18:43](cuts/S33.cut.json) | 87 | S33 | [Art](art/S33.jpg) |

[Back to routes](#choose-a-route) · [Season 1](#season-1)

## Specials

S00E01–S00E13 use the first series. S00E14–S00E41 use the second. The **Full** column tells you when each film fits.

| TV slot | Film | Source episodes | With songs | Standard | Full | ID | Cover |
| --- | --- | --- | ---: | ---: | ---: | --- | --- |
| S00E01 | A Stop at the Springs | 97 | [0:22:35](songs/A.cut.json) | [0:19:29](cuts/A.cut.json) | 11 | A | [Art](art/A.jpg) |
| S00E02 | The Shrine Race | 101–106 | [1:59:37](songs/B.cut.json) | [1:56:32](cuts/B.cut.json) | 12 | B | [Art](art/B.jpg) |
| S00E03 | The Trail Goes Cold | 136–141 | [1:59:07](songs/C.cut.json) | [1:56:01](cuts/C.cut.json) | 16 | C | [Art](art/C.jpg) |
| S00E04 | The Prison Break | 142–151 | [3:17:32](songs/D.cut.json) | [3:14:27](cuts/D.cut.json) | 17 | D | [Art](art/D.jpg) |
| S00E05 | The Gold Mine | 152–161 | [3:17:09](songs/E.cut.json) | [3:14:03](cuts/E.cut.json) | 18 | E | [Art](art/E.jpg) |
| S00E06 | The White Warrior | 162–167 | [1:59:35](songs/F.cut.json) | [1:56:29](cuts/F.cut.json) | 19 | F | [Art](art/F.jpg) |
| S00E07 | Trouble at Sea | 168–177 | [3:18:17](songs/G.cut.json) | [3:15:11](cuts/G.cut.json) | 20 | G | [Art](art/G.jpg) |
| S00E08 | The Fallen Star | 178–183 | [2:00:15](songs/H.cut.json) | [1:57:09](cuts/H.cut.json) | 21 | H | [Art](art/H.jpg) |
| S00E09 | The Merchant Escort | 184–191 | [2:37:32](songs/I.cut.json) | [2:34:25](cuts/I.cut.json) | 22 | I | [Art](art/I.jpg) |
| S00E10 | The Village on Alert | 192–202 | [3:21:02](songs/J.cut.json) | [3:17:56](cuts/J.cut.json) | 23 | J | [Art](art/J.jpg) |
| S00E11 | Paint and Ash | 203–208 | [1:56:53](songs/K.cut.json) | [1:53:47](cuts/K.cut.json) | 24 | K | [Art](art/K.jpg) |
| S00E12 | The Lost Prisoner | 209–215 | [2:17:42](songs/L.cut.json) | [2:14:36](cuts/L.cut.json) | 25 | L | [Art](art/L.jpg) |
| S00E13 | An Old Debt | 216–220 | [1:40:25](songs/M.cut.json) | [1:37:20](cuts/M.cut.json) | 26 | M | [Art](art/M.jpg) |
| S00E14 | The Twelve Guardians | 57–63 | [2:12:29](songs/X01.cut.json) | [2:09:29](cuts/X01.cut.json) | 32 | X01 | [Art](art/X01.jpg) |
| S00E15 | The Siege | 64–71 | [2:31:42](songs/X02.cut.json) | [2:28:42](cuts/X02.cut.json) | 33 | X02 | [Art](art/X02.jpg) |
| S00E16 | The Crystal Labyrinth | 90–101 | [3:47:40](songs/X03.cut.json) | [3:44:40](cuts/X03.cut.json) | 36 | X03 | [Art](art/X03.jpg) |
| S00E17 | The Sealing Barrier | 102–112 | [3:33:56](songs/X04.cut.json) | [3:30:56](cuts/X04.cut.json) | 37 | X04 | [Art](art/X04.jpg) |
| S00E18 | The Six-Tails | 144–151 | [2:36:13](songs/X05.cut.json) | [2:33:13](cuts/X05.cut.json) | 42 | X05 | [Art](art/X05.jpg) |
| S00E19 | The Fourth Hokage’s Legacy | 170–171 | [0:42:12](songs/X06.cut.json) | [0:39:11](cuts/X06.cut.json) | 45 | X06 | [Art](art/X06.jpg) |
| S00E20 | Memories of the Leaf | 176–186 | [3:37:40](songs/X07.cut.json) | [3:34:40](cuts/X07.cut.json) | 46 | X07 | [Art](art/X07.jpg) |
| S00E21 | Old Friends | 187–196 | [3:19:13](songs/X08.cut.json) | [3:16:12](cuts/X08.cut.json) | 47 | X08 | [Art](art/X08.jpg) |
| S00E22 | The Long Crossing | 223–231 | [2:59:12](songs/X09.cut.json) | [2:56:12](cuts/X09.cut.json) | 51 | X09 | [Art](art/X09.jpg) |
| S00E23 | The Road to the Island | 232–242 | [3:38:25](songs/X10.cut.json) | [3:35:26](cuts/X10.cut.json) | 52 | X10 | [Art](art/X10.jpg) |
| S00E24 | The Rivals | 257–260 | [1:20:49](songs/X11.cut.json) | [1:17:49](cuts/X11.cut.json) | 55 | X11 | [Art](art/X11.jpg) |
| S00E25 | Road to Sakura | 271 | [0:22:35](songs/X12.cut.json) | [0:19:35](cuts/X12.cut.json) | 57 | X12 | [Art](art/X12.jpg) |
| S00E26 | On the Front Lines | 279–281, 284–289 | [2:58:49](songs/X13.cut.json) | [2:55:49](cuts/X13.cut.json) | 59 | X13 | [Art](art/X13.jpg) |
| S00E27 | Power | 290–295 | [2:07:31](songs/X14.cut.json) | [2:04:28](cuts/X14.cut.json) | 60 | X14 | [Art](art/X14.jpg) |
| S00E28 | Ghosts of the Past | 303–310 | [2:39:42](songs/X15.cut.json) | [2:36:42](cuts/X15.cut.json) | 62 | X15 | [Art](art/X15.jpg) |
| S00E29 | The Other Battlefield | 311–320 | [3:18:49](songs/X16.cut.json) | [3:15:48](cuts/X16.cut.json) | 63 | X16 | [Art](art/X16.jpg) |
| S00E30 | Kakashi in the ANBU | 349–361 | [4:16:47](songs/X17.cut.json) | [4:13:49](cuts/X17.cut.json) | 67 | X17 | [Art](art/X17.jpg) |
| S00E31 | The Mechanical Intruder | 376–377 | [0:42:07](songs/X18.cut.json) | [0:39:07](cuts/X18.cut.json) | 70 | X18 | [Art](art/X18.jpg) |
| S00E32 | The Hyuga Sisters | 389–390 | [0:42:09](songs/X19.cut.json) | [0:39:09](cuts/X19.cut.json) | 72 | X19 | [Art](art/X19.jpg) |
| S00E33 | The New Chunin Exams | 394–403 | [3:18:25](songs/X20.cut.json) | [3:15:25](cuts/X20.cut.json) | 73 | X20 | [Art](art/X20.jpg) |
| S00E34 | The Demon Desert | 404–413 | [3:18:24](songs/X21.cut.json) | [3:15:25](cuts/X21.cut.json) | 74 | X21 | [Art](art/X21.jpg) |
| S00E35 | The Next Rival | 422–423 | [0:42:15](songs/X22.cut.json) | [0:39:15](cuts/X22.cut.json) | 76 | X22 | [Art](art/X22.jpg) |
| S00E36 | Other Lives | 427–431 | [1:40:46](songs/X23.cut.json) | [1:37:46](cuts/X23.cut.json) | 77 | X23 | [Art](art/X23.jpg) |
| S00E37 | Jiraiya’s Scroll I | 432–441 | [3:13:19](songs/X24.cut.json) | [3:10:19](cuts/X24.cut.json) | 78 | X24 | [Art](art/X24.jpg) |
| S00E38 | Jiraiya’s Scroll II | 442–450 | [2:57:59](songs/X25.cut.json) | [2:54:59](cuts/X25.cut.json) | 79 | X25 | [Art](art/X25.jpg) |
| S00E39 | The Two Sons | 464–468 | [1:40:26](songs/X26.cut.json) | [1:37:26](cuts/X26.cut.json) | 82 | X26 | [Art](art/X26.jpg) |
| S00E40 | A Special Mission | 469 | [0:22:34](songs/X27.cut.json) | [0:19:35](cuts/X27.cut.json) | 83 | X27 | [Art](art/X27.jpg) |
| S00E41 | Childhood | 480–483 | [1:21:17](songs/X28.cut.json) | [1:18:17](cuts/X28.cut.json) | 85 | X28 | [Art](art/X28.jpg) |

## Full viewing order

Read each row from left to right. Play the season episodes, then the specials beside them, then move down one row. These are **Leaf Cut TV slots**. You can follow this order without opening the titles or posters.

| Playlist positions | Play these films | Then play these specials |
| ---: | --- | --- |
| 1–12 | S01E01–S01E10 | S00E01–S00E02 |
| 13–26 | S01E11–S01E13 | S00E03–S00E13 |
| 27–33 | S02E01–S02E05 | S00E14–S00E15 |
| 34–37 | S02E06–S02E07 | S00E16–S00E17 |
| 38–42 | S02E08–S02E11 | S00E18 |
| 43–47 | S02E12–S02E13 | S00E19–S00E21 |
| 48–52 | S02E14–S02E16 | S00E22–S00E23 |
| 53–55 | S02E17–S02E18 | S00E24 |
| 56–57 | S02E19 | S00E25 |
| 58–60 | S02E20 | S00E26–S00E27 |
| 61–63 | S02E21 | S00E28–S00E29 |
| 64–67 | S02E22–S02E24 | S00E30 |
| 68–70 | S02E25–S02E26 | S00E31 |
| 71–74 | S02E27 | S00E32–S00E34 |
| 75–79 | S02E28 | S00E35–S00E38 |
| 80–83 | S02E29–S02E30 | S00E39–S00E40 |
| 84–85 | S02E31 | S00E41 |
| 86–87 | S02E32–S02E33 | — |

**For strict source order**, Special A (S00E01) is episode 97. Pause S01E10 at about **2:15:12** with songs or **2:13:41** in Standard, play S00E01 and return to S01E10. Then go straight to S00E02. The playlist above keeps S01E10 uninterrupted.

[Back to the film list](#season-1) · [Episode map](episodes.json) · [Artwork](art) · [Report an issue](../README.md#tell-me-what-needs-work)
