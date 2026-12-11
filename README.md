# Eldoria — The Shattered Marches

An original, interactive fantasy map for a tabletop RPG. Explore the realm, search its landmarks, and place personal pins for your own discoveries.

## Open the map

The public website is deployed from this repository with GitHub Pages. After the first deployment completes, find its address in **Settings → Pages** or in the `github-pages` deployment environment.

To preview locally, run a static web server from this folder:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Use the map

- Pan and zoom around the original illustrated map.
- Select a landmark in the folio or search by name/region to reveal its story.
- Choose **Add a personal pin**, then click the map to mark a secret or encounter.
- Personal pins are stored in that browser only. The shared map and its built-in landmarks are the same for everyone.

## Customize the setting

Edit the `landmarks` array in `index.html` to change landmark names, stories, and map positions. Coordinates use the `eldoria.svg` canvas: `x` runs from 0 to 1600 left-to-right, and `y` runs from 0 to 1000 top-to-bottom. Replace `eldoria.svg` with your own map artwork at the same path and dimensions to keep the overlay aligned.

This is an original fantasy setting and illustration, not a map from a specific published RPG.