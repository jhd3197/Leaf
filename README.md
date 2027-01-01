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

**Start with [The Hidden Leaf](tv/cuts/N01.cut.json).** The first five episodes become one 91-minute film. [Build it in FansCut](tv/README.md#build-one-film) or [pick another film](tv/README.md).

## TV edition

The two seasons and optional specials draw from 720 numbered episodes across two series. Each of the **88 recipes** makes one film. The longest runs **4:17:30**.

| What to watch | Order | Films | Runtime |
| --- | --- | ---: | ---: |
| Main story | [Season 1](tv/README.md#season-1) followed by [Season 2](tv/README.md#season-2) | 47 | 134 h 55 min |
| Full journey | [Follow the playlist order](tv/README.md#full-viewing-order) with all 41 specials | 87 | 228 h 54 min |
| One story | [The Reunion](tv/cuts/S05.cut.json) uses episodes 45–56 of the second series | 1 | 3 h 44 min |

**Why 87 films on the full journey?** Skip S01E14, the short ending to Season 1. Three specials already include those scenes. Both playlists can use the same files in [one Plex show](tv/README.md#plex).

## TV update

**0.1.1-draft** removes 62 repeated passages from 34 films, saving **35 min 23 s** across the full journey. We checked the new transitions with English audio. Two picture cuts happen slightly ahead of the sound to remove a stray shot and a black gap. [See the revised timestamps](tv/edits.md#replay-edit).

New builds from the current recipes include the changes. If you already built Leaf Cut, [reimport and rebuild](tv/README.md#updating-an-older-build) only the affected films you watch. The other 54 films are unchanged.

<details>
<summary>Download the 34 revised recipes by TV episode</summary>

**Season 1 · 4 films**

[S01E04](tv/cuts/N04.cut.json) · [S01E05](tv/cuts/N05.cut.json) · [S01E08](tv/cuts/N08.cut.json) · [S01E09](tv/cuts/N09.cut.json)

**Season 2 · 21 films**

[S02E01](tv/cuts/S01.cut.json) · [S02E02](tv/cuts/S02.cut.json) · [S02E03](tv/cuts/S03.cut.json) · [S02E04](tv/cuts/S04.cut.json) · [S02E05](tv/cuts/S05.cut.json) · [S02E06](tv/cuts/S06.cut.json) · [S02E07](tv/cuts/S07.cut.json) · [S02E09](tv/cuts/S09.cut.json) · [S02E11](tv/cuts/S11.cut.json) · [S02E13](tv/cuts/S13.cut.json) · [S02E14](tv/cuts/S14.cut.json) · [S02E15](tv/cuts/S15.cut.json) · [S02E19](tv/cuts/S19.cut.json) · [S02E20](tv/cuts/S20.cut.json) · [S02E21](tv/cuts/S21.cut.json) · [S02E23](tv/cuts/S23.cut.json) · [S02E25](tv/cuts/S25.cut.json) · [S02E26](tv/cuts/S26.cut.json) · [S02E27](tv/cuts/S27.cut.json) · [S02E28](tv/cuts/S28.cut.json) · [S02E32](tv/cuts/S32.cut.json)

**Specials · 9 films**

[S00E03](tv/cuts/C.cut.json) · [S00E14](tv/cuts/X01.cut.json) · [S00E18](tv/cuts/X05.cut.json) · [S00E24](tv/cuts/X11.cut.json) · [S00E26](tv/cuts/X13.cut.json) · [S00E27](tv/cuts/X14.cut.json) · [S00E37](tv/cuts/X24.cut.json) · [S00E38](tv/cuts/X25.cut.json) · [S00E39](tv/cuts/X26.cut.json)

</details>

## What you need

- Your own episode files for the film you choose. The [TV guide](tv/README.md#build-one-film) shows which series and episodes to use.
- [FansCut](https://fanscut.com/install/) on your computer or server. Version [0.1.23](https://github.com/jhd3197/FansCut/releases/tag/v0.1.23) or newer can flag repeated scenes before updating Plex. Plex is optional.
- Free space for the film and its temporary files. FansCut estimates both size and build time.

## Make it

1. Choose a film from [Season 1](tv/README.md#season-1), [Season 2](tv/README.md#season-2) or [Specials](tv/README.md#specials). Download its **Recipe** as a raw JSON file. The [episode map](tv/episodes.json) lists the viewing order.
2. On the matching source show's page in FansCut, choose **Cuts → Open a cut file** and select the JSON. Check the episode list and audio language. We timed the edits in English.
3. Preview the joins and check the estimate. To set up one show with seasons, follow the [Plex guide](tv/README.md#plex) before starting the build.

If an assistant is helping, give it the [agent guide](AGENTS.md) and your TV slot, such as `S01E05`.

## Tell me what needs work

[Report a problem](https://github.com/jhd3197/Leaf/issues) with the TV slot, recipe version, timestamp in the finished film and audio language. Describe what you noticed, such as a repeated line or a missing reaction. A written description is enough.

## More to watch

[Took](https://github.com/jhd3197/took) follows one book through three films. [Waltz](https://github.com/jhd3197/waltz) brings together 25 musical numbers in five short volumes. Explore more cuts in [FansCut Community](https://fanscut.com/community/).

## Fair play

Leaf Cut is an independent fan edit. The timings and notes are shared under [CC BY 4.0](LICENSE). The TV illustrations were made with AI assistance. Please keep video, audio, subtitles, frames and quoted dialogue from the shows out of this repository and its forks.

<a name="original-edition"></a><a name="watch-order"></a><a name="main-volumes"></a><a name="optional-side-stories"></a><a name="i--the-hidden-leaf"></a><a name="ii--the-chunin-trials"></a>
<sub><a href="ARCHIVE.md">Archive · Long cuts of the first series</a> · FansCut Community still opens these cuts.</sub>

[![Back to FansCut](assets/back-to-fanscut.webp)](https://github.com/jhd3197/FansCut)
