<h1 align="center">Leaf Cut</h1>

<p align="center">
  <a href="tv/README.md#season-1">Season 1</a> ·
  <a href="tv/README.md#season-2">Season 2</a> ·
  <a href="tv/README.md#specials">Specials</a> ·
  <a href="tv/README.md#full-viewing-order">Viewing order</a> ·
  <a href="tv/README.md#plex">Plex setup</a>
</p>

[![A rooftop overlooking the village at sunset](tv/art/background.jpg)](tv/README.md)

Leaf Cut turns the episodes you own into films you can watch in one sitting. It trims recaps and repeated footage so a fight can carry on across episode breaks. [FansCut](https://github.com/jhd3197/FansCut) builds each film on your computer. This repository contains the edit instructions, guides and artwork. You supply the video.

**Start in FansCut 0.1.24 or newer.** Open **Community**, paste `https://github.com/jhd3197/leaf` into search and press Enter. Pick a season or search by title. For the first five episodes, try **S01E01 · The Hidden Leaf**. [See how to make it](#make-it).

## TV edition

Pick any of **88 films** across two seasons and 41 specials. **With songs** keeps one opening and one closing per film from your own episodes. **Standard** skips most credits and keeps a few that were already part of the edit. Both use the same story scenes. The longest film runs **4:18:27** with songs.

| What to watch | Order | Films | With songs | Standard |
| --- | --- | ---: | ---: | ---: |
| Main story | [Season 1](tv/README.md#season-1) then [Season 2](tv/README.md#season-2) | 47 | 136 h 03 min | 133 h 48 min |
| Full journey | [Follow the playlist order](tv/README.md#full-viewing-order) with all 41 specials | 87 | 231 h 54 min | 227 h 38 min |
| One film | *The Reunion* · S02E05 · episodes 45–56 of the second series | 1 | 3 h 43 min | 3 h 40 min |

**Why 87 films on the full journey?** Skip S01E14, the short ending to Season 1. Three specials already include those scenes. The full journey covers all 720 source episodes. Both playlists can use the same files in [one Plex show](tv/README.md#plex).

## TV update

**43 films have new cuts.** Recipe `0.1.2-draft` trims 88 repeated passages, saving **1 h 15 min 26 s** on the full journey. In S01E08, for example, a question now plays once with its answer. Both song choices include the same fixes.

Already built a film? [Check its version](tv/README.md#updating-an-older-build) before rebuilding. Existing timelines keep their own edits. The [edit notes](tv/edits.md#replay-edit) give the new timestamps for both versions. FansCut 0.1.25 can [check for repeats across a whole film](tv/README.md#review-status) before it updates Plex.

<details>
<summary>Download either recipe for the 43 revised films</summary>

Choose a runtime to open that recipe. Time saved is relative to the previous TV release.

| TV slot | With songs | Standard | Time saved |
| --- | ---: | ---: | ---: |
| S01E03 | [1:50:33](tv/songs/N03.cut.json) | [1:48:58](tv/cuts/N03.cut.json) | 5 s |
| S01E04 | [3:18:38](tv/songs/N04.cut.json) | [3:15:32](tv/cuts/N04.cut.json) | 7 s |
| S01E05 | [3:46:46](tv/songs/N05.cut.json) | [3:43:39](tv/cuts/N05.cut.json) | 24 s |
| S01E08 | [3:52:49](tv/songs/N08.cut.json) | [3:51:18](tv/cuts/N08.cut.json) | 25 s |
| S01E11 | [3:32:35](tv/songs/N11.cut.json) | [3:29:31](tv/cuts/N11.cut.json) | 17 s |
| S01E12 | [3:08:50](tv/songs/N12.cut.json) | [3:05:46](tv/cuts/N12.cut.json) | 9 s |
| S01E13 | [2:37:37](tv/songs/N13.cut.json) | [2:34:31](tv/cuts/N13.cut.json) | 19 s |
| S02E01 | [2:28:37](tv/songs/S01.cut.json) | [2:25:37](tv/cuts/S01.cut.json) | 32 s |
| S02E02 | [3:05:58](tv/songs/S02.cut.json) | [3:02:58](tv/cuts/S02.cut.json) | 1 min 39 s |
| S02E03 | [4:18:27](tv/songs/S03.cut.json) | [4:15:27](tv/cuts/S03.cut.json) | 2 min 3 s |
| S02E04 | [3:41:53](tv/songs/S04.cut.json) | [3:38:53](tv/cuts/S04.cut.json) | 2 min 39 s |
| S02E05 | [3:42:56](tv/songs/S05.cut.json) | [3:39:56](tv/cuts/S05.cut.json) | 4 min 11 s |
| S02E06 | [3:29:32](tv/songs/S06.cut.json) | [3:26:31](tv/cuts/S06.cut.json) | 46 s |
| S02E07 | [2:07:16](tv/songs/S07.cut.json) | [2:04:15](tv/cuts/S07.cut.json) | 6 min 28 s |
| S02E08 | [2:36:09](tv/songs/S08.cut.json) | [2:33:09](tv/cuts/S08.cut.json) | 51 s |
| S02E09 | [1:53:48](tv/songs/S09.cut.json) | [1:50:48](tv/cuts/S09.cut.json) | 2 min 46 s |
| S02E11 | [3:08:24](tv/songs/S11.cut.json) | [3:05:24](tv/cuts/S11.cut.json) | 2 min 3 s |
| S02E12 | [3:34:59](tv/songs/S12.cut.json) | [3:31:59](tv/cuts/S12.cut.json) | 44 s |
| S02E13 | [3:27:17](tv/songs/S13.cut.json) | [3:24:16](tv/cuts/S13.cut.json) | 2 min 33 s |
| S02E14 | [2:57:35](tv/songs/S14.cut.json) | [2:54:36](tv/cuts/S14.cut.json) | 1 min 5 s |
| S02E15 | [3:32:35](tv/songs/S15.cut.json) | [3:29:37](tv/cuts/S15.cut.json) | 3 min 55 s |
| S02E17 | [2:19:54](tv/songs/S17.cut.json) | [2:16:54](tv/cuts/S17.cut.json) | 10 s |
| S02E19 | [3:15:54](tv/songs/S19.cut.json) | [3:12:55](tv/cuts/S19.cut.json) | 2 min 27 s |
| S02E20 | [2:57:44](tv/songs/S20.cut.json) | [2:54:45](tv/cuts/S20.cut.json) | 1 min 17 s |
| S02E21 | [2:19:26](tv/songs/S21.cut.json) | [2:16:27](tv/cuts/S21.cut.json) | 21 s |
| S02E22 | [2:34:56](tv/songs/S22.cut.json) | [2:31:56](tv/cuts/S22.cut.json) | 3 min 41 s |
| S02E23 | [3:53:34](tv/songs/S23.cut.json) | [3:50:35](tv/cuts/S23.cut.json) | 1 min 26 s |
| S02E24 | [2:39:20](tv/songs/S24.cut.json) | [2:36:21](tv/cuts/S24.cut.json) | 16 s |
| S02E25 | [2:58:01](tv/songs/S25.cut.json) | [2:55:01](tv/cuts/S25.cut.json) | 59 s |
| S02E26 | [2:10:23](tv/songs/S26.cut.json) | [2:07:23](tv/cuts/S26.cut.json) | 3 min 38 s |
| S02E27 | [3:32:11](tv/songs/S27.cut.json) | [3:29:12](tv/cuts/S27.cut.json) | 2 min 30 s |
| S02E28 | [3:54:51](tv/songs/S28.cut.json) | [3:51:52](tv/cuts/S28.cut.json) | 5 min 51 s |
| S02E29 | [2:27:42](tv/songs/S29.cut.json) | [2:24:42](tv/cuts/S29.cut.json) | 31 s |
| S02E30 | [3:21:01](tv/songs/S30.cut.json) | [3:18:00](tv/cuts/S30.cut.json) | 8 min 50 s |
| S02E32 | [3:18:07](tv/songs/S32.cut.json) | [3:15:08](tv/cuts/S32.cut.json) | 20 s |
| S00E11 | [1:56:53](tv/songs/K.cut.json) | [1:53:47](tv/cuts/K.cut.json) | 18 s |
| S00E14 | [2:12:29](tv/songs/X01.cut.json) | [2:09:29](tv/cuts/X01.cut.json) | 25 s |
| S00E15 | [2:31:42](tv/songs/X02.cut.json) | [2:28:42](tv/cuts/X02.cut.json) | 1 min 5 s |
| S00E16 | [3:47:40](tv/songs/X03.cut.json) | [3:44:40](tv/cuts/X03.cut.json) | 1 min 35 s |
| S00E30 | [4:16:47](tv/songs/X17.cut.json) | [4:13:49](tv/cuts/X17.cut.json) | 35 s |
| S00E33 | [3:18:25](tv/songs/X20.cut.json) | [3:15:25](tv/cuts/X20.cut.json) | 17 s |
| S00E34 | [3:18:24](tv/songs/X21.cut.json) | [3:15:25](tv/cuts/X21.cut.json) | 20 s |
| S00E37 | [3:13:19](tv/songs/X24.cut.json) | [3:10:19](tv/cuts/X24.cut.json) | 4 min 31 s |

</details>

## What you need

- Your own episode files for the film you choose. The [TV guide](tv/README.md#build-one-film) shows which series and episodes to use.
- [FansCut](https://fanscut.com/install/) on your computer or server. Use 0.1.24 or newer to browse the TV films in Community. Plex is optional.
- Free space for the film and its temporary files. FansCut estimates both size and build time.

## Make it

1. Open **Leaf Cut** in **Community**. Choose **Season 1**, **Season 2** or **Specials**. You can also browse **Main story** or **Full journey** in viewing order.
2. Choose **With songs** or **Standard**, then select a film. Check the source episodes, preview the transitions and choose **Sound** if available. We timed the edits in English.
3. Check the estimate and choose **Make this movie**. FansCut builds only that film. For a [TV show in Plex](tv/README.md#plex), leave **Put it in Plex as a movie** unchecked and review the finished file outside your library.

**Older FansCut versions** open the long first volume in Community. To make one TV film, download its recipe from the [film guide](tv/README.md#build-one-film) and open it on the source show's page.

If an assistant is helping, give it the [agent guide](AGENTS.md) and your TV slot, such as `S01E05`.

## Tell me what needs work

[Report a problem](https://github.com/jhd3197/Leaf/issues) with the TV slot, song choice, recipe version, timestamp in the finished film and audio language. Describe what you noticed, such as a repeated line or a missing reaction. A written description is enough.

## More to watch

[Took](https://github.com/jhd3197/took) follows one book through three films. [Waltz](https://github.com/jhd3197/waltz) brings together 25 musical numbers in five short volumes. Explore more cuts in [FansCut Community](https://fanscut.com/community/).

## Fair play

Leaf Cut is an independent fan edit. The timings and notes are shared under [CC BY 4.0](LICENSE). The TV illustrations were made with AI assistance. Please keep video, audio, subtitles, frames and quoted dialogue from the shows out of this repository and its forks.

<a name="original-edition"></a><a name="watch-order"></a><a name="main-volumes"></a><a name="optional-side-stories"></a><a name="i--the-hidden-leaf"></a><a name="ii--the-chunin-trials"></a>
[![Back to FansCut](assets/back-to-fanscut.webp)](https://github.com/jhd3197/FansCut)

<sub><a href="ARCHIVE.md">Archive · Long cuts of the first series</a></sub>
