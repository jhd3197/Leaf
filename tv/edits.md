# TV edition edit notes

[Film guide](README.md) · [Episode map](episodes.json) · [Revised timestamps](#replay-edit)

**Spoilers ahead.** These notes describe how the TV films use the source episodes. The original long volumes keep their own timings. For a scene code such as `46A`, use the scene guide linked from the [archived volume tables](../ARCHIVE.md#main-volumes).

## First series · TVDB 78857

N01–N13 and specials A–M follow the original scene lists. N03 uses the opening from episode 26 as scene 20B. NE uses selected scenes from 141, 142 and 220 to close the shorter route. The full route skips NE because specials C, D and M use those scenes.

The first TV edit addressed 32 spots flagged in the long editions. One had both a replay and an audio overlap. This table describes those changes. The [replay edit](#replay-edit) below covers the next round of TV revisions.

| Film | Changes against the original |
| --- | --- |
| N02 | Keep 10C and 10D continuous to restore the missing clues. |
| N04 | Start 29A at 323.620 and 32A at 150.322. Omit recap 30A. Extend 36A to 416.963. |
| N05 | Omit replay 40A. End 50B at 1251.589 before the setup repeated in N06. |
| N06 | Start 54E at 841.763 and 57A at 101.732. Keep 57B and 57C continuous. |
| N07 | Start 63C at 942.113 and 65A at 95.058. Keep 67C and 67D continuous. |
| N08 | Start 72A at 179.976. Extend 79B to 664.836 and 80B to 1355.276. |
| N10 | Omit 94A and enter on 94B. |
| N11 | Omit 112A and end 115B at 1250.921. |
| N12 | Begin episode 119 with 119B. |
| N13 | End 129B at 1265.227, 133A at 1263.350 and 134A at 1242.037 to avoid brief credit flashes. |

At the transitions into episodes 67–72 and 74–77 the old 250 ms overlaps could bring in closing music. The outgoing sound now fades over its own final 80 ms. The transition into 68 is also a new film boundary.

## Second series · TVDB 79824

Season 2 and the second series specials use chapter timings from one release. They keep the epilogue in 479 and the closing credits in 500. Two opening sections labeled as bonuses, in 296 and 330, stay with the story. Short scenes before opening credits are kept even when a recap may be present.

- **[S22](cuts/S22.cut.json) and [S23](cuts/S23.cut.json)** · Episode 323 changes locations at 1233.689. The masked opponent leads into 324 in S22. Resume 324 at 180.595 after the repeated encounter. The earlier part of 323 stays with the five leaders in S23.
- **[S26](cuts/S26.cut.json) and [S28](cuts/S28.cut.json)** · Pause 375 at 351.724. Insert the memories from 416 and the start of 417 before the duel. Resume 375 at the same instant. Episode 417 returns to the present at 1014.053 in S28.
- **[S29](cuts/S29.cut.json) and [S30](cuts/S30.cut.json)** · The memories in 458 end at 587.043. The return to the battlefield starts S30 there and leads into 459.

For another release, check both sides of these boundaries together. Each shared episode contributes different intervals to the two films.

## Opening and closing credits

**With songs** uses one opening and one closing from your own episodes. Both versions keep the same story scenes and replay edits. The first series uses untitled chapters and existing cut points. A closing chapter can include a logo. In N07 the closing chapter lasts about 105 seconds. The second series uses named chapters from one release. Check the added joins against your files.

- **N01 and N03** keep their existing openings. **N02, N08 and S33** keep their existing endings. These five credits are also in Standard.
- **N05** goes straight from the end of 50B to the closing chapter, leaving out the repeated setup. **M** keeps the opening scene before the song in 216.
- **S29 and S30** share 458. Its ending closes S29 and its opening starts S30. **S31** leaves the epilogue after the credits in 479.

## Replay edit

[Latest joins](#whole-film-review) · [Earlier joins](#all-62-joins) · [How to read the times](#reading-the-timestamps)

**0.1.2-draft** trims 88 repeated passages in [these 43 films](../README.md#tv-update). The full journey is 1 h 15 min 26 s shorter. We checked picture and English audio at the revised joins in Standard. Both tables use the **current** recipe times for each song choice, including shifts from earlier cuts in the same film.

| Group | Revised films | New joins | Time saved |
| --- | ---: | ---: | ---: |
| Season 1 | 7 | 8 | 1 min 47 s |
| Season 2 | 28 | 67 | 1 h 4 min 34 s |
| Specials | 8 | 13 | 9 min 5 s |

### Reading the timestamps

- **TV slot · ID** identifies the finished film. Choose the **With songs** or **Standard** timestamp for your version. Each time links to its recipe. Start a few seconds earlier to hear the transition.
- **Source out** and **Source in** are seconds from the start of the outgoing and incoming source episodes. The source codes use aired numbering. When the same scene appears on both sides, the edit skips a passage within that scene.
- In **S01E05**, the join at `2:32:21.983` with songs or `2:30:51.259` in Standard skips from `1014.687` to `1023.279` in source `S02E11`. These are times before encoding, so a player can differ by a frame.

The sound fades briefly on each side of a join. Longer existing fades stay in place. Changed boundaries omit old synchronization fingerprints. Check these points manually if your files come from a different release.

### Two picture cuts that lead the sound

The [earlier joins](#all-62-joins) table gives the **audio** times for these two joins.

- **[S02E06 · S06](cuts/S06.cut.json)** cuts the picture 134 ms earlier to remove four stray frames. The picture jumps from 82.882 to 200.743 in source S04E07 while the outgoing sound finishes.
- **[S02E13 · S13](cuts/S13.cut.json)** matches two close-ups to avoid a black gap. For the last 1.256 seconds of S08E14, the picture comes from 78.741–79.997 in S08E15. The sound continues until 1206.960 in S08E14. Both tracks then resume at 170.003 in S08E15 after the opening.

### Whole-film review

In S01E08 a question played twice, several minutes apart. The edit keeps the later exchange because it includes the reply.

| TV slot · ID | With songs | Standard | Outgoing scene | Source out | Incoming scene | Source in |
| --- | ---: | ---: | --- | ---: | --- | ---: |
| S01E03 · N03 | [0:21:09.978](songs/N03.cut.json) | [0:21:09.978](cuts/N03.cut.json) | 21A · S01E21 | 93.093 | 21A · S01E21 | 98.182 |
| S01E04 · N04 | [0:19:17.657](songs/N04.cut.json) | [0:17:47.734](cuts/N04.cut.json) | 27A · S01E27 | 1258.881 | 28A · S01E28 | 257.089 |
| S01E05 · N05 | [0:19:12.411](songs/N05.cut.json) | [0:17:41.687](cuts/N05.cut.json) | 38C · S02E03 | 1246.954 | 39A · S02E04 | 230.730 |
| S01E08 · N08 | [1:08:25.647](songs/N08.cut.json) | [1:06:54.723](cuts/N08.cut.json) | 71C · S02E36 | 1199.449 | 71C · S02E36 | 1224.849 |
| S01E11 · N11 | [1:18:42.686](songs/N11.cut.json) | [1:17:12.424](cuts/N11.cut.json) | 111A · S03E28 | 119.546 | 111A · S03E28 | 125.072 |
| S01E11 · N11 | [1:37:31.628](songs/N11.cut.json) | [1:36:01.366](cuts/N11.cut.json) | 111A · S03E28 | 1254.014 | 112B · S03E29 | 153.205 |
| S01E12 · N12 | [1:52:35.422](songs/N12.cut.json) | [1:51:05.160](cuts/N12.cut.json) | 123A · S03E40 | 1265.311 | 124B · S03E41 | 105.277 |
| S01E13 · N13 | [0:59:12.266](songs/N13.cut.json) | [0:57:42.004](cuts/N13.cut.json) | 130B · S03E47 | 1253.762 | 131A · S03E48 | 98.023 |
| S02E01 · S01 | [0:37:52.880](songs/S01.cut.json) | [0:36:22.849](cuts/S01.cut.json) | 2 · S01E02 | 1193.798 | 3 · S01E03 | 19.530 |
| S02E02 · S02 | [1:33:56.937](songs/S02.cut.json) | [1:32:26.914](cuts/S02.cut.json) | 13 · S01E13 | 1199.738 | 14 · S01E14 | 91.694 |
| S02E03 · S03 | [0:56:01.615](songs/S03.cut.json) | [0:54:31.658](cuts/S03.cut.json) | 21 · S01E21 | 1207.070 | 22 · S01E22 | 92.172 |
| S02E03 · S03 | [2:44:20.681](songs/S03.cut.json) | [2:42:50.724](cuts/S03.cut.json) | 27 · S01E27 | 1205.597 | 28 · S01E28 | 30.091 |
| S02E04 · S04 | [0:38:34.314](songs/S04.cut.json) | [0:37:04.291](cuts/S04.cut.json) | 34 · S02E02 | 1196.927 | 35 · S02E03 | 52.152 |
| S02E04 · S04 | [1:33:23.236](songs/S04.cut.json) | [1:31:53.213](cuts/S04.cut.json) | 37 · S02E05 | 1199.273 | 38 · S02E06 | 22.900 |
| S02E04 · S04 | [3:04:15.031](songs/S04.cut.json) | [3:02:45.008](cuts/S04.cut.json) | 42 · S02E10 | 1204.281 | 43 · S02E11 | 65.701 |
| S02E05 · S05 | [0:19:55.962](songs/S05.cut.json) | [0:18:26.006](cuts/S05.cut.json) | 45 · S02E13 | 1195.962 | 46 · S02E14 | 17.114 |
| S02E05 · S05 | [0:38:15.235](songs/S05.cut.json) | [0:36:45.279](cuts/S05.cut.json) | 46 · S02E14 | 1206.410 | 47 · S02E15 | 27.987 |
| S02E05 · S05 | [1:14:30.678](songs/S05.cut.json) | [1:13:00.722](cuts/S05.cut.json) | 48 · S02E16 | 1192.082 | 49 · S02E17 | 87.273 |
| S02E05 · S05 | [1:49:59.273](songs/S05.cut.json) | [1:48:29.317](cuts/S05.cut.json) | 50 · S02E18 | 1189.439 | 51 · S02E19 | 117.630 |
| S02E05 · S05 | [1:50:30.037](songs/S05.cut.json) | [1:49:00.081](cuts/S05.cut.json) | 51 · S02E19 | 148.394 | 51 · S02E19 | 182.862 |
| S02E05 · S05 | [2:08:01.889](songs/S05.cut.json) | [2:06:31.933](cuts/S05.cut.json) | 52 · S02E20 | 117.327 | 52 · S02E20 | 131.208 |
| S02E06 · S06 | [2:32:03.981](songs/S06.cut.json) | [2:30:34.025](cuts/S06.cut.json) | 80 · S04E09 | 67.327 | 80 · S04E09 | 203.530 |
| S02E07 · S07 | [0:19:55.832](songs/S07.cut.json) | [0:18:25.875](cuts/S07.cut.json) | 83 · S04E12 | 1195.832 | 84 · S04E13 | 67.207 |
| S02E07 · S07 | [0:55:54.707](songs/S07.cut.json) | [0:54:24.750](cuts/S07.cut.json) | 85 · S04E14 | 1235.256 | 86 · S04E15 | 106.852 |
| S02E07 · S07 | [1:12:31.124](songs/S07.cut.json) | [1:11:01.167](cuts/S07.cut.json) | 86 · S04E15 | 1193.293 | 87 · S04E16 | 92.550 |
| S02E07 · S07 | [1:29:13.790](songs/S07.cut.json) | [1:27:43.833](cuts/S07.cut.json) | 87 · S04E16 | 1185.239 | 88 · S04E17 | 42.829 |
| S02E08 · S08 | [1:37:28.950](songs/S08.cut.json) | [1:35:58.926](cuts/S08.cut.json) | 117 · S06E05 | 1198.300 | 118 · S06E06 | 43.007 |
| S02E09 · S09 | [1:02:28.450](songs/S09.cut.json) | [1:00:58.494](cuts/S09.cut.json) | 124 · S06E12 | 405.851 | 124 · S06E12 | 494.426 |
| S02E09 · S09 | [1:15:17.219](songs/S09.cut.json) | [1:13:47.263](cuts/S09.cut.json) | 124 · S06E12 | 1263.195 | 125 · S06E13 | 73.562 |
| S02E11 · S11 | [0:39:22.896](songs/S11.cut.json) | [0:37:52.873](cuts/S11.cut.json) | 135 · S06E23 | 1245.510 | 136 · S06E24 | 190.289 |
| S02E12 · S12 | [0:21:06.060](songs/S12.cut.json) | [0:19:36.012](cuts/S12.cut.json) | 152 · S08E01 | 1266.060 | 153 · S08E02 | 44.375 |
| S02E13 · S13 | [0:19:57.948](songs/S13.cut.json) | [0:18:27.900](cuts/S13.cut.json) | 163 · S08E12 | 1197.948 | 164 · S08E13 | 105.522 |
| S02E13 · S13 | [1:51:48.583](songs/S13.cut.json) | [1:50:18.535](cuts/S13.cut.json) | 169 · S08E18 | 67.604 | 169 · S08E18 | 107.811 |
| S02E14 · S14 | [1:58:08.172](songs/S14.cut.json) | [1:56:38.457](cuts/S14.cut.json) | 202 · S10E06 | 1258.215 | 203 · S10E07 | 55.304 |
| S02E15 · S15 | [1:00:06.694](songs/S15.cut.json) | [0:58:39.065](cuts/S15.cut.json) | 208 · S10E12 | 1267.060 | 209 · S10E13 | 43.789 |
| S02E15 · S15 | [1:17:51.676](songs/S15.cut.json) | [1:16:24.047](cuts/S15.cut.json) | 209 · S10E13 | 1198.736 | 210 · S10E14 | 40.833 |
| S02E15 · S15 | [2:54:13.448](songs/S15.cut.json) | [2:52:45.819](cuts/S15.cut.json) | 214 · S10E18 | 1267.600 | 215 · S10E19 | 132.934 |
| S02E15 · S15 | [3:11:57.137](songs/S15.cut.json) | [3:10:29.508](cuts/S15.cut.json) | 216 · S10E20 | 109.160 | 216 · S10E20 | 119.003 |
| S02E17 · S17 | [1:00:13.197](songs/S17.cut.json) | [0:58:43.190](cuts/S17.cut.json) | 245 · S12E03 | 1263.269 | 246 · S12E04 | 8.639 |
| S02E19 · S19 | [0:40:38.188](songs/S19.cut.json) | [0:39:08.182](cuts/S19.cut.json) | 262 · S13E02 | 1262.514 | 263 · S13E03 | 23.863 |
| S02E19 · S19 | [1:40:28.278](songs/S19.cut.json) | [1:38:58.272](cuts/S19.cut.json) | 266 · S13E06 | 84.876 | 266 · S13E06 | 137.470 |
| S02E19 · S19 | [2:55:52.469](songs/S19.cut.json) | [2:54:22.463](cuts/S19.cut.json) | 269 · S13E09 | 1262.222 | 270 · S13E10 | 63.654 |
| S02E20 · S20 | [0:40:31.932](songs/S20.cut.json) | [0:39:02.301](cuts/S20.cut.json) | 273 · S13E13 | 1257.385 | 274 · S13E14 | 98.230 |
| S02E20 · S20 | [0:59:59.092](songs/S20.cut.json) | [0:58:29.461](cuts/S20.cut.json) | 274 · S13E14 | 1265.390 | 275 · S13E15 | 62.062 |
| S02E21 · S21 | [1:57:53.531](songs/S21.cut.json) | [1:56:23.525](cuts/S21.cut.json) | 301 · S14E06 | 1216.471 | 301 · S14E06 | 1237.575 |
| S02E22 · S22 | [0:39:24.031](songs/S22.cut.json) | [0:37:54.066](cuts/S22.cut.json) | 324 · S15E04 | 1249.575 | 325 · S15E05 | 86.782 |
| S02E22 · S22 | [1:16:56.533](songs/S22.cut.json) | [1:15:26.568](cuts/S22.cut.json) | 326 · S15E06 | 1254.155 | 327 · S15E07 | 18.926 |
| S02E22 · S22 | [1:17:32.653](songs/S22.cut.json) | [1:16:02.688](cuts/S22.cut.json) | 327 · S15E07 | 55.046 | 327 · S15E07 | 106.764 |
| S02E22 · S22 | [2:23:28.499](songs/S22.cut.json) | [2:21:58.534](cuts/S22.cut.json) | 330 · S15E10 | 629.773 | 330 · S15E10 | 667.723 |
| S02E23 · S23 | [2:15:37.070](songs/S23.cut.json) | [2:14:07.064](cuts/S23.cut.json) | 335 · S15E15 | 1264.180 | 336 · S15E16 | 121.997 |
| S02E23 · S23 | [2:34:40.673](songs/S23.cut.json) | [2:33:10.667](cuts/S23.cut.json) | 336 · S15E16 | 1265.600 | 337 · S15E17 | 54.555 |
| S02E24 · S24 | [0:40:27.343](songs/S24.cut.json) | [0:38:57.671](cuts/S24.cut.json) | 342 · S15E22 | 1253.042 | 343 · S15E23 | 4.708 |
| S02E25 · S25 | [0:40:16.125](songs/S25.cut.json) | [0:38:46.410](cuts/S25.cut.json) | 363 · S17E02 | 1241.823 | 364 · S17E03 | 96.591 |
| S02E25 · S25 | [2:17:49.061](songs/S25.cut.json) | [2:16:19.346](cuts/S25.cut.json) | 368 · S17E07 | 1262.100 | 369 · S17E08 | 27.112 |
| S02E26 · S26 | [0:39:47.095](songs/S26.cut.json) | [0:38:17.088](cuts/S26.cut.json) | 372 · S17E11 | 1257.050 | 373 · S17E12 | 216.636 |
| S02E26 · S26 | [1:15:45.962](songs/S26.cut.json) | [1:14:15.955](cuts/S26.cut.json) | 375 · S17E14 | 0.708 | 375 · S17E14 | 85.751 |
| S02E27 · S27 | [1:56:52.676](songs/S27.cut.json) | [1:55:23.921](cuts/S27.cut.json) | 383 · S17E22 | 1264.140 | 384 · S17E23 | 184.768 |
| S02E27 · S27 | [3:11:59.852](songs/S27.cut.json) | [3:10:31.097](cuts/S27.cut.json) | 387 · S17E26 | 1261.274 | 388 · S17E27 | 125.350 |
| S02E27 · S27 | [3:12:05.524](songs/S27.cut.json) | [3:10:36.769](cuts/S27.cut.json) | 388 · S17E27 | 131.022 | 388 · S17E27 | 148.331 |
| S02E28 · S28 | [0:21:03.890](songs/S28.cut.json) | [0:19:33.925](cuts/S28.cut.json) | 391 · S17E30 | 1263.890 | 392 · S17E31 | 128.044 |
| S02E28 · S28 | [0:59:35.871](songs/S28.cut.json) | [0:58:05.906](cuts/S28.cut.json) | 393 · S17E32 | 1263.890 | 414 · S19E01 | 178.512 |
| S02E28 · S28 | [1:41:27.089](songs/S28.cut.json) | [1:39:57.124](cuts/S28.cut.json) | 418 · S19E05 | 0.250 | 418 · S19E05 | 163.538 |
| S02E28 · S28 | [2:38:14.040](songs/S28.cut.json) | [2:36:44.075](cuts/S28.cut.json) | 420 · S19E07 | 1264.640 | 421 · S19E08 | 5.794 |
| S02E28 · S28 | [2:57:43.082](songs/S28.cut.json) | [2:56:13.117](cuts/S28.cut.json) | 421 · S19E08 | 1264.300 | 424 · S19E11 | 202.661 |
| S02E28 · S28 | [3:15:18.806](songs/S28.cut.json) | [3:13:48.841](cuts/S28.cut.json) | 424 · S19E11 | 1258.385 | 425 · S19E12 | 25.024 |
| S02E29 · S29 | [0:20:57.550](songs/S29.cut.json) | [0:19:27.626](cuts/S29.cut.json) | 451 · S21E01 | 1257.550 | 452 · S21E02 | 24.448 |
| S02E30 · S30 | [0:14:32.372](songs/S30.cut.json) | [0:13:01.406](cuts/S30.cut.json) | 459 · S22E01 | 103.269 | 459 · S22E01 | 179.137 |
| S02E30 · S30 | [0:31:07.742](songs/S30.cut.json) | [0:29:36.776](cuts/S30.cut.json) | 459 · S22E01 | 1264.430 | 460 · S22E02 | 22.396 |
| S02E30 · S30 | [1:48:51.865](songs/S30.cut.json) | [1:47:20.899](cuts/S30.cut.json) | 470 · S22E12 | 0.410 | 470 · S22E12 | 253.704 |
| S02E30 · S30 | [1:49:09.758](songs/S30.cut.json) | [1:47:38.792](cuts/S30.cut.json) | 470 · S22E12 | 271.597 | 470 · S22E12 | 343.044 |
| S02E30 · S30 | [2:24:04.649](songs/S30.cut.json) | [2:22:33.683](cuts/S30.cut.json) | 471 · S22E13 | 1267.810 | 472 · S22E14 | 144.978 |
| S02E30 · S30 | [2:42:43.931](songs/S30.cut.json) | [2:41:12.965](cuts/S30.cut.json) | 472 · S22E14 | 1264.260 | 473 · S22E15 | 43.210 |
| S02E30 · S30 | [2:44:58.982](songs/S30.cut.json) | [2:43:28.016](cuts/S30.cut.json) | 473 · S22E15 | 178.261 | 473 · S22E15 | 239.280 |
| S02E30 · S30 | [3:00:34.247](songs/S30.cut.json) | [2:59:03.281](cuts/S30.cut.json) | 473 · S22E15 | 1264.510 | 474 · S22E16 | 36.953 |
| S02E32 · S32 | [2:37:46.334](songs/S32.cut.json) | [2:36:16.327](cuts/S32.cut.json) | 491 · S22E33 | 1260.840 | 492 · S22E34 | 106.023 |
| S00E11 · K | [0:20:55.594](songs/K.cut.json) | [0:19:24.540](cuts/K.cut.json) | 203A · S05E24 | 1255.594 | 204A · S05E25 | 171.343 |
| S00E14 · X01 | [1:15:18.184](songs/X01.cut.json) | [1:13:48.161](cuts/X01.cut.json) | 60 · S03E07 | 1189.885 | 61 · S03E08 | 9.406 |
| S00E15 · X02 | [0:38:40.089](songs/X02.cut.json) | [0:37:10.065](cuts/X02.cut.json) | 65 · S03E12 | 1202.635 | 66 · S03E13 | 29.751 |
| S00E15 · X02 | [1:52:32.932](songs/X02.cut.json) | [1:51:02.908](cuts/X02.cut.json) | 69 · S03E16 | 1205.070 | 70 · S03E17 | 120.988 |
| S00E16 · X03 | [1:55:06.854](songs/X03.cut.json) | [1:53:36.897](cuts/X03.cut.json) | 95 · S05E07 | 1205.000 | 96 · S05E08 | 184.985 |
| S00E30 · X17 | [1:19:47.119](songs/X17.cut.json) | [1:18:18.572](cuts/X17.cut.json) | 352 · S16E04 | 1264.350 | 353 · S16E05 | 124.500 |
| S00E33 · X20 | [1:58:37.782](songs/X20.cut.json) | [1:57:07.775](cuts/X20.cut.json) | 399 · S18E06 | 1247.537 | 400 · S18E07 | 90.632 |
| S00E34 · X21 | [1:39:03.231](songs/X21.cut.json) | [1:37:33.224](cuts/X21.cut.json) | 408 · S18E15 | 1244.113 | 409 · S18E16 | 90.507 |
| S00E37 · X24 | [0:21:03.970](songs/X24.cut.json) | [0:19:33.672](cuts/X24.cut.json) | 432 · S20E01 | 1263.970 | 433 · S20E02 | 26.320 |
| S00E37 · X24 | [0:40:11.994](songs/X24.cut.json) | [0:38:41.696](cuts/X24.cut.json) | 433 · S20E02 | 1263.600 | 434 · S20E03 | 124.998 |
| S00E37 · X24 | [0:59:11.133](songs/X24.cut.json) | [0:57:40.835](cuts/X24.cut.json) | 435 · S20E04 | 0.127 | 435 · S20E04 | 21.190 |
| S00E37 · X24 | [1:18:06.097](songs/X24.cut.json) | [1:16:35.799](cuts/X24.cut.json) | 435 · S20E04 | 1263.220 | 436 · S20E05 | 266.058 |
| S00E37 · X24 | [2:15:18.950](songs/X24.cut.json) | [2:13:48.652](cuts/X24.cut.json) | 439 · S20E08 | 179.642 | 439 · S20E08 | 191.404 |

### All 62 joins

The earlier `0.1.1-draft` revision removed 62 repeated passages across 34 films, shortening the full journey by 35 min 23 s. Those edits remain in both versions. Use these updated times to check them in the current films.

| TV slot · ID | With songs | Standard | Outgoing scene | Source out | Incoming scene | Source in |
| --- | ---: | ---: | --- | ---: | --- | ---: |
| S01E04 · N04 | [2:48:25.230](songs/N04.cut.json) | [2:46:55.307](cuts/N04.cut.json) | 36B · S02E01 | 642.031 | 36B · S02E01 | 651.874 |
| S01E05 · N05 | [0:43:55.978](songs/N05.cut.json) | [0:42:25.254](cuts/N05.cut.json) | 40B · S02E05 | 681.265 | 40B · S02E05 | 697.740 |
| S01E05 · N05 | [1:10:54.299](songs/N05.cut.json) | [1:09:23.575](cuts/N05.cut.json) | 41C · S02E06 | 1264.511 | 42B · S02E07 | 168.166 |
| S01E05 · N05 | [2:32:21.983](songs/N05.cut.json) | [2:30:51.259](cuts/N05.cut.json) | 46A · S02E11 | 1014.687 | 46A · S02E11 | 1023.279 |
| S01E05 · N05 | [2:35:20.245](songs/N05.cut.json) | [2:33:49.521](cuts/N05.cut.json) | 46B · S02E11 | 1261.768 | 47A · S02E12 | 202.961 |
| S01E05 · N05 | [3:01:08.835](songs/N05.cut.json) | [2:59:38.111](cuts/N05.cut.json) | 48A · S02E13 | 721.563 | 48A · S02E13 | 733.575 |
| S01E08 · N08 | [2:19:00.368](songs/N08.cut.json) | [2:17:29.444](cuts/N08.cut.json) | 75B · S02E40 | 1266.054 | 76B · S02E41 | 105.979 |
| S01E09 · N09 | [0:27:39.664](songs/N09.cut.json) | [0:26:09.069](cuts/N09.cut.json) | 82A · S02E47 | 539.629 | 82A · S02E47 | 543.133 |
| S00E03 · C | [0:49:21.675](songs/C.cut.json) | [0:47:51.580](cuts/C.cut.json) | 138A · S04E07 | 625.132 | 138A · S04E07 | 638.062 |
| S02E01 · S01 | [0:19:59.574](songs/S01.cut.json) | [0:18:29.543](cuts/S01.cut.json) | 1 · S01E01 | 1199.574 | 2 · S01E02 | 30.535 |
| S02E01 · S01 | [0:39:29.610](songs/S01.cut.json) | [0:37:59.579](cuts/S01.cut.json) | 3 · S01E03 | 116.260 | 3 · S01E03 | 221.065 |
| S02E01 · S01 | [0:48:01.155](songs/S01.cut.json) | [0:46:31.124](cuts/S01.cut.json) | 3 · S01E03 | 732.610 | 3 · S01E03 | 750.028 |
| S02E01 · S01 | [0:58:27.574](songs/S01.cut.json) | [0:56:57.543](cuts/S01.cut.json) | 4 · S01E04 | 170.037 | 4 · S01E04 | 325.492 |
| S02E01 · S01 | [1:34:42.456](songs/S01.cut.json) | [1:33:12.425](cuts/S01.cut.json) | 6 · S01E06 | 175.578 | 6 · S01E06 | 293.896 |
| S02E02 · S02 | [1:15:54.416](songs/S02.cut.json) | [1:14:24.393](cuts/S02.cut.json) | 12 · S01E12 | 1206.210 | 13 · S01E13 | 27.260 |
| S02E02 · S02 | [2:46:48.564](songs/S02.cut.json) | [2:45:18.541](cuts/S02.cut.json) | 17 · S01E17 | 1206.070 | 18 · S01E18 | 148.015 |
| S02E03 · S03 | [0:20:07.070](songs/S03.cut.json) | [0:18:37.113](cuts/S03.cut.json) | 19 · S01E19 | 1207.070 | 20 · S01E20 | 51.385 |
| S02E03 · S03 | [0:37:50.637](songs/S03.cut.json) | [0:36:20.680](cuts/S03.cut.json) | 20 · S01E20 | 1204.975 | 21 · S01E21 | 26.135 |
| S02E03 · S03 | [1:12:48.288](songs/S03.cut.json) | [1:11:18.331](cuts/S03.cut.json) | 22 · S01E22 | 1188.868 | 23 · S01E23 | 47.131 |
| S02E03 · S03 | [1:40:10.397](songs/S03.cut.json) | [1:38:40.440](cuts/S03.cut.json) | 24 · S01E24 | 664.217 | 24 · S01E24 | 703.056 |
| S02E04 · S04 | [2:10:14.176](songs/S04.cut.json) | [2:08:44.153](cuts/S04.cut.json) | 39 · S02E07 | 1206.410 | 40 · S02E08 | 52.353 |
| S02E04 · S04 | [2:46:36.730](songs/S04.cut.json) | [2:45:06.707](cuts/S04.cut.json) | 41 · S02E09 | 1207.410 | 42 · S02E10 | 145.980 |
| S02E05 · S05 | [0:56:24.635](songs/S05.cut.json) | [0:54:54.679](cuts/S05.cut.json) | 47 · S02E15 | 1207.410 | 48 · S02E16 | 16.016 |
| S02E06 · S06 | [1:54:32.744](songs/S06.cut.json) | [1:53:02.788](cuts/S06.cut.json) | 78 · S04E07 | 83.016 | 78 · S04E07 | 200.877 |
| S02E07 · S07 | [0:25:54.582](songs/S07.cut.json) | [0:24:24.625](cuts/S07.cut.json) | 84 · S04E13 | 515.980 | 84 · S04E13 | 551.647 |
| S02E09 · S09 | [0:39:13.072](songs/S09.cut.json) | [0:37:43.116](cuts/S09.cut.json) | 123 · S06E11 | 27.945 | 123 · S06E11 | 134.922 |
| S02E09 · S09 | [0:58:00.820](songs/S09.cut.json) | [0:56:30.864](cuts/S09.cut.json) | 123 · S06E11 | 1262.670 | 124 · S06E12 | 48.198 |
| S02E11 · S11 | [0:55:57.858](songs/S11.cut.json) | [0:54:27.835](cuts/S11.cut.json) | 136 · S06E24 | 1185.251 | 137 · S06E25 | 59.457 |
| S02E11 · S11 | [1:00:41.410](songs/S11.cut.json) | [0:59:11.387](cuts/S11.cut.json) | 137 · S06E25 | 343.009 | 137 · S06E25 | 465.632 |
| S02E11 · S11 | [1:32:40.565](songs/S11.cut.json) | [1:31:10.542](cuts/S11.cut.json) | 138 · S06E26 | 1267.400 | 139 · S06E27 | 49.679 |
| S02E11 · S11 | [2:11:06.774](songs/S11.cut.json) | [2:09:36.751](cuts/S11.cut.json) | 140 · S06E28 | 1268.400 | 141 · S06E29 | 60.257 |
| S02E11 · S11 | [2:48:04.025](songs/S11.cut.json) | [2:46:34.002](cuts/S11.cut.json) | 142 · S06E30 | 1190.088 | 143 · S06E31 | 48.343 |
| S02E13 · S13 | [0:29:16.715](songs/S13.cut.json) | [0:27:46.667](cuts/S13.cut.json) | 164 · S08E13 | 754.295 | 164 · S08E13 | 765.557 |
| S02E13 · S13 | [0:55:13.860](songs/S13.cut.json) | [0:53:43.812](cuts/S13.cut.json) | 165 · S08E14 | 1206.960 | 166 · S08E15 | 170.003 |
| S02E13 · S13 | [2:46:49.054](songs/S13.cut.json) | [2:45:19.006](cuts/S13.cut.json) | 173 · S08E22 | 1206.330 | 174 · S08E23 | 15.511 |
| S02E14 · S14 | [0:21:05.975](songs/S14.cut.json) | [0:19:36.260](cuts/S14.cut.json) | 197 · S10E01 | 1265.975 | 198 · S10E02 | 55.678 |
| S02E15 · S15 | [0:43:01.626](songs/S15.cut.json) | [0:41:33.997](cuts/S15.cut.json) | 208 · S10E12 | 137.888 | 208 · S10E12 | 241.992 |
| S02E19 · S19 | [2:37:08.720](songs/S19.cut.json) | [2:35:38.714](cuts/S19.cut.json) | 269 · S13E09 | 9.427 | 269 · S13E09 | 48.466 |
| S02E20 · S20 | [1:10:48.248](songs/S20.cut.json) | [1:09:18.617](cuts/S20.cut.json) | 275 · S13E15 | 800.975 | 275 · S13E15 | 814.489 |
| S02E21 · S21 | [0:43:20.558](songs/S21.cut.json) | [0:41:50.552](cuts/S21.cut.json) | 298 · S14E03 | 160.035 | 298 · S14E03 | 270.187 |
| S02E23 · S23 | [0:21:00.510](songs/S23.cut.json) | [0:19:30.504](cuts/S23.cut.json) | 322 · S15E02 | 1260.510 | 323 · S15E03 | 38.124 |
| S02E23 · S23 | [1:36:58.140](songs/S23.cut.json) | [1:35:28.134](cuts/S23.cut.json) | 333 · S15E13 | 1262.340 | 334 · S15E14 | 120.423 |
| S02E25 · S25 | [1:38:53.976](songs/S25.cut.json) | [1:37:24.261](cuts/S25.cut.json) | 366 · S17E05 | 1265.098 | 367 · S17E06 | 11.260 |
| S02E26 · S26 | [0:20:56.006](songs/S26.cut.json) | [0:19:25.999](cuts/S26.cut.json) | 371 · S17E10 | 1256.006 | 372 · S17E11 | 125.961 |
| S02E26 · S26 | [0:57:14.809](songs/S26.cut.json) | [0:55:44.802](cuts/S26.cut.json) | 373 · S17E12 | 1264.350 | 374 · S17E13 | 153.445 |
| S02E27 · S27 | [1:00:05.730](songs/S27.cut.json) | [0:58:36.975](cuts/S27.cut.json) | 380 · S17E19 | 1259.801 | 381 · S17E20 | 74.531 |
| S02E27 · S27 | [1:38:01.669](songs/S27.cut.json) | [1:36:32.914](cuts/S27.cut.json) | 382 · S17E21 | 1264.970 | 383 · S17E22 | 133.133 |
| S02E27 · S27 | [2:14:53.128](songs/S27.cut.json) | [2:13:24.373](cuts/S27.cut.json) | 384 · S17E23 | 1265.220 | 385 · S17E24 | 166.042 |
| S02E27 · S27 | [2:33:12.596](songs/S27.cut.json) | [2:31:43.841](cuts/S27.cut.json) | 385 · S17E24 | 1265.510 | 386 · S17E25 | 107.316 |
| S02E28 · S28 | [2:19:22.824](songs/S28.cut.json) | [2:17:52.859](cuts/S28.cut.json) | 419 · S19E06 | 1264.720 | 420 · S19E07 | 133.424 |
| S02E28 · S28 | [3:34:27.750](songs/S28.cut.json) | [3:32:57.785](cuts/S28.cut.json) | 425 · S19E12 | 1263.558 | 426 · S19E13 | 128.669 |
| S02E32 · S32 | [0:40:37.234](songs/S32.cut.json) | [0:39:07.227](cuts/S32.cut.json) | 485 · S22E27 | 1263.390 | 486 · S22E28 | 101.018 |
| S00E14 · X01 | [0:57:15.802](songs/X01.cut.json) | [0:55:45.779](cuts/X01.cut.json) | 59 · S03E06 | 1200.098 | 60 · S03E07 | 17.480 |
| S00E18 · X05 | [0:39:43.495](songs/X05.cut.json) | [0:38:13.471](cuts/X05.cut.json) | 145 · S07E02 | 1265.108 | 146 · S07E03 | 48.467 |
| S00E24 · X11 | [0:21:04.850](songs/X11.cut.json) | [0:19:34.885](cuts/X11.cut.json) | 257 · S12E15 | 1264.850 | 258 · S12E16 | 30.280 |
| S00E26 · X13 | [2:47:31.469](songs/X13.cut.json) | [2:46:01.420](cuts/X13.cut.json) | 289 · S13E29 | 653.631 | 289 · S13E29 | 677.154 |
| S00E27 · X14 | [0:41:29.521](songs/X14.cut.json) | [0:39:59.556](cuts/X14.cut.json) | 291 · S13E31 | 1259.630 | 292 · S13E32 | 2.336 |
| S00E37 · X24 | [0:59:44.747](songs/X24.cut.json) | [0:58:14.449](cuts/X24.cut.json) | 435 · S20E04 | 54.804 | 435 · S20E04 | 161.870 |
| S00E37 · X24 | [2:33:36.256](songs/X24.cut.json) | [2:32:05.958](cuts/X24.cut.json) | 440 · S20E09 | 25.530 | 440 · S20E09 | 56.269 |
| S00E38 · X25 | [0:40:36.185](songs/X25.cut.json) | [0:39:05.803](cuts/X25.cut.json) | 443 · S20E12 | 1262.138 | 444 · S20E13 | 118.660 |
| S00E38 · X25 | [2:37:31.685](songs/X25.cut.json) | [2:36:01.303](cuts/X25.cut.json) | 449 · S20E18 | 1264.300 | 450 · S20E19 | 126.793 |
| S00E39 · X26 | [1:19:22.387](songs/X26.cut.json) | [1:17:52.422](cuts/X26.cut.json) | 467 · S22E09 | 1245.121 | 468 · S22E10 | 1.004 |

[Back to the TV guide](README.md) · [Report a timing problem](../README.md#tell-me-what-needs-work)
