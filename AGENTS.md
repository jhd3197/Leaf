# Leaf Cut guide for agents

[FansCut](https://github.com/jhd3197/FansCut) reads the viewer's own episode files and builds a new film from a JSON timeline. This repository supplies recipes, artwork and notes. Keep the viewer's source files intact. Don't look for episodes online or help to download them. Scene guides contain spoilers. Ask before discussing story details.

## Start with the TV edition

- **TV edition** covers both series. Start with the [TV guide](tv/README.md) and [episode map](tv/episodes.json). Each of the 88 films has its own JSON. Use this edition for a Leaf Cut TV slot, season, special or playlist.
- **Archived long cuts** cover the first series only. Use the [archive](ARCHIVE.md) for an existing Community import or a request for a long volume. [Volume I](fanscut.json) is the Community entry. Use the [main table](ARCHIVE.md#main-volumes) or [side table](ARCHIVE.md#optional-side-stories) for another volume. The [original watch order](ARCHIVE.md#watch-order) uses I–V for the main story, or I–IV and Sides A–H for all 220 episodes. Leave V out of the longer route because C and H include its ending. II–V and the side stories are drafts.

Names can overlap. For example, the TV film *The Hidden Leaf* uses five episodes and the original Volume I uses 19. Resolve the edition and ID before importing.

## Match a TV film

1. Find the row in `episodes` by `code` (such as `S02E05`) or `id` (`S05`). Resolve `recipe` and `poster` relative to `tv/`. Import the selected recipe file. The map is an index.
2. Match the source show by `tvdb_id`. First series **78857** (TMDB **46260**) supplies Season 1 and specials A–M. Second series **79824** supplies Season 2 and specials X01–X28. Both series start at episode 1. Use the recipe's aired `sources` keys to check the library. Use the TV slot only for the finished film.
3. For a playlist, sort the positive `main` or `full` positions numerically and omit zero. Main Story has 47 films including NE. Full Journey has 87 and omits NE because TV specials C, D and M include those scenes. Both playlists can reference the same files. The [full order](tv/README.md#full-viewing-order) includes the optional pause for Special A.

## Import and review

Follow the [FansCut agent guide](https://github.com/jhd3197/FansCut/blob/main/AGENTS.md). Use FansCut 0.1.18 or newer for the archived volumes. Version 0.1.23 or newer includes the pre-Plex review.

1. Find the source series key with `GET /api/library/series`. Send one timeline JSON to `POST /api/series/KEY/timelines`. In the app, open the source show and choose **Cuts → Open a cut file**.
2. Check `missing` in `GET /api/timelines/ID`. Resolve missing required files before building. A fresh import creates a new timeline. Leave existing custom edits intact.
3. Confirm the audio language. We timed the edits in English. FansCut can default to the first track. The **Sound** choice can affect future builds. If the viewer chooses English, the equivalent API setting is `{"render":{"language":"eng"}}` via `PUT /api/settings`.
4. If editions differ, use `POST /api/timelines/ID/sync` and inspect uncertain boundaries. Changed scenes and chapter cuts can lack fingerprints. Compare both picture and sound with the viewer's files.
5. Check `GET /api/timelines/ID/estimate` and get permission before building or adding anything to Plex. Each TV recipe creates one film. For a show, build outside watched folders, review the output, then follow the [Plex layout](tv/README.md#plex). The automatic movie option and the TV library are separate destinations.

## Update an existing TV edition

The [34 revised recipes](README.md#tv-update) use `0.1.1-draft`. The other 54 remain on `0.1.0-draft`. Check the version of the individual recipe before rebuilding. The [replay edit](tv/edits.md#replay-edit) records 62 changes. S06 and S13 intentionally advance picture without moving the audio cut. Review visible and audible transitions separately.

## Changing the cut

- A scene is an entry in `parts[0].segments`. For the archived long cuts, keep the code in `desc` and the linked outline in sync. Volume V uses an E before the scene letter to distinguish its shorter ending from C and H.
- A shot cut typically falls about 2 ms before the first frame. Keep English speech intact. Regenerate or remove stale `anchors` whenever a boundary moves.
- For TV changes, update the affected recipes, runtimes in `tv/episodes.json`, [film guide](tv/README.md) and [edit notes](tv/edits.md). Check route order, shared episode ranges and the 4 h 30 min limit.
- Keep video, sound, frames, subtitles and quoted dialogue from the shows out of this repository. Refer to the source series by number.
