# Spectrum 128K

eXeLearning style plus an example unit about *el ciclo del agua*.

- `theme/` is the source of the style and the only thing in the release ZIP. The repo root is the
  example: an unzipped ELPX that `github-proxy.exelearning.dev` zips on demand. There is no committed
  `.elpx`.
- Style changes go in `theme/style.css` and `theme/style.js`. Reload the page served from the repo
  root (`python3 -m http.server`); there is no build step.
- Never edit `libs/`, `idevices/`, `html/`, `index.html` or `content.xml` by hand: each export
  replaces them.
- Do not change eXeLearning or the other style repositories to fix this one.
- To try the style in the app, symlink it and run `make up-local` there. Never commit the symlink:
  `ln -s "$PWD/theme" /path/to/exelearning/public/files/perm/themes/base/spectrum128k`
- The theme contract (`config.xml`, `style.css`, `screenshot.png`, icon names) is enforced by
  `src/shared/parsers/theme-parser.ts` in eXeLearning. An icon's file name without extension is what
  projects store in `<iconName>`, so renaming one breaks existing content.

## What a refactor must keep

- Rainbow stripes on every surface, driven by `--stripe-gradient`. Body classes choose the preset:
  128K by default, `spectrum-stripes-48k` or `spectrum-stripes-mono`.
- Paper and dark modes through `html.exe-dark-mode`.
- CRT scanlines (`body.spectrum-scanlines`, on by default), independent of the dark mode.
- Pixel font in titles and controls only, or everywhere with `body.spectrum-pixel-all`.
- Tape-loading intro once per session, which the tweaks panel can replay.
- Tweaks panel (`#spectrumTweaks`). Its gear sits at the end of the top bar, or inside
  `.package-header` in single-page exports.
- Top-bar buttons drawn as coloured cassette keys, and previous / next buttons with text from 768 px.

## Storage keys

Clear them before checking the visual state:

- `localStorage.exeSpectrumTweaks`: JSON with `scanlines`, `stripes` and `pixelAll`.
- `localStorage.exeDarkMode`: `on` for dark mode.
- `sessionStorage.exeSpectrumLoaderShown`: set once the loading intro has played.

## Regenerate the example

```bash
python3 scripts/build_water_cycle.py          # writes /tmp/water-cycle.elp
make -C /path/to/exelearning export-elpx FORMAT=elpx \
  INPUT=/tmp/water-cycle.elp OUTPUT=/tmp/water-cycle.elpx THEME=spectrum128k

cd /absolute/path/to/exelearning-style-spectrum128k   # check it before the rm
rm -rf content content.dtd content.xml html idevices index.html libs search_index.js
unzip -q -o /tmp/water-cycle.elpx -x "theme/*"   # never overwrite theme/

# Load the example-only "Edit with eXeLearning" link again (idempotent)
perl -0777 -pi -e 's#</head>#<script src="edit-in-exelearning.js" defer></script>\n</head># unless /edit-in-exelearning\.js/' index.html
perl -0777 -pi -e 's#</head>#<script src="../edit-in-exelearning.js" defer></script>\n</head># unless /edit-in-exelearning\.js/' html/*.html
```

- `build_water_cycle.py` reads the 11 source illustrations from a hard-coded `imagenes-generadas/`
  folder that is not in the repo. Without it the script only prints `WARN: missing` and the unit
  comes out with no images: fix `images_src` first.
- An agent's shell may reset its directory between calls. Run the `cd` and the `rm` in the same
  call: a previous session wiped another checkout this way.
- The edit link belongs to the published example only. It lives in `edit-in-exelearning.js`; never
  put it in `theme/`, or every resource exported with the style would show it. The release workflow
  fails if `style.js` or `style.css` mention `exe-open-exelearning`.

## Release

Push a `vX.Y.Z` tag. `release.yml` zips `theme/` as `spectrum128k.zip`, the name that the README links
to.

## Licences

Original content is CC0. VT323 and JetBrains Mono keep the OFL, and the bundled eXeLearning files keep
their own licences.
