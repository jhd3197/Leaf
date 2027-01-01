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

**0.1.1-draft** removes 62 repeated passages from [34 TV films](../README.md#tv-update). That shortens the full journey by 35 min 23 s. We compared the picture and English audio at the revised joins. The results depend on the timing of your own episode files.

| Group | Revised films | Repeated passages removed |
| --- | ---: | ---: |
| Season 1 | 4 | 8 |
| Season 2 | 21 | 43 |
| Specials | 9 | 11 |

### Reading the timestamps

- **TV slot · ID** identifies the finished film. Choose the **With songs** or **Standard** timestamp for your version. Each time links to its recipe. Start a few seconds earlier to hear the transition.
- **Source out** and **Source in** are seconds from the start of the outgoing and incoming source episodes. The source codes use aired numbering. When the same scene appears on both sides, the edit skips a passage within that scene.
- In **S01E05**, the join at `2:32:46.215` with songs or `2:31:15.491` in Standard skips from `1014.687` to `1023.279` in source `S02E11`. These are times before encoding, so a player can differ by a frame.

The sound fades briefly on each side of a join. Longer existing fades stay in place. Changed boundaries omit old synchronization fingerprints. Check these points manually if your files come from a different release.

### Two picture cuts that lead the sound

The table gives the **audio** times for these two joins.

- **[S02E06 · S06](cuts/S06.cut.json)** cuts the picture 134 ms earlier to remove four stray frames. The picture jumps from 82.882 to 200.743 in source S04E07 while the outgoing sound finishes.
- **[S02E13 · S13](cuts/S13.cut.json)** matches two close-ups to avoid a black gap. For the last 1.256 seconds of S08E14, the picture comes from 78.741–79.997 in S08E15. The sound continues until 1206.960 in S08E14. Both tracks then resume at 170.003 in S08E15 after the opening.

### All 62 joins

| TV slot · ID | With songs | Standard | Outgoing scene | Source out | Incoming scene | Source in |
| --- | ---: | ---: | --- | ---: | --- | ---: |
| S01E04 · N04 | [2:48:31.987](songs/N04.cut.json) | [2:47:02.064](cuts/N04.cut.json) | 36B · S02E01 | 642.031 | 36B · S02E01 | 651.874 |
| S01E05 · N05 | [0:44:20.210](songs/N05.cut.json) | [0:42:49.486](cuts/N05.cut.json) | 40B · S02E05 | 681.265 | 40B · S02E05 | 697.740 |
| S01E05 · N05 | [1:11:18.531](songs/N05.cut.json) | [1:09:47.807](cuts/N05.cut.json) | 41C · S02E06 | 1264.511 | 42B · S02E07 | 168.166 |
| S01E05 · N05 | [2:32:46.215](songs/N05.cut.json) | [2:31:15.491](cuts/N05.cut.json) | 46A · S02E11 | 1014.687 | 46A · S02E11 | 1023.279 |
| S01E05 · N05 | [2:35:44.477](songs/N05.cut.json) | [2:34:13.753](cuts/N05.cut.json) | 46B · S02E11 | 1261.768 | 47A · S02E12 | 202.961 |
| S01E05 · N05 | [3:01:33.067](songs/N05.cut.json) | [3:00:02.343](cuts/N05.cut.json) | 48A · S02E13 | 721.563 | 48A · S02E13 | 733.575 |
| S01E08 · N08 | [2:19:25.768](songs/N08.cut.json) | [2:17:54.844](cuts/N08.cut.json) | 75B · S02E40 | 1266.054 | 76B · S02E41 | 105.979 |
| S01E09 · N09 | [0:27:39.664](songs/N09.cut.json) | [0:26:09.069](cuts/N09.cut.json) | 82A · S02E47 | 539.629 | 82A · S02E47 | 543.133 |
| S00E03 · C | [0:49:21.675](songs/C.cut.json) | [0:47:51.580](cuts/C.cut.json) | 138A · S04E07 | 625.132 | 138A · S04E07 | 638.062 |
| S02E01 · S01 | [0:19:59.574](songs/S01.cut.json) | [0:18:29.543](cuts/S01.cut.json) | 1 · S01E01 | 1199.574 | 2 · S01E02 | 30.535 |
| S02E01 · S01 | [0:40:01.342](songs/S01.cut.json) | [0:38:31.311](cuts/S01.cut.json) | 3 · S01E03 | 116.260 | 3 · S01E03 | 221.065 |
| S02E01 · S01 | [0:48:32.887](songs/S01.cut.json) | [0:47:02.856](cuts/S01.cut.json) | 3 · S01E03 | 732.610 | 3 · S01E03 | 750.028 |
| S02E01 · S01 | [0:58:59.306](songs/S01.cut.json) | [0:57:29.275](cuts/S01.cut.json) | 4 · S01E04 | 170.037 | 4 · S01E04 | 325.492 |
| S02E01 · S01 | [1:35:14.188](songs/S01.cut.json) | [1:33:44.157](cuts/S01.cut.json) | 6 · S01E06 | 175.578 | 6 · S01E06 | 293.896 |
| S02E02 · S02 | [1:15:54.416](songs/S02.cut.json) | [1:14:24.393](cuts/S02.cut.json) | 12 · S01E12 | 1206.210 | 13 · S01E13 | 27.260 |
| S02E02 · S02 | [2:48:27.930](songs/S02.cut.json) | [2:46:57.907](cuts/S02.cut.json) | 17 · S01E17 | 1206.070 | 18 · S01E18 | 148.015 |
| S02E03 · S03 | [0:20:07.070](songs/S03.cut.json) | [0:18:37.113](cuts/S03.cut.json) | 19 · S01E19 | 1207.070 | 20 · S01E20 | 51.385 |
| S02E03 · S03 | [0:37:50.637](songs/S03.cut.json) | [0:36:20.680](cuts/S03.cut.json) | 20 · S01E20 | 1204.975 | 21 · S01E21 | 26.135 |
| S02E03 · S03 | [1:14:20.460](songs/S03.cut.json) | [1:12:50.503](cuts/S03.cut.json) | 22 · S01E22 | 1188.868 | 23 · S01E23 | 47.131 |
| S02E03 · S03 | [1:41:42.569](songs/S03.cut.json) | [1:40:12.612](cuts/S03.cut.json) | 24 · S01E24 | 664.217 | 24 · S01E24 | 703.056 |
| S02E04 · S04 | [2:11:45.968](songs/S04.cut.json) | [2:10:15.945](cuts/S04.cut.json) | 39 · S02E07 | 1206.410 | 40 · S02E08 | 52.353 |
| S02E04 · S04 | [2:48:08.522](songs/S04.cut.json) | [2:46:38.499](cuts/S04.cut.json) | 41 · S02E09 | 1207.410 | 42 · S02E10 | 145.980 |
| S02E05 · S05 | [0:57:21.184](songs/S05.cut.json) | [0:55:51.228](cuts/S05.cut.json) | 47 · S02E15 | 1207.410 | 48 · S02E16 | 16.016 |
| S02E06 · S06 | [1:54:32.744](songs/S06.cut.json) | [1:53:02.788](cuts/S06.cut.json) | 78 · S04E07 | 83.016 | 78 · S04E07 | 200.877 |
| S02E07 · S07 | [0:27:11.957](songs/S07.cut.json) | [0:25:42.000](cuts/S07.cut.json) | 84 · S04E13 | 515.980 | 84 · S04E13 | 551.647 |
| S02E09 · S09 | [0:39:13.072](songs/S09.cut.json) | [0:37:43.116](cuts/S09.cut.json) | 123 · S06E11 | 27.945 | 123 · S06E11 | 134.922 |
| S02E09 · S09 | [0:58:00.820](songs/S09.cut.json) | [0:56:30.864](cuts/S09.cut.json) | 123 · S06E11 | 1262.670 | 124 · S06E12 | 48.198 |
| S02E11 · S11 | [0:58:01.014](songs/S11.cut.json) | [0:56:30.991](cuts/S11.cut.json) | 136 · S06E24 | 1185.251 | 137 · S06E25 | 59.457 |
| S02E11 · S11 | [1:02:44.566](songs/S11.cut.json) | [1:01:14.543](cuts/S11.cut.json) | 137 · S06E25 | 343.009 | 137 · S06E25 | 465.632 |
| S02E11 · S11 | [1:34:43.721](songs/S11.cut.json) | [1:33:13.698](cuts/S11.cut.json) | 138 · S06E26 | 1267.400 | 139 · S06E27 | 49.679 |
| S02E11 · S11 | [2:13:09.930](songs/S11.cut.json) | [2:11:39.907](cuts/S11.cut.json) | 140 · S06E28 | 1268.400 | 141 · S06E29 | 60.257 |
| S02E11 · S11 | [2:50:07.181](songs/S11.cut.json) | [2:48:37.158](cuts/S11.cut.json) | 142 · S06E30 | 1190.088 | 143 · S06E31 | 48.343 |
| S02E13 · S13 | [0:31:09.869](songs/S13.cut.json) | [0:29:39.821](cuts/S13.cut.json) | 164 · S08E13 | 754.295 | 164 · S08E13 | 765.557 |
| S02E13 · S13 | [0:57:07.014](songs/S13.cut.json) | [0:55:36.966](cuts/S13.cut.json) | 165 · S08E14 | 1206.960 | 166 · S08E15 | 170.003 |
| S02E13 · S13 | [2:49:22.415](songs/S13.cut.json) | [2:47:52.367](cuts/S13.cut.json) | 173 · S08E22 | 1206.330 | 174 · S08E23 | 15.511 |
| S02E14 · S14 | [0:21:05.975](songs/S14.cut.json) | [0:19:36.260](cuts/S14.cut.json) | 197 · S10E01 | 1265.975 | 198 · S10E02 | 55.678 |
| S02E15 · S15 | [0:43:01.626](songs/S15.cut.json) | [0:41:33.997](cuts/S15.cut.json) | 208 · S10E12 | 137.888 | 208 · S10E12 | 241.992 |
| S02E19 · S19 | [2:38:28.883](songs/S19.cut.json) | [2:36:58.877](cuts/S19.cut.json) | 269 · S13E09 | 9.427 | 269 · S13E09 | 48.466 |
| S02E20 · S20 | [1:12:05.116](songs/S20.cut.json) | [1:10:35.485](cuts/S20.cut.json) | 275 · S13E15 | 800.975 | 275 · S13E15 | 814.489 |
| S02E21 · S21 | [0:43:20.558](songs/S21.cut.json) | [0:41:50.552](cuts/S21.cut.json) | 298 · S14E03 | 160.035 | 298 · S14E03 | 270.187 |
| S02E23 · S23 | [0:21:00.510](songs/S23.cut.json) | [0:19:30.504](cuts/S23.cut.json) | 322 · S15E02 | 1260.510 | 323 · S15E03 | 38.124 |
| S02E23 · S23 | [1:36:58.140](songs/S23.cut.json) | [1:35:28.134](cuts/S23.cut.json) | 333 · S15E13 | 1262.340 | 334 · S15E14 | 120.423 |
| S02E25 · S25 | [1:39:22.796](songs/S25.cut.json) | [1:37:53.081](cuts/S25.cut.json) | 366 · S17E05 | 1265.098 | 367 · S17E06 | 11.260 |
| S02E26 · S26 | [0:20:56.006](songs/S26.cut.json) | [0:19:25.999](cuts/S26.cut.json) | 371 · S17E10 | 1256.006 | 372 · S17E11 | 125.961 |
| S02E26 · S26 | [0:59:27.901](songs/S26.cut.json) | [0:57:57.894](cuts/S26.cut.json) | 373 · S17E12 | 1264.350 | 374 · S17E13 | 153.445 |
| S02E27 · S27 | [1:00:05.730](songs/S27.cut.json) | [0:58:36.975](cuts/S27.cut.json) | 380 · S17E19 | 1259.801 | 381 · S17E20 | 74.531 |
| S02E27 · S27 | [1:38:01.669](songs/S27.cut.json) | [1:36:32.914](cuts/S27.cut.json) | 382 · S17E21 | 1264.970 | 383 · S17E22 | 133.133 |
| S02E27 · S27 | [2:16:27.889](songs/S27.cut.json) | [2:14:59.134](cuts/S27.cut.json) | 384 · S17E23 | 1265.220 | 385 · S17E24 | 166.042 |
| S02E27 · S27 | [2:34:47.357](songs/S27.cut.json) | [2:33:18.602](cuts/S27.cut.json) | 385 · S17E24 | 1265.510 | 386 · S17E25 | 107.316 |
| S02E28 · S28 | [2:22:43.691](songs/S28.cut.json) | [2:21:13.726](cuts/S28.cut.json) | 419 · S19E06 | 1264.720 | 420 · S19E07 | 133.424 |
| S02E28 · S28 | [3:40:18.931](songs/S28.cut.json) | [3:38:48.966](cuts/S28.cut.json) | 425 · S19E12 | 1263.558 | 426 · S19E13 | 128.669 |
| S02E32 · S32 | [0:40:37.234](songs/S32.cut.json) | [0:39:07.227](cuts/S32.cut.json) | 485 · S22E27 | 1263.390 | 486 · S22E28 | 101.018 |
| S00E14 · X01 | [0:57:15.802](songs/X01.cut.json) | [0:55:45.779](cuts/X01.cut.json) | 59 · S03E06 | 1200.098 | 60 · S03E07 | 17.480 |
| S00E18 · X05 | [0:39:43.495](songs/X05.cut.json) | [0:38:13.471](cuts/X05.cut.json) | 145 · S07E02 | 1265.108 | 146 · S07E03 | 48.467 |
| S00E24 · X11 | [0:21:04.850](songs/X11.cut.json) | [0:19:34.885](cuts/X11.cut.json) | 257 · S12E15 | 1264.850 | 258 · S12E16 | 30.280 |
| S00E26 · X13 | [2:47:31.469](songs/X13.cut.json) | [2:46:01.420](cuts/X13.cut.json) | 289 · S13E29 | 653.631 | 289 · S13E29 | 677.154 |
| S00E27 · X14 | [0:41:29.521](songs/X14.cut.json) | [0:39:59.556](cuts/X14.cut.json) | 291 · S13E31 | 1259.630 | 292 · S13E32 | 2.336 |
| S00E37 · X24 | [1:01:06.788](songs/X24.cut.json) | [0:59:36.490](cuts/X24.cut.json) | 435 · S20E04 | 54.804 | 435 · S20E04 | 161.870 |
| S00E37 · X24 | [2:38:06.778](songs/X24.cut.json) | [2:36:36.480](cuts/X24.cut.json) | 440 · S20E09 | 25.530 | 440 · S20E09 | 56.269 |
| S00E38 · X25 | [0:40:36.185](songs/X25.cut.json) | [0:39:05.803](cuts/X25.cut.json) | 443 · S20E12 | 1262.138 | 444 · S20E13 | 118.660 |
| S00E38 · X25 | [2:37:31.685](songs/X25.cut.json) | [2:36:01.303](cuts/X25.cut.json) | 449 · S20E18 | 1264.300 | 450 · S20E19 | 126.793 |
| S00E39 · X26 | [1:19:22.387](songs/X26.cut.json) | [1:17:52.422](cuts/X26.cut.json) | 467 · S22E09 | 1245.121 | 468 · S22E10 | 1.004 |

[Back to the TV guide](README.md) · [Report a timing problem](../README.md#tell-me-what-needs-work)
