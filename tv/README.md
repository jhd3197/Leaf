# Leaf Cut · TV edition

[Choose a route](#choose-a-route) · [Build one film](#build-one-film) · [Update](#updating-an-older-build) · [Plex](#plex) · [Full viewing order](#full-viewing-order) · [Original volumes](../README.md#original-edition)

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

Each Leaf Cut episode plays as a single film. You can build just one. **[The Hidden Leaf](cuts/N01.cut.json)** takes the first five episodes of the first series and runs 1:31:20. If you're ready for the second series, start with **[Homecoming](cuts/S01.cut.json)**.

## Choose a route

**Main story · 47 films · 134 h 55 min.** Play S01E01–S01E14, then S02E01–S02E33. The last film of Season 1 is a 17-minute ending called *The Road Ahead*.

**Full journey · 87 films · 228 h 54 min.** Follow the [playlist order](#full-viewing-order) or the **Full** column in the tables. All 41 specials fit into the story. Skip S01E14 because S00E03, S00E04 and S00E13 already include its scenes. The route draws from all 720 numbered episodes.

**One film.** Pick a row from [Season 1](#season-1), [Season 2](#season-2) or [Specials](#specials). For example, to watch *The Reunion*, import recipe **[S05](cuts/S05.cut.json)** against episodes **45–56** of the second series. File the result as **S02E05** in Leaf Cut.

## Build one film

1. **Add the source files.** Use the table below to pick the series in [FansCut](https://fanscut.com/install/). If you use folders, give each series its own folder under **Settings → All → Sources**.
2. **Save one recipe.** Open the link under **Recipe** and download the raw `.json` file. For S01E01, use [N01.cut.json](cuts/N01.cut.json). The [episode map](episodes.json) is a directory of recipes. The Community listing opens the [original volumes](../README.md#original-edition).
3. **Import it on the source show's page.** Scroll to **Cuts → Open a cut file** and select the JSON. FansCut opens the timeline in the editor. The separate **Cut file** menu handles a different kind of file.
4. **Check the match.** Choose **Build** and confirm that no required episodes are missing. The tables count each series from episode 1. The recipes use aired season and episode numbers, so episode 215 of the second series appears as `S10E19`. Use **Match them to my files** to check timing. Preview any uncertain joins, especially chapter cuts and revised boundaries that lack fingerprints.
5. **Check the estimate and build.** On the Build screen, select **Keep the file**. For the season layout below, clear **Add it to Plex when it’s done** if shown, then select **Start build**. Review the result before placing it in your TV library.

You can also click the film title in the editor to open the cut page. Choose **Sound** if a language choice is available. We checked the edits in English. For a standalone Plex movie, leave **Put it in Plex** on. For a TV episode, turn it off before choosing **Make this movie**.

| Leaf Cut destination | Recipe IDs | Source show in FansCut |
| --- | --- | --- |
| Season 1 and S00E01–S00E13 | N01–N13, NE and A–M | First series · [TVDB 78857](https://thetvdb.com/?tab=series&id=78857) |
| Season 2 and S00E14–S00E41 | S01–S33 and X01–X28 | Second series · [TVDB 79824](https://thetvdb.com/?tab=series&id=79824) |

## Updating an older build

The [34 updated TV recipes](../README.md#tv-update) carry version `0.1.1-draft`. They remove 62 repeated passages, totaling 35 min 23 s. The other 54 films still use `0.1.0-draft`. Those files are current too.

Download the revised recipe for each affected film you want, import it as a new timeline and build from that timeline. An existing timeline keeps its own timings. If you made personal edits, keep your copy and compare it with the [changed scenes](edits.md#replay-edit). Review your new build before replacing a file you watch.

## Plex

The TV edition gives you a naming plan and artwork for one show. Each JSON builds one movie. **Setting up the show and its playlists is a separate step.** For a private review, build outside folders Plex scans. Plex can pick up changes to watched folders on its own.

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

All 88 recipes are drafts. They passed import and timing checks in [FansCut 0.1.23](https://github.com/jhd3197/FansCut/releases/tag/v0.1.23). The longest film is S02E03 at **4:17:30**. The full journey uses each selected source interval once. We reviewed picture and English audio at the 62 revised joins. Other recaps, title cards and repeated shots can still appear.

FansCut can pause its Plex update for a [repeated-scene review](https://github.com/jhd3197/FansCut/blob/main/docs/timelines.md#check-for-repeated-scenes-before-plex). Check both timestamps before deciding whether a repeat belongs in the story.

**Reading the tables.** Lengths are hours, minutes and seconds before encoding. A dagger (†) marks a partial episode or a scene shared across films. The [edit notes](edits.md) explain where those scenes go. Titles, artwork and notes may contain spoilers.

## Season 1

First series · TVDB 78857. For the main story, finish with NE. For the full journey, follow the **Full** column across both seasons and Specials.

| TV slot | Film | Source episodes | Length | Full | Recipe | Cover |
| --- | --- | --- | ---: | ---: | --- | --- |
| S01E01 | The Hidden Leaf | 1–5 | 1:31:20 | 1 | [N01](cuts/N01.cut.json) | [Art](art/N01.jpg) |
| S01E02 | The Land of Waves | 6–19 | 4:04:28 | 2 | [N02](cuts/N02.cut.json) | [Art](art/N02.jpg) |
| S01E03 | The Chunin Exams | 20–26 [†](edits.md) | 1:49:03 | 3 | [N03](cuts/N03.cut.json) | [Art](art/N03.jpg) |
| S01E04 | The Forest of Death | 27–37 | 3:15:39 | 4 | [N04](cuts/N04.cut.json) | [Art](art/N04.jpg) |
| S01E05 | The Preliminary Fights | 38–50 | 3:44:04 | 5 | [N05](cuts/N05.cut.json) | [Art](art/N05.jpg) |
| S01E06 | The Month of Training | 51–59 | 2:46:20 | 6 | [N06](cuts/N06.cut.json) | [Art](art/N06.jpg) |
| S01E07 | The Finals | 60–67 | 2:26:40 | 7 | [N07](cuts/N07.cut.json) | [Art](art/N07.jpg) |
| S01E08 | The Invasion | 68–80 | 3:51:43 | 8 | [N08](cuts/N08.cut.json) | [Art](art/N08.jpg) |
| S01E09 | The Two Visitors | 81–89 | 2:53:57 | 9 | [N09](cuts/N09.cut.json) | [Art](art/N09.jpg) |
| S01E10 | The Fifth Seat | 90–96, 98–100 | 3:12:12 | 10 | [N10](cuts/N10.cut.json) | [Art](art/N10.jpg) |
| S01E11 | A Promise to Keep | 107–117 | 3:29:48 | 13 | [N11](cuts/N11.cut.json) | [Art](art/N11.jpg) |
| S01E12 | The Pursuit | 118–127 | 3:05:55 | 14 | [N12](cuts/N12.cut.json) | [Art](art/N12.jpg) |
| S01E13 | The Final Valley | 128–135 | 2:34:50 | 15 | [N13](cuts/N13.cut.json) | [Art](art/N13.jpg) |
| S01E14 | The Road Ahead | 141–142, 220 [†](edits.md) | 0:16:37 | — | [NE](cuts/NE.cut.json) | [Art](art/NE.jpg) |

[Back to routes](#choose-a-route) · [Specials](#specials)

## Season 2

Second series · TVDB 79824. Source numbers start again at 1. The gaps in the main story lead to the optional [specials](#specials).

| TV slot | Film | Source episodes | Length | Full | Recipe | Cover |
| --- | --- | --- | ---: | ---: | --- | --- |
| S02E01 | Homecoming | 1–8 | 2:26:08 | 27 | [S01](cuts/S01.cut.json) | [Art](art/S01.jpg) |
| S02E02 | The Rescue Mission | 9–18 | 3:04:37 | 28 | [S02](cuts/S02.cut.json) | [Art](art/S02.jpg) |
| S02E03 | The Hundred Puppets | 19–32 | 4:17:30 | 29 | [S03](cuts/S03.cut.json) | [Art](art/S03.jpg) |
| S02E04 | Tenchi Bridge | 33–44 | 3:41:33 | 30 | [S04](cuts/S04.cut.json) | [Art](art/S04.jpg) |
| S02E05 | The Reunion | 45–56 | 3:44:07 | 31 | [S05](cuts/S05.cut.json) | [Art](art/S05.jpg) |
| S02E06 | The Two Kings | 72–82 | 3:27:17 | 34 | [S06](cuts/S06.cut.json) | [Art](art/S06.jpg) |
| S02E07 | Shikamaru’s Plan | 83–89 | 2:10:43 | 35 | [S07](cuts/S07.cut.json) | [Art](art/S07.jpg) |
| S02E08 | The Serpent’s Pupil | 113–120 | 2:34:01 | 38 | [S08](cuts/S08.cut.json) | [Art](art/S08.jpg) |
| S02E09 | The Hunt | 121–126 | 1:53:35 | 39 | [S09](cuts/S09.cut.json) | [Art](art/S09.jpg) |
| S02E10 | The Gallant | 127–133 | 2:14:27 | 40 | [S10](cuts/S10.cut.json) | [Art](art/S10.jpg) |
| S02E11 | The Uchiha Brothers | 134–143 | 3:07:27 | 41 | [S11](cuts/S11.cut.json) | [Art](art/S11.jpg) |
| S02E12 | The Siege of the Leaf | 152–162 | 3:32:43 | 43 | [S12](cuts/S12.cut.json) | [Art](art/S12.jpg) |
| S02E13 | The Two Students | 163–169, 172–175 | 3:26:49 | 44 | [S13](cuts/S13.cut.json) | [Art](art/S13.jpg) |
| S02E14 | The Five Kage Summit | 197–205 | 2:55:41 | 48 | [S14](cuts/S14.cut.json) | [Art](art/S14.jpg) |
| S02E15 | The Weight of a Choice | 206–216 | 3:33:32 | 49 | [S15](cuts/S15.cut.json) | [Art](art/S15.jpg) |
| S02E16 | The Five Nations | 217–222 | 1:57:27 | 50 | [S16](cuts/S16.cut.json) | [Art](art/S16.jpg) |
| S02E17 | The Island | 243–249 | 2:17:04 | 53 | [S17](cuts/S17.cut.json) | [Art](art/S17.jpg) |
| S02E18 | The Last Orders | 250–256 | 2:14:34 | 54 | [S18](cuts/S18.cut.json) | [Art](art/S18.jpg) |
| S02E19 | The First Front | 261–270 | 3:15:22 | 56 | [S19](cuts/S19.cut.json) | [Art](art/S19.jpg) |
| S02E20 | Two Suns | 272–278, 282–283 | 2:56:02 | 58 | [S20](cuts/S20.cut.json) | [Art](art/S20.jpg) |
| S02E21 | The Reanimated Kage | 296–302 | 2:16:48 | 61 | [S21](cuts/S21.cut.json) | [Art](art/S21.jpg) |
| S02E22 | The Masked Man | 321, 323–330 [†](edits.md) | 2:35:37 | 64 | [S22](cuts/S22.cut.json) | [Art](art/S22.jpg) |
| S02E23 | Brothers in Arms | 322–323, 331–340 [†](edits.md) | 3:52:00 | 65 | [S23](cuts/S23.cut.json) | [Art](art/S23.jpg) |
| S02E24 | Behind the Mask | 341–348 | 2:36:37 | 66 | [S24](cuts/S24.cut.json) | [Art](art/S24.jpg) |
| S02E25 | The Founders | 362–370 | 2:56:00 | 68 | [S25](cuts/S25.cut.json) | [Art](art/S25.jpg) |
| S02E26 | Team Seven | 371–375, 416–417 [†](edits.md) | 2:11:01 | 69 | [S26](cuts/S26.cut.json) | [Art](art/S26.jpg) |
| S02E27 | The Ten-Tails | 378–388 | 3:31:43 | 71 | [S27](cuts/S27.cut.json) | [Art](art/S27.jpg) |
| S02E28 | The Eighth Gate | 391–393, 414–415, 417–421, 424–426 [†](edits.md) | 3:57:43 | 75 | [S28](cuts/S28.cut.json) | [Art](art/S28.jpg) |
| S02E29 | Itachi’s Story | 451–458 [†](edits.md) | 2:25:13 | 80 | [S29](cuts/S29.cut.json) | [Art](art/S29.jpg) |
| S02E30 | The First Chakra | 458–463, 470–474 [†](edits.md) | 3:26:50 | 81 | [S30](cuts/S30.cut.json) | [Art](art/S30.jpg) |
| S02E31 | The Final Battle | 475–479 | 1:37:34 | 84 | [S31](cuts/S31.cut.json) | [Art](art/S31.jpg) |
| S02E32 | Sunrise and Drifting Clouds | 484–493 | 3:15:28 | 86 | [S32](cuts/S32.cut.json) | [Art](art/S32.jpg) |
| S02E33 | A Perfect Day | 494–500 | 2:18:43 | 87 | [S33](cuts/S33.cut.json) | [Art](art/S33.jpg) |

[Back to routes](#choose-a-route) · [Season 1](#season-1)

## Specials

S00E01–S00E13 use the first series. S00E14–S00E41 use the second. The **Full** column tells you when each film fits.

| TV slot | Film | Source episodes | Length | Full | Recipe | Cover |
| --- | --- | --- | ---: | ---: | --- | --- |
| S00E01 | A Stop at the Springs | 97 | 0:19:29 | 11 | [A](cuts/A.cut.json) | [Art](art/A.jpg) |
| S00E02 | The Shrine Race | 101–106 | 1:56:32 | 12 | [B](cuts/B.cut.json) | [Art](art/B.jpg) |
| S00E03 | The Trail Goes Cold | 136–141 | 1:56:01 | 16 | [C](cuts/C.cut.json) | [Art](art/C.jpg) |
| S00E04 | The Prison Break | 142–151 | 3:14:27 | 17 | [D](cuts/D.cut.json) | [Art](art/D.jpg) |
| S00E05 | The Gold Mine | 152–161 | 3:14:03 | 18 | [E](cuts/E.cut.json) | [Art](art/E.jpg) |
| S00E06 | The White Warrior | 162–167 | 1:56:29 | 19 | [F](cuts/F.cut.json) | [Art](art/F.jpg) |
| S00E07 | Trouble at Sea | 168–177 | 3:15:11 | 20 | [G](cuts/G.cut.json) | [Art](art/G.jpg) |
| S00E08 | The Fallen Star | 178–183 | 1:57:09 | 21 | [H](cuts/H.cut.json) | [Art](art/H.jpg) |
| S00E09 | The Merchant Escort | 184–191 | 2:34:25 | 22 | [I](cuts/I.cut.json) | [Art](art/I.jpg) |
| S00E10 | The Village on Alert | 192–202 | 3:17:56 | 23 | [J](cuts/J.cut.json) | [Art](art/J.jpg) |
| S00E11 | Paint and Ash | 203–208 | 1:54:05 | 24 | [K](cuts/K.cut.json) | [Art](art/K.jpg) |
| S00E12 | The Lost Prisoner | 209–215 | 2:14:36 | 25 | [L](cuts/L.cut.json) | [Art](art/L.jpg) |
| S00E13 | An Old Debt | 216–220 | 1:37:20 | 26 | [M](cuts/M.cut.json) | [Art](art/M.jpg) |
| S00E14 | The Twelve Guardians | 57–63 | 2:09:53 | 32 | [X01](cuts/X01.cut.json) | [Art](art/X01.jpg) |
| S00E15 | The Siege | 64–71 | 2:29:47 | 33 | [X02](cuts/X02.cut.json) | [Art](art/X02.jpg) |
| S00E16 | The Crystal Labyrinth | 90–101 | 3:46:15 | 36 | [X03](cuts/X03.cut.json) | [Art](art/X03.jpg) |
| S00E17 | The Sealing Barrier | 102–112 | 3:30:56 | 37 | [X04](cuts/X04.cut.json) | [Art](art/X04.jpg) |
| S00E18 | The Six-Tails | 144–151 | 2:33:13 | 42 | [X05](cuts/X05.cut.json) | [Art](art/X05.jpg) |
| S00E19 | The Fourth Hokage’s Legacy | 170–171 | 0:39:11 | 45 | [X06](cuts/X06.cut.json) | [Art](art/X06.jpg) |
| S00E20 | Memories of the Leaf | 176–186 | 3:34:40 | 46 | [X07](cuts/X07.cut.json) | [Art](art/X07.jpg) |
| S00E21 | Old Friends | 187–196 | 3:16:12 | 47 | [X08](cuts/X08.cut.json) | [Art](art/X08.jpg) |
| S00E22 | The Long Crossing | 223–231 | 2:56:12 | 51 | [X09](cuts/X09.cut.json) | [Art](art/X09.jpg) |
| S00E23 | The Road to the Island | 232–242 | 3:35:26 | 52 | [X10](cuts/X10.cut.json) | [Art](art/X10.jpg) |
| S00E24 | The Rivals | 257–260 | 1:17:49 | 55 | [X11](cuts/X11.cut.json) | [Art](art/X11.jpg) |
| S00E25 | Road to Sakura | 271 | 0:19:35 | 57 | [X12](cuts/X12.cut.json) | [Art](art/X12.jpg) |
| S00E26 | On the Front Lines | 279–281, 284–289 | 2:55:49 | 59 | [X13](cuts/X13.cut.json) | [Art](art/X13.jpg) |
| S00E27 | Power | 290–295 | 2:04:28 | 60 | [X14](cuts/X14.cut.json) | [Art](art/X14.jpg) |
| S00E28 | Ghosts of the Past | 303–310 | 2:36:42 | 62 | [X15](cuts/X15.cut.json) | [Art](art/X15.jpg) |
| S00E29 | The Other Battlefield | 311–320 | 3:15:48 | 63 | [X16](cuts/X16.cut.json) | [Art](art/X16.jpg) |
| S00E30 | Kakashi in the ANBU | 349–361 | 4:14:24 | 67 | [X17](cuts/X17.cut.json) | [Art](art/X17.jpg) |
| S00E31 | The Mechanical Intruder | 376–377 | 0:39:07 | 70 | [X18](cuts/X18.cut.json) | [Art](art/X18.jpg) |
| S00E32 | The Hyuga Sisters | 389–390 | 0:39:09 | 72 | [X19](cuts/X19.cut.json) | [Art](art/X19.jpg) |
| S00E33 | The New Chunin Exams | 394–403 | 3:15:42 | 73 | [X20](cuts/X20.cut.json) | [Art](art/X20.jpg) |
| S00E34 | The Demon Desert | 404–413 | 3:15:45 | 74 | [X21](cuts/X21.cut.json) | [Art](art/X21.jpg) |
| S00E35 | The Next Rival | 422–423 | 0:39:15 | 76 | [X22](cuts/X22.cut.json) | [Art](art/X22.jpg) |
| S00E36 | Other Lives | 427–431 | 1:37:46 | 77 | [X23](cuts/X23.cut.json) | [Art](art/X23.jpg) |
| S00E37 | Jiraiya’s Scroll I | 432–441 | 3:14:49 | 78 | [X24](cuts/X24.cut.json) | [Art](art/X24.jpg) |
| S00E38 | Jiraiya’s Scroll II | 442–450 | 2:54:59 | 79 | [X25](cuts/X25.cut.json) | [Art](art/X25.jpg) |
| S00E39 | The Two Sons | 464–468 | 1:37:26 | 82 | [X26](cuts/X26.cut.json) | [Art](art/X26.jpg) |
| S00E40 | A Special Mission | 469 | 0:19:35 | 83 | [X27](cuts/X27.cut.json) | [Art](art/X27.jpg) |
| S00E41 | Childhood | 480–483 | 1:18:17 | 85 | [X28](cuts/X28.cut.json) | [Art](art/X28.jpg) |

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

**For strict source order**, Special A (S00E01) is episode 97. Pause S01E10 at about **2:13:41**, play S00E01 and return to S01E10. Then go straight to S00E02. The playlist above keeps S01E10 uninterrupted.

[Back to the film list](#season-1) · [Episode map](episodes.json) · [Artwork](art) · [Report an issue](../README.md#tell-me-what-needs-work)
