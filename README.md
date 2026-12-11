# Eldforge

## Open the map

The public website is deployed from this repository with GitHub Pages. After the first deployment completes, find its address in **Settings → Pages** or in the `github-pages` deployment environment.

To preview locally, run a static web server from this folder:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Use the map

- Pan and zoom around the original illustrated map.
- Add coordinates by entering a name, choosing a type and category, then selecting a location on the map.
- Coordinate types are **Zone** (Cave), **Individual** (Boss, Mentor, Quest NPC, Monster), and **Group** (Material).
- Search, open, and remove coordinates from the list. Coordinates are stored in that browser only.

## Customize the map

Coordinates use the `eldoria.svg` canvas: `x` runs from 0 to 1600 left-to-right, and `y` runs from 0 to 1000 top-to-bottom. Replace `eldoria.svg` with map artwork at the same path and dimensions to keep the overlay aligned.