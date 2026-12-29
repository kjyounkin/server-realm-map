# Server Realm Map

A single-file, zero-dependency procedural fantasy map for visualizing a home server's project inventory. Topics become kingdoms, projects become settlements sized by session count, and lab folders become toggleable camps.

No build step, no bundler, no backend required — open it against your own JSON feed via `?data=<url>` or serve it statically to explore the included fictional demo dataset (`sample-inventory.json`).

## Features

- **Procedural cartography** rendered client-side from deterministic seeds:
  - Domain-warped elevation field with parchment raster texture
  - Marching-squares coastlines, sea ripples, and red dotted kingdom borders
  - Priority-flood river carving and lake basins
  - A* roads routed around high ridges with bridges where they cross rivers
  - Hatched mountain peaks, foothills, and ink forests
- **Deterministic placement:** a project stays in the same place as long as its topic and path stay the same.
- **Interactive controls:** drag to pan, scroll or pinch to zoom, search holdings, toggle lab camps, click a settlement to open its chronicle panel, and share direct `#path` links.
- **Live & static modes:** fetches `/api/inventory` by default and automatically falls back to `./sample-inventory.json` when hosted statically (e.g. GitHub Pages or `python3 -m http.server`).

## Quick Start

Serve the directory locally with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser. Since `/api/inventory` is not present on a static server, the map loads `sample-inventory.json` automatically and hides the `Dashboard` link.

To load a custom inventory file:

```
http://localhost:8000/?data=/path/to/your-inventory.json
```

## Map Key

| Symbol | Meaning |
| --- | --- |
| City | 15+ logged sessions |
| Town | 5–14 logged sessions |
| Village | 1–4 logged sessions |
| Hamlet | 0 logged sessions |
| Camp | Lab folder (no repo), toggled via **Camps (labs)** |
| Red roofs | At least one linked service is `"up"` or `"login"` |
| Faded with smoke | Every linked service is `"down"` |
| Pennant | Worked on within the last 3 days |

## JSON Schema

The map accepts a JSON object matching this shape:

```json
{
  "built": "2026-12-28T18:00:00Z",
  "realms": {
    "My Topic": "Custom Kingdom Name"
  },
  "topic_groups": [
    { "match": "docs|wiki|notes", "into": "Knowledge & Writing" }
  ],
  "projects": [
    {
      "path": "/srv/homelab/example-app",
      "name": "Example App",
      "description": "Short summary shown in the detail panel.",
      "topic": "Home Server & Infrastructure",
      "sessions": 12,
      "tools": ["claude"],
      "last": "2026-12-28",
      "latest_summary": "Latest chronicle entry.",
      "session_titles": ["Add health check endpoint"],
      "local": [{ "label": "Web UI", "url": "http://192.0.2.10:8080", "state": "up" }],
      "public": [{ "label": "app.example.com", "url": "https://app.example.com", "state": "login" }],
      "github": {
        "name": "example/example-app",
        "url": "https://github.com/example/example-app",
        "visibility": "public",
        "pushed": "2026-12-28"
      }
    }
  ],
  "labs": [
    {
      "path": "/srv/labs/scratch",
      "name": "scratch",
      "description": "Experiment without a repo.",
      "topic": "Home Server & Infrastructure",
      "sessions": 1,
      "tools": ["claude"],
      "last": "2026-12-20",
      "latest_summary": "Quick benchmark run.",
      "session_titles": ["Test baseline timing"],
      "local": [],
      "public": [],
      "github": null
    }
  ]
}
```

### Optional Customization Fields

- **`realms`**: Object mapping topic names to custom fantasy kingdom names (merged over built-in generic defaults; unmatched topics get a deterministic generated name).
- **`topic_groups`**: Array of `{ "match": "<regex>", "into": "<group name>" }` rules evaluated case-insensitively to merge multiple topics into a single kingdom.

## License

[MIT](LICENSE)
