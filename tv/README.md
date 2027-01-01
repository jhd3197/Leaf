# Leaf Cut · TV edition

[Season 1](#season-1) · [Season 2](#season-2) · [Specials](#specials) · [Episode map](episodes.json) · [Original volumes](../README.md#watch-order)

<p>
  <img src="art/N01.jpg" width="24%" alt="Season 1 opens with The Hidden Leaf">
  <img src="art/S01.jpg" width="24%" alt="Season 2 opens with Homecoming">
  <img src="art/specials.jpg" width="24%" alt="Specials">
</p>

Each episode is a separate film. **Start with [The Hidden Leaf](cuts/N01.cut.json).** Its five source episodes make one film of about 91 minutes. The longest film in the two seasons and the specials runs 4 hours 17 minutes.

- **Main story** runs 134 h 55 min. Play Season 1 and Season 2 in order. That includes the short ending NE at the end of Season 1.
- **Full journey** runs 228 h 54 min. Follow the **Full** column across the three tables or use the [full viewing order](#full-viewing-order). The 87 films draw from all 720 numbered episodes. Skip NE because C, D and M include its scenes. For strict episode order, A belongs between 96 and 98 within N10. The whole-film order puts A after N10.
- **Just one film** works too. For example, [The Reunion](cuts/S05.cut.json) only needs episodes 45–56 from the second series. Its poster label S05 identifies the film. Its TV slot is S02E05.

## Build one film

1. Add the original files to [FansCut](https://github.com/jhd3197/FansCut). Use TVDB **78857** for Season 1 and Specials A–M, or **79824** for Season 2 and Specials X01–X28. Each source series starts at 1. The recipe uses aired season and episode numbers.
2. Download the **Recipe** for the film. On the matching source series page, import that JSON file as a timeline. The repository’s main Community link still opens the original long edition.
3. Check that all files match. For example, episode 215 of the second series is S10E19. Choose a sound track. Check the cut points against your release before building. Changed scenes and the chapter cuts have no synchronization fingerprints.
4. Check the size estimate and available space. Build the films you want. For Plex, the **TV slot** names the output, such as `Leaf Cut/Season 01/Leaf Cut - S01E01 - The Hidden Leaf.mkv`. Use `Season 00` for Specials. Both playlists can reference the same files.

The [episode map](episodes.json) lists paths relative to this directory. The fields `main` and `full` give one-based playlist positions. Zero skips that film on the corresponding route. The seconds are edit lengths before encoding. Import individual recipes. The map describes their layout. The [show poster](art/poster.jpg), [background](art/background.jpg) and film covers are AI-assisted illustrations. The main seasons use the covers of their opening films by default. Choose a local still for each episode thumbnail if you prefer.

## Review status

All 88 recipes are drafts. FansCut accepted each timeline. The full route covers every numbered source and uses no overlapping interval from the same source. Every film stays below 4 h 30 min. The [replay edit](edits.md#replay-edit) changes 62 joins in 34 films. The other films keep their previous timings. Check the joins against your source edition.

Season 1 and the first 13 specials use the original scene decisions. The [edit notes](edits.md) list changes made for the shorter edition. The second series uses chapter markers and selected scene breaks. It keeps the material before the opening and the two story sections, the epilogue in 479 and the final credits in 500. Embedded recaps, title cards and repeated shots may remain.

**Spoilers** appear in some titles, covers and edit notes.

## Season 1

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

## Season 2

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

## Specials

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

**TVDB 78857**

N01 → N02 → N03 → N04 → N05 → N06 → N07 → N08 → N09 → N10 → A → B → N11 → N12 → N13 → C → D → E → F → G → H → I → J → K → L → M

**TVDB 79824**

S01 → S02 → S03 → S04 → S05 → X01 → X02 → S06 → S07 → X03 → X04 → S08 → S09 → S10 → S11 → X05 → S12 → S13 → X06 → X07 → X08 → S14 → S15 → S16 → X09 → X10 → S17 → S18 → X11 → S19 → X12 → S20 → X13 → X14 → S21 → X15 → X16 → S22 → S23 → S24 → X17 → S25 → S26 → X18 → S27 → X19 → X20 → X21 → S28 → X22 → X23 → X24 → X25 → S29 → S30 → X26 → X27 → S31 → X28 → S32 → S33
