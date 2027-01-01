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

Pick any of **88 films** across two seasons and 41 specials. **With songs** keeps one opening and one closing per film from your own episodes. **Standard** skips most credits and keeps a few that were already part of the edit. Both use the same story scenes. The longest film runs **4:20:30** with songs.

| What to watch | Order | Films | With songs | Standard |
| --- | --- | ---: | ---: | ---: |
| Main story | [Season 1](tv/README.md#season-1) then [Season 2](tv/README.md#season-2) | 47 | 137 h 09 min | 134 h 55 min |
| Full journey | [Follow the playlist order](tv/README.md#full-viewing-order) with all 41 specials | 87 | 233 h 10 min | 228 h 54 min |
| One film | *The Reunion* · S02E05 · episodes 45–56 of the second series | 1 | 3 h 47 min | 3 h 44 min |

**Why 87 films on the full journey?** Skip S01E14, the short ending to Season 1. Three specials already include those scenes. The full journey covers all 720 source episodes. Both playlists can use the same files in [one Plex show](tv/README.md#plex).

## TV update

**0.1.1-draft** removes 62 repeated passages from 34 films, saving **35 min 23 s** across the full journey. We checked these 62 joins in Standard with English audio. The added opening and closing timings still need a [viewing and listening pass](tv/README.md#review-status). Two picture cuts happen slightly ahead of the sound to remove a stray shot and a black gap. [See the revised timestamps](tv/edits.md#replay-edit).

Both versions include these changes. If you already built Leaf Cut, [reimport and rebuild](tv/README.md#updating-an-older-build) only the affected films you watch. The other 54 Standard recipes are unchanged.

<details>
<summary>Download the 34 revised Standard recipes by TV episode</summary>

**Season 1 · 4 films**

[S01E04](tv/cuts/N04.cut.json) · [S01E05](tv/cuts/N05.cut.json) · [S01E08](tv/cuts/N08.cut.json) · [S01E09](tv/cuts/N09.cut.json)

**Season 2 · 21 films**

[S02E01](tv/cuts/S01.cut.json) · [S02E02](tv/cuts/S02.cut.json) · [S02E03](tv/cuts/S03.cut.json) · [S02E04](tv/cuts/S04.cut.json) · [S02E05](tv/cuts/S05.cut.json) · [S02E06](tv/cuts/S06.cut.json) · [S02E07](tv/cuts/S07.cut.json) · [S02E09](tv/cuts/S09.cut.json) · [S02E11](tv/cuts/S11.cut.json) · [S02E13](tv/cuts/S13.cut.json) · [S02E14](tv/cuts/S14.cut.json) · [S02E15](tv/cuts/S15.cut.json) · [S02E19](tv/cuts/S19.cut.json) · [S02E20](tv/cuts/S20.cut.json) · [S02E21](tv/cuts/S21.cut.json) · [S02E23](tv/cuts/S23.cut.json) · [S02E25](tv/cuts/S25.cut.json) · [S02E26](tv/cuts/S26.cut.json) · [S02E27](tv/cuts/S27.cut.json) · [S02E28](tv/cuts/S28.cut.json) · [S02E32](tv/cuts/S32.cut.json)

**Specials · 9 films**

[S00E03](tv/cuts/C.cut.json) · [S00E14](tv/cuts/X01.cut.json) · [S00E18](tv/cuts/X05.cut.json) · [S00E24](tv/cuts/X11.cut.json) · [S00E26](tv/cuts/X13.cut.json) · [S00E27](tv/cuts/X14.cut.json) · [S00E37](tv/cuts/X24.cut.json) · [S00E38](tv/cuts/X25.cut.json) · [S00E39](tv/cuts/X26.cut.json)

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
