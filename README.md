<div align="center">

<img src="docs/banner.svg" alt="Leonida — Interactive Map" width="100%">

# GTA VI · Interactive Map

**A little piece of Vice City, right in your browser.**

![Version](https://img.shields.io/badge/VERSION-1.3-ff91b4?style=for-the-badge&labelColor=24153d)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-ffc189?style=for-the-badge&logo=javascript&logoColor=24153d&labelColor=24153d)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-d98acb?style=for-the-badge&logo=leaflet&logoColor=white&labelColor=24153d)

[![Launch map](https://img.shields.io/badge/EXPLORE_LEONIDA-LIVE_MAP-ff91b4?style=for-the-badge&logo=vercel&logoColor=white&labelColor=24153d)](https://gta-vi-interactive-map.vercel.app/)

**[Launch the interactive map ↗](https://gta-vi-interactive-map.vercel.app/)**

*Unofficial fan-made map viewer · Built by [Karan Chavda](https://github.com/karan-chavda)*

[Explore features](#the-experience) · [Run locally](#get-behind-the-wheel) · [Technical design](#under-the-hood) · [Credits](#credits--disclaimer)

</div>

---

## The experience

An interactive, game-menu-inspired explorer for the community-reconstructed world of Leonida. The visual identity draws on Vice City's sunset palette while the map interface prioritizes legibility, fast navigation and a clutter-free experience.

| Feature | What it does |
| :--- | :--- |
| **Explore Leonida** | Pan and zoom through tiled map imagery, with day and night appearances. |
| **Find anything** | Search available locations by name, district, category and indexed metadata. |
| **Clean map, by default** | All location blip categories start disabled; select exactly what you want to see. |
| **Persistent selection** | Location details remain visible while you pan or zoom. |
| **Waypoints** | Drop a custom waypoint using the map or a location detail panel. |
| **Saved places** | Store favorites and waypoints locally in your browser. |
| **Resilient loading** | Alternate remote tile sources, a community vector fallback and explicit connection status. |

## Under the hood

Built with **HTML, CSS, vanilla JavaScript and Leaflet 1.9.4**, with no application framework or account required.

```mermaid
flowchart LR
    A[Browser / Leaflet] --> B[Tile loader]
    A --> C[Location index]
    B --> D[Primary provider]
    B --> E[Alternate provider]
    B --> F[Vector fallback]
    C --> G[Ranked search]
    G --> H[Selected marker]
    C --> I[Viewport marker budget]
    A --> J[Browser local storage]
```

### Engineering decisions

- **Independent search index:** category visibility never prevents searching available locations.
- **Marker lifecycle:** reuse existing markers, only render enabled locations near the viewport, avoid overlapping blips and cap the rendered location markers at 200.
- **Debounced interaction:** avoid unnecessary search and map rendering work.
- **Layered failure handling:** try alternate tiles, then community vector data; show a retry interface rather than invent geography.
- **Local persistence:** save theme, favorites and waypoint settings without a backend database.

No benchmarked FPS or production uptime claims are made.

## Get behind the wheel

```bash
git clone https://github.com/karan-chavda/gta-vi-interactive-map.git
cd gta-vi-interactive-map
python -m http.server 8000
```

Open **http://localhost:8000**. An internet connection is required for Leaflet and community map assets. The viewer can also run on a static HTTPS host. The public repository does not contain downloaded tiles or caches.

| Control | Action |
| :--- | :--- |
| Drag / Scroll | Pan / zoom |
| `/` | Focus search |
| Up / Down / Enter | Navigate and choose a search result |
| `W` or right-click | Set a waypoint |
| `Home` | Reset map |
| `Esc` | Dismiss selection / go back |

## Sunset palette

![Ink](https://img.shields.io/badge/INK-24153D-24153D?style=flat-square)
![Orchid](https://img.shields.io/badge/ORCHID-A54583-A54583?style=flat-square)
![Pink](https://img.shields.io/badge/PINK-FF91B4-FF91B4?style=flat-square)
![Peach](https://img.shields.io/badge/PEACH-FFC189-FFC189?style=flat-square)

The banner is original vector artwork, not an official Rockstar graphic.

## Credits & disclaimer

- [Open GTA 6 Map — fbritoferreira](https://github.com/fbritoferreira/gta6): primary community map and location sources; attribution is shown in the viewer.
- [GTADB contributors](https://github.com/rolux/gtadb.org) and [NoManPlay mirror](https://github.com/NoManPlay/gta6-map): alternate community map tiles.
- [Leaflet](https://leafletjs.com/): interactive mapping engine.
- Community map projects advertise [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); this does not establish permission for every game-derived image, screenshot or icon. Third-party assets remain on their source hosts and are not bundled in this repository.

This is an independent, non-commercial fan project. It is **not** the official GTA VI map or an official Rockstar Games product. Community reconstructions may be inaccurate or incomplete. Remote availability, cross-origin permissions and source asset rights remain external dependencies. The project does not imply endorsement or affiliation with Rockstar Games or Take-Two Interactive.

---

<div align="center">

**SEE YOU IN VICE CITY.**

<sub>Designed for the joy of building things on the web.</sub>

</div>
