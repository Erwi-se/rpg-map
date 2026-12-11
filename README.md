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
- Filter stored coordinates by category; the coordinate picker and search suggestions follow that filter. Choose a coordinate from the list, or search by name, category, ID, or map position. Suggestions show each coordinate's category and position.
- Map entries are loaded from `coordinates.json`. Edit that file to add, change, or remove entries.
- Map coordinates use the image's native system: x from 0 to 1443 left-to-right and y from 0 to 1155 top-to-bottom.
- The `type` field classifies entries internally as **Zone**, **Individual**, or **Group**; it is not shown on the map or offered as a filter.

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

Coordinates use the `map.png` canvas: `x` runs from 0 to 1443 left-to-right, and `y` runs from 0 to 1155 top-to-bottom. Replace `map.png` with map artwork at the same path and dimensions to keep the overlay aligned.