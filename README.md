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
- Filter stored coordinates by category, or search for a coordinate by name or category.
- Map entries are loaded from `coordinates.json`. Edit that file to add, change, or remove entries.
- The coordinate-system selector currently supports the map's native coordinate system: x from 0 to 1600 left-to-right and y from 0 to 1000 top-to-bottom.
- Coordinate marker types classify entries as **Zone** (Cave), **Individual** (Boss, Mentor, Quest NPC, Monster), or **Group** (Material); users do not filter by this internal type.

Each entry requires a unique `id`, `name`, `type`, `category`, and map position (`x`, `y`). For example:

```json
[
  {
    "id": "west-cave",
    "name": "West Cave",
    "type": "zone",
    "category": "Cave",
    "x": 360,
    "y": 420
  }
]
```

Allowed types and categories are: `zone` / `Cave`, `individual` / `Boss`, `Mentor`, `Quest NPC`, or `Monster`, and `group` / `Material`.

## Customize the map

Coordinates use the `eldoria.svg` canvas: `x` runs from 0 to 1600 left-to-right, and `y` runs from 0 to 1000 top-to-bottom. Replace `eldoria.svg` with map artwork at the same path and dimensions to keep the overlay aligned.