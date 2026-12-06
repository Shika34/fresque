# HANDOFF

Fresque, an Omarchy wallpaper plugin. State of the work on 2026-11-13.

## 1. Objective and context

A bar widget and a rotation service that put a wallpaper on the desktop and change it on their own. Published as `io.github.shika34.fresque`, repository `https://github.com/Shika34/fresque`, listing `https://omarchyplugins.com/plugin.html?id=io.github.shika34.fresque`.

Promise: wallpapers worth looking at, nothing to configure. Seven sources with no API key, a theme filter, favorites, a capped local library, thirteen languages.

Current phase: **published and verified**. Marketplace snapshot is `accb916` (version 2.4.6); both review issues are closed with `approved-and-verified` (`#11668` listing, `#11843` security review). Recent work was security follow-ups from the reviewer, then rotation quality fixes from user reports. Nothing is pending on the marketplace side.

## 2. Current state and files

Working copy `/home/mitch/Projects/fresque`, branch `main`, HEAD `accb916`, clean, equal to `origin/main`. Installed copy at `~/.config/omarchy/plugins/io.github.shika34.fresque` is a git clone of the same repository.

| File | Role |
|---|---|
| `bin/fresque` | The engine: sources, filters, library, rotation, state. Bash plus curl plus jq. |
| `Model.js` | Thirteen language tables (35 keys each), source/theme labels, formatting helpers. |
| `Panel.qml` | The panel: preview, credit, interval, themes, sources, favorites, actions, IPC target. |
| `BarWidget.qml` | The pill. Left click opens the panel, right click takes the next wallpaper. |
| `Service.qml` | Rotation timer, startup pass, no UI. |
| `manifest.json` | id `io.github.shika34.fresque`, version 2.4.6, kinds bar-widget and service. |
| `scripts/audit.sh` | Checks the invariants below. Run before every commit. |
| `README.md`, `LICENSE`, `docs/*.jpg`, `preview.png` | Listing assets. `docs/hero.jpg` is a real desktop capture. |

Runtime paths: settings `~/.config/omarchy/fresque.json` (schema 10), state `~/.local/state/fresque/` (`current.json`, `library.tsv`, `blocked.tsv`, `seen.tsv`, `staged.tsv`), library `~/Pictures/Fresque/` plus `Favorites/`, applied background through `~/.local/state/omarchy/current/background`.

Working today: seven sources (Bing, Wikimedia, NOIRLab, Omarchy, Konachan, Yande.re, Picsum), theme filter, favorites, LRU rotation, image shaping, thirteen languages, panel and pill, install from GitHub, marketplace listing.

Machine state at handoff: rotation 60 min, language `auto`, 17 favorites, 31 files in the library, 2654 ids in the history, `scripts/audit.sh` clean.

## 3. Validated decisions, do not reopen

- **Engine in Bash, surfaces in QML.** Dependencies: `bash`, `curl`, `jq`, and `magick` or `vips`. Nothing else.
- **Sources are fixed, not user extensible.** Quality over extensibility. Only keyless, non scraped endpoints. Wallhaven, NASA APOD, Pexels, Pixabay and the Unsplash API were rejected earlier for quality or for needing a key.
- **The renderer never opens a file a source wrote.** Download, then re-encode through a bounded tool into a JPEG at twice the screen at most, 50 MP and 12000 px ceilings. The library holds only files this plugin produced.
- **Format comes from the bytes, not the name** (`is_jpeg_file` reads `ffd8ff`). The published version named files after the URL, so a PNG can sit behind a `.jpg` name.
- **Every image tool runs under `bounded_tool`**: `ulimit -v 1 GiB`, `ulimit -t 25`, whether it measures or rewrites. Measuring allocates as much as rewriting.
- **Every HTTP reply is cut at a byte ceiling** with `head -c` at the pipe: JSON 8 MiB, image 64 MiB, probe 64 KiB. `--max-filesize` only refuses what a server announces.
- **No external number reaches shell arithmetic.** `dimension()` at every boundary, `pixels_ok()` for the budget.
- **No markup in a rendered string.** `singleLine` strips it in the model, `textFormat: Text.PlainText` in the panel, `plain_text()` on the way into the index and the state.
- **No `eval`, no `bash -c`.** HTTPS only, slugified ids, extension whitelist, size capped JSON.
- **State carries `shaped: true`**, written only where a picture was just shaped or produced, and the panel draws a preview only when that flag is true.
- **Rotation: unseen first, then least recently served.** `SEEN_KEEP=4000`, position in `seen.tsv` is the recency. An exhausted pool cycles instead of failing. A failed draw keeps the wallpaper on screen; favorites rotate only with `favoritesOnly`.
- **Weights follow what a source can add**: `bing=4 wikimedia=30 noirlab=5 omarchy=8 konachan=15 yandere=12 picsum=10`.
- **Schema migrations merge defaults over the old file**, clear the prepared pool and reshape the current wallpaper.
- **Thirteen languages**, one table per language in `Model.js`, labels read from a QML property (`strings`) rather than through a function call, so the panel never stays half translated.
- **Identity**: everything authored and pushed as `Shika34 <mmarchica@gmail.com>`, plugin id carries the account, no em dash in any delivered file.
- **Listing assets in English**, examples taken from the user's favorites.

## 4. Known issues and blockers

- **No open bug or review item.** `#11668` and `#11843` are closed, both `approved-and-verified`, snapshot `accb916`.
- **Residual, out of reach of the plugin:** at the first shell start after an upgrade, Omarchy's own background component may read the symlink before the service's startup pass lands, roughly 100 ms. It is the update step and the shell start, not the plugin.
- **Residual:** a local attacker who can already write to the state directory.
- **Do not reintroduce:** serving a favorite as a fallback for a failed draw (that was the reported loop, and it returned success so it was invisible), deciding a format from an extension, calling `magick` or `vipsheader` outside `bounded_tool`, relying on `--max-filesize` alone, rewriting the prepared pool on every settings change.
- **Testing trap:** `omarchy-restart-shell` can leave the previous process serving while a new one starts. Compare the `quickshell` PID before and after before concluding anything about QML changes.

## 5. Next immediate steps

1. `scripts/audit.sh` must print `audit: clean`, and `omarchy plugin validate .` must return 0, before any commit.
2. If the engine changes: test through the harness. Copy `bin/fresque` up to the line before `case "${1:-help}"`, `source` that copy, then call `candidates_<source>`, `choose_candidate`, `ensure_shaped` or `fetch_photo` directly. Follow with one real draw per source.
3. If the QML changes: `install -m 644 Panel.qml Service.qml "$P"`, restart the shell, then check the panel with a screenshot (preview, credit, seven source chips, actions) and the journal for QML errors.
4. Only if the user asks: add a `favoritesInRotation` setting so favorites take part in the normal rotation instead of only with `favoritesOnly`.
5. Only if the user asks: report the first-start race upstream to Omarchy. Suggestion: a shape check inside `omarchy-theme-bg-set`, or a hook plugins can run before the background is rendered.
6. Any change: bump `manifest.json`, commit as Shika34, push, then `git -C ~/.config/omarchy/plugins/io.github.shika34.fresque fetch && git -C ... reset --hard origin/main` so the machine runs what was tested.
