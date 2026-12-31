# Leaf: a guide for AI agents

## What this is

- **For the TV edition**, start with [the TV guide](tv/README.md) and [episode map](tv/episodes.json). Each of the 88 films has a separate draft recipe. Read paths relative to `tv/`. Match the chosen source series by TVDB number 78857 or 79824. Follow `main` or `full` in numerical order and omit zero positions. Import a selected recipe from `tv/cuts/` in step 1 below. The episode map itself is an index. See [the edit notes](tv/edits.md) for changed and shared scenes.
- **For the original edition**, follow the guide below. The root `fanscut.json` still opens the original first volume.

- **Leaf is a cut made with FansCut.** The [watch order](README.md#watch-order) covers all 220 episodes. For the main story, use I–V. For every episode, use I–IV with Sides A–H in the order shown there. Skip V on that route because C and H include its scenes. II–V and A–H are drafts.
- **There is no video here.** [`fanscut.json`](fanscut.json) is a list of times: which episode, from which second to
  which second. [FansCut](https://github.com/jhd3197/FansCut) builds the movie from the person's own files, and only reads them.
- All scene guides contain spoilers. Ask before discussing them.

## Helping somebody watch it

Use only the episodes for the selected volume as files, and FansCut 0.1.18 or newer. The show is number 78857 on TVDB and
[46260 on TMDB](https://www.themoviedb.org/tv/46260/season/1). Don't look for the episodes online, and don't help to download them.

The app's own [guide for agents](https://github.com/jhd3197/FansCut/blob/main/AGENTS.md) has the steps for installing it and
showing it the files. Then:

1. Look up the chosen **Recipe** in the [main table](README.md#main-volumes) or [side table](README.md#optional-side-stories). Send just that JSON file to `POST /api/series/KEY/timelines`. `KEY` is the show's key in `GET /api/library/series`.
2. `GET /api/timelines/ID` has `missing`, the episodes FansCut didn't find. It has to be empty.
3. Ask which language they want. FansCut takes the first sound track, often the Japanese one. For English, send
   `{"render": {"language": "eng"}}` to `PUT /api/settings`. This counts for the next cuts too, so say so.
   On the cut's page it is the **Sound** menu.
4. If their files are another release than the author's, `POST /api/timelines/ID/sync` finds the cut points in them.
5. `GET /api/timelines/ID/estimate` says how long the build takes and how big it gets. Ask before you start it.

## Changing the cut

- A scene is an entry in `parts[0].segments`, with a code in `desc` that is also in the linked outline. Change both. V uses an E before the scene letter to distinguish its shorter ending from C and H.
- A cut point is about 2 ms before the first frame of a shot, and never inside a word of the English sound.
- After you move a cut point, its `anchors` are wrong. Make them again, or take them out.
- No video, sound, pictures, subtitles or quoted dialogue from the show in this repository.
- The show's name isn't written here, only its number.
