# TV edition edit notes

[Film guide](README.md) · [Episode map](episodes.json) · [Revised timestamps](#replay-edit) · [Original volumes](../README.md#watch-order)

**Spoilers ahead.** These notes describe how the TV films use the source episodes. The original long volumes keep their own timings. For a scene code such as `46A`, use the scene guide linked from the [original tables](../README.md#main-volumes).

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

## Replay edit

**0.1.1-draft** removes 62 repeated passages from [34 TV films](../README.md#tv-update). That shortens the full journey by 35 min 23 s. We compared the picture and English audio at the revised joins. The results depend on the timing of your own episode files.

| Group | Revised films | Repeated passages removed |
| --- | ---: | ---: |
| Season 1 | 4 | 8 |
| Season 2 | 21 | 43 |
| Specials | 9 | 11 |

### Reading the timestamps

- **TV slot · ID** identifies the finished film and links to its recipe. **Join** is the time in the revised film. Start a few seconds earlier to hear the transition.
- **Source out** and **Source in** are seconds from the start of the outgoing and incoming source episodes. The source codes use aired numbering. When the same scene appears on both sides, the edit skips a passage within that scene.
- **Example** · In [S01E05](cuts/N05.cut.json), the join at `2:31:15.491` skips from `1014.687` to `1023.279` in source `S02E11`. The next fight edit is at `2:34:13.753`. These are times before encoding, so a player can differ by a frame.

The sound fades briefly on each side of a join. Longer existing fades stay in place. Changed boundaries omit old synchronization fingerprints. Check these points manually if your files come from a different release.

### Two picture cuts that lead the sound

The table gives the **audio** times for these two joins.

- **[S02E06 · S06](cuts/S06.cut.json)** cuts the picture 134 ms earlier to remove four stray frames. The picture jumps from 82.882 to 200.743 in source S04E07 while the outgoing sound finishes.
- **[S02E13 · S13](cuts/S13.cut.json)** matches two close-ups to avoid a black gap. For the last 1.256 seconds of S08E14, the picture comes from 78.741–79.997 in S08E15. The sound continues until 1206.960 in S08E14. Both tracks then resume at 170.003 in S08E15 after the opening.

### All 62 joins

| TV slot · ID | Join | Outgoing scene | Source out | Incoming scene | Source in |
| --- | ---: | --- | ---: | --- | ---: |
| [S01E04](cuts/N04.cut.json) · N04 | 2:47:02.064 | 36B · S02E01 | 642.031 | 36B · S02E01 | 651.874 |
| [S01E05](cuts/N05.cut.json) · N05 | 0:42:49.486 | 40B · S02E05 | 681.265 | 40B · S02E05 | 697.740 |
| [S01E05](cuts/N05.cut.json) · N05 | 1:09:47.807 | 41C · S02E06 | 1264.511 | 42B · S02E07 | 168.166 |
| [S01E05](cuts/N05.cut.json) · N05 | 2:31:15.491 | 46A · S02E11 | 1014.687 | 46A · S02E11 | 1023.279 |
| [S01E05](cuts/N05.cut.json) · N05 | 2:34:13.753 | 46B · S02E11 | 1261.768 | 47A · S02E12 | 202.961 |
| [S01E05](cuts/N05.cut.json) · N05 | 3:00:02.343 | 48A · S02E13 | 721.563 | 48A · S02E13 | 733.575 |
| [S01E08](cuts/N08.cut.json) · N08 | 2:17:54.844 | 75B · S02E40 | 1266.054 | 76B · S02E41 | 105.979 |
| [S01E09](cuts/N09.cut.json) · N09 | 0:26:09.069 | 82A · S02E47 | 539.629 | 82A · S02E47 | 543.133 |
| [S00E03](cuts/C.cut.json) · C | 0:47:51.580 | 138A · S04E07 | 625.132 | 138A · S04E07 | 638.062 |
| [S02E01](cuts/S01.cut.json) · S01 | 0:18:29.543 | 1 · S01E01 | 1199.574 | 2 · S01E02 | 30.535 |
| [S02E01](cuts/S01.cut.json) · S01 | 0:38:31.311 | 3 · S01E03 | 116.260 | 3 · S01E03 | 221.065 |
| [S02E01](cuts/S01.cut.json) · S01 | 0:47:02.856 | 3 · S01E03 | 732.610 | 3 · S01E03 | 750.028 |
| [S02E01](cuts/S01.cut.json) · S01 | 0:57:29.275 | 4 · S01E04 | 170.037 | 4 · S01E04 | 325.492 |
| [S02E01](cuts/S01.cut.json) · S01 | 1:33:44.157 | 6 · S01E06 | 175.578 | 6 · S01E06 | 293.896 |
| [S02E02](cuts/S02.cut.json) · S02 | 1:14:24.393 | 12 · S01E12 | 1206.210 | 13 · S01E13 | 27.260 |
| [S02E02](cuts/S02.cut.json) · S02 | 2:46:57.907 | 17 · S01E17 | 1206.070 | 18 · S01E18 | 148.015 |
| [S02E03](cuts/S03.cut.json) · S03 | 0:18:37.113 | 19 · S01E19 | 1207.070 | 20 · S01E20 | 51.385 |
| [S02E03](cuts/S03.cut.json) · S03 | 0:36:20.680 | 20 · S01E20 | 1204.975 | 21 · S01E21 | 26.135 |
| [S02E03](cuts/S03.cut.json) · S03 | 1:12:50.503 | 22 · S01E22 | 1188.868 | 23 · S01E23 | 47.131 |
| [S02E03](cuts/S03.cut.json) · S03 | 1:40:12.612 | 24 · S01E24 | 664.217 | 24 · S01E24 | 703.056 |
| [S02E04](cuts/S04.cut.json) · S04 | 2:10:15.945 | 39 · S02E07 | 1206.410 | 40 · S02E08 | 52.353 |
| [S02E04](cuts/S04.cut.json) · S04 | 2:46:38.499 | 41 · S02E09 | 1207.410 | 42 · S02E10 | 145.980 |
| [S02E05](cuts/S05.cut.json) · S05 | 0:55:51.228 | 47 · S02E15 | 1207.410 | 48 · S02E16 | 16.016 |
| [S02E06](cuts/S06.cut.json) · S06 | 1:53:02.788 | 78 · S04E07 | 83.016 | 78 · S04E07 | 200.877 |
| [S02E07](cuts/S07.cut.json) · S07 | 0:25:42.000 | 84 · S04E13 | 515.980 | 84 · S04E13 | 551.647 |
| [S02E09](cuts/S09.cut.json) · S09 | 0:37:43.116 | 123 · S06E11 | 27.945 | 123 · S06E11 | 134.922 |
| [S02E09](cuts/S09.cut.json) · S09 | 0:56:30.864 | 123 · S06E11 | 1262.670 | 124 · S06E12 | 48.198 |
| [S02E11](cuts/S11.cut.json) · S11 | 0:56:30.991 | 136 · S06E24 | 1185.251 | 137 · S06E25 | 59.457 |
| [S02E11](cuts/S11.cut.json) · S11 | 1:01:14.543 | 137 · S06E25 | 343.009 | 137 · S06E25 | 465.632 |
| [S02E11](cuts/S11.cut.json) · S11 | 1:33:13.698 | 138 · S06E26 | 1267.400 | 139 · S06E27 | 49.679 |
| [S02E11](cuts/S11.cut.json) · S11 | 2:11:39.907 | 140 · S06E28 | 1268.400 | 141 · S06E29 | 60.257 |
| [S02E11](cuts/S11.cut.json) · S11 | 2:48:37.158 | 142 · S06E30 | 1190.088 | 143 · S06E31 | 48.343 |
| [S02E13](cuts/S13.cut.json) · S13 | 0:29:39.821 | 164 · S08E13 | 754.295 | 164 · S08E13 | 765.557 |
| [S02E13](cuts/S13.cut.json) · S13 | 0:55:36.966 | 165 · S08E14 | 1206.960 | 166 · S08E15 | 170.003 |
| [S02E13](cuts/S13.cut.json) · S13 | 2:47:52.367 | 173 · S08E22 | 1206.330 | 174 · S08E23 | 15.511 |
| [S02E14](cuts/S14.cut.json) · S14 | 0:19:36.260 | 197 · S10E01 | 1265.975 | 198 · S10E02 | 55.678 |
| [S02E15](cuts/S15.cut.json) · S15 | 0:41:33.997 | 208 · S10E12 | 137.888 | 208 · S10E12 | 241.992 |
| [S02E19](cuts/S19.cut.json) · S19 | 2:36:58.877 | 269 · S13E09 | 9.427 | 269 · S13E09 | 48.466 |
| [S02E20](cuts/S20.cut.json) · S20 | 1:10:35.485 | 275 · S13E15 | 800.975 | 275 · S13E15 | 814.489 |
| [S02E21](cuts/S21.cut.json) · S21 | 0:41:50.552 | 298 · S14E03 | 160.035 | 298 · S14E03 | 270.187 |
| [S02E23](cuts/S23.cut.json) · S23 | 0:19:30.504 | 322 · S15E02 | 1260.510 | 323 · S15E03 | 38.124 |
| [S02E23](cuts/S23.cut.json) · S23 | 1:35:28.134 | 333 · S15E13 | 1262.340 | 334 · S15E14 | 120.423 |
| [S02E25](cuts/S25.cut.json) · S25 | 1:37:53.081 | 366 · S17E05 | 1265.098 | 367 · S17E06 | 11.260 |
| [S02E26](cuts/S26.cut.json) · S26 | 0:19:25.999 | 371 · S17E10 | 1256.006 | 372 · S17E11 | 125.961 |
| [S02E26](cuts/S26.cut.json) · S26 | 0:57:57.894 | 373 · S17E12 | 1264.350 | 374 · S17E13 | 153.445 |
| [S02E27](cuts/S27.cut.json) · S27 | 0:58:36.975 | 380 · S17E19 | 1259.801 | 381 · S17E20 | 74.531 |
| [S02E27](cuts/S27.cut.json) · S27 | 1:36:32.914 | 382 · S17E21 | 1264.970 | 383 · S17E22 | 133.133 |
| [S02E27](cuts/S27.cut.json) · S27 | 2:14:59.134 | 384 · S17E23 | 1265.220 | 385 · S17E24 | 166.042 |
| [S02E27](cuts/S27.cut.json) · S27 | 2:33:18.602 | 385 · S17E24 | 1265.510 | 386 · S17E25 | 107.316 |
| [S02E28](cuts/S28.cut.json) · S28 | 2:21:13.726 | 419 · S19E06 | 1264.720 | 420 · S19E07 | 133.424 |
| [S02E28](cuts/S28.cut.json) · S28 | 3:38:48.966 | 425 · S19E12 | 1263.558 | 426 · S19E13 | 128.669 |
| [S02E32](cuts/S32.cut.json) · S32 | 0:39:07.227 | 485 · S22E27 | 1263.390 | 486 · S22E28 | 101.018 |
| [S00E14](cuts/X01.cut.json) · X01 | 0:55:45.779 | 59 · S03E06 | 1200.098 | 60 · S03E07 | 17.480 |
| [S00E18](cuts/X05.cut.json) · X05 | 0:38:13.471 | 145 · S07E02 | 1265.108 | 146 · S07E03 | 48.467 |
| [S00E24](cuts/X11.cut.json) · X11 | 0:19:34.885 | 257 · S12E15 | 1264.850 | 258 · S12E16 | 30.280 |
| [S00E26](cuts/X13.cut.json) · X13 | 2:46:01.420 | 289 · S13E29 | 653.631 | 289 · S13E29 | 677.154 |
| [S00E27](cuts/X14.cut.json) · X14 | 0:39:59.556 | 291 · S13E31 | 1259.630 | 292 · S13E32 | 2.336 |
| [S00E37](cuts/X24.cut.json) · X24 | 0:59:36.490 | 435 · S20E04 | 54.804 | 435 · S20E04 | 161.870 |
| [S00E37](cuts/X24.cut.json) · X24 | 2:36:36.480 | 440 · S20E09 | 25.530 | 440 · S20E09 | 56.269 |
| [S00E38](cuts/X25.cut.json) · X25 | 0:39:05.803 | 443 · S20E12 | 1262.138 | 444 · S20E13 | 118.660 |
| [S00E38](cuts/X25.cut.json) · X25 | 2:36:01.303 | 449 · S20E18 | 1264.300 | 450 · S20E19 | 126.793 |
| [S00E39](cuts/X26.cut.json) · X26 | 1:17:52.422 | 467 · S22E09 | 1245.121 | 468 · S22E10 | 1.004 |

[Back to the TV guide](README.md) · [Report a timing problem](../README.md#tell-me-what-needs-work)
