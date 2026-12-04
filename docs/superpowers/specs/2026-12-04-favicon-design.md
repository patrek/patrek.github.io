# Favicon for patrek.github.io

## Intent

Give the site a favicon that stands for Patrick himself: a developer and
architect known for thinking things through and giving good advice. It
carries the "Patrek" handle (Patrick + Star Trek, since about 1995) with a
subtle nod to space exploration and the Star Trek universe.

- **Goal:** recognizable in a browser tab at 16–32 px, sharp everywhere else.
- **Non-goal:** a full logo or brand kit.
- **Anti-goal:** copying Star Trek insignia (the Starfleet delta is a
  trademark, and a copy would read as a fan site rather than as Patrick).

## Chosen design: B3, "Star within, LCARS frame"

Picked from two rounds of candidates in the visual companion.

- A peach "P" (`#ffcc99`) with an orange four-point star (`#ff9900`) inside
  its bowl: the guiding star, for the person with the idea.
- An orange LCARS-style "elbow" (`#ff9900`) along the top and left, plus a
  lavender pill (`#cc99cc`) at the bottom left: the starship-console look.
- Black background, square with rounded corners (`rx=14` on a 64×64 grid).

## Approaches considered

1. **Full icon set (picked).** SVG for modern browsers, PNG fallback,
   Apple touch icon for phone home screens, `favicon.ico` for old browsers
   and RSS readers. Raster files are made once from the SVG.
2. **Ananke's single `favicon` param.** One file only: blurry on sharp
   screens, nothing for home screens.
3. **Generate rasters during the CI build.** Hugo can't rasterize SVG, so CI
   would need another tool for files that almost never change. Ruled out.

## Design

Files in `static/`, served from the site root:

| File | Size | Use |
|---|---|---|
| `favicon.svg` | vector | Chrome, Firefox, Edge tabs |
| `favicon-32.png` | 32×32 | browsers without SVG icon support |
| `apple-touch-icon.png` | 180×180 | iOS/Android home screen; full black square, no transparent corners (iOS rounds them itself) |
| `favicon.ico` | 16, 32, 48 | legacy browsers, feed readers asking for `/favicon.ico` |

`layouts/partials/head-additions.html` adds:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon-32.png" type="image/png" sizes="32x32">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

(written with `relURL`). Ananke's `favicon` param stays unset, so the theme
adds no second, competing link.

The rasters are generated with ImageMagick from `favicon.svg`; the exact
commands go in the implementation plan so they can be rerun if the SVG
changes.

`.superpowers/` (brainstorming mockups) is added to `.gitignore`.

## Left to the builder

- Exact ImageMagick flags for crisp edges at 16 and 32 px.
- Checking the icons render in the local Hugo server and in a production
  build before opening the PR.
