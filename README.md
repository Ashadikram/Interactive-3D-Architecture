<div align="center">

# Interactive 3D Architecture

**A 2D floor plan of a 30′ × 65′ home, rebuilt as a furnished 3D house you can explore in your browser.**

[![Live demo](https://img.shields.io/badge/Live_demo-2ea44f?style=for-the-badge)](https://ashadikram.github.io/Interactive-3D-Architecture/)
[![three.js r180](https://img.shields.io/badge/three.js-r180-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org)
[![WebGL 2](https://img.shields.io/badge/WebGL-2.0-990000?style=for-the-badge&logo=webgl&logoColor=white)](https://www.khronos.org/webgl/)
[![Blender Cycles](https://img.shields.io/badge/Blender-Cycles-E87D0D?style=for-the-badge&logo=blender&logoColor=white)](https://www.blender.org)
[![Build](https://img.shields.io/github/actions/workflow/status/Ashadikram/Interactive-3D-Architecture/jekyll-docker.yml?branch=main&style=for-the-badge&label=build)](https://github.com/Ashadikram/Interactive-3D-Architecture/actions/workflows/jekyll-docker.yml)

<a href="https://ashadikram.github.io/Interactive-3D-Architecture/">
  <img src="photo_front_day.jpg" alt="Rendered front view of the house: a brick wing covered in bougainvillea, a white patterned screen wall, a car in the covered parking and a glass-railed roof terrace above" width="100%">
</a>

<sub>Rendered in Blender Cycles · tap or click the picture to open the live 3D walkthrough</sub>

**[Live demo](https://ashadikram.github.io/Interactive-3D-Architecture/)** · [Features](#-features) · [Controls](#-controls) · [The house](#-the-house) · [How it was made](#-how-it-was-made) · [Run it locally](#-run-it-locally)

</div>

<br>

**Interactive 3D Architecture** turns a single architectural drawing into a place you can visit. Every wall, door, window, stair and piece of furniture was placed from the dimensions on the 2D plan. The house then got a street, a garden and neighbouring houses, plus lighting computed with a path tracer, so the real-time view stays close to an offline render, even on a phone.

<p align="center">
  <img src="poster_l.jpg" alt="Real-time view of the house from above the street corner, showing the garden, the roof terrace and the neighbouring houses" width="73%">&nbsp;
  <img src="poster_p.jpg" alt="The same real-time view framed for a phone screen" width="21%">
</p>
<p align="center"><sub>Real-time frames from the walkthrough, on a wide screen and on a phone</sub></p>

## ✨ Features

- 🏡 **Three ways to explore**: orbit the house on its street, lift the roof off for a doll's-house view of every furnished room, or step inside and walk around at eye level.
- 🌇 **Day and evening**: switch between soft daylight and dusk with the lamps on. The light was path-traced in Blender Cycles and baked in, so it looks rich without slowing the browser down.
- 👣 **Tap to walk**: tap a spot on the floor and you walk there, around furniture and through doorways, even up the stairs to the roof terrace.
- 🧭 **Jump to any room**: tap a room's name on the model, or pick it on the mini floor plan.
- 📐 **True to the drawing**: walls, openings, stairs and furniture follow the 2D plan, and the **Room sizes** button labels every room with its dimensions.
- 📱 **Made for phones**: touch controls, a layout that fits small screens, and a renderer that only draws when something changes, to save battery.
- ⚡ **Nothing to install**: a static site with no server and no build step. Devices without 3D graphics still get a picture of the house.

## 🎮 Controls

| Action | Phone and tablet | Mouse and keyboard |
| --- | --- | --- |
| Turn the house | Drag | Drag |
| Zoom | Pinch | Scroll |
| Change view | **Outside**, **Roof off** or **Walk inside** | Same buttons |
| Go to a room | Tap its name, or tap it on the floor plan | Click its name, or click it on the floor plan |
| Look around inside | Drag | Drag |
| Walk | Tap the floor | Click the floor, or <kbd>W</kbd> <kbd>S</kbd> / <kbd>↑</kbd> <kbd>↓</kbd> |
| Step sideways | — | <kbd>A</kbd> <kbd>D</kbd> |
| Turn on the spot | Drag | <kbd>Q</kbd> <kbd>E</kbd> / <kbd>←</kbd> <kbd>→</kbd> |
| Day or evening | Sun / moon button | Sun / moon button |
| Rendered photo | Picture button | Picture button |
| Close a panel | **Close** | <kbd>Esc</kbd> |

## 🏠 The house

A single-storey home on a 30′ × 65′ plot (1,950 sq ft), entered from the road on its short side.

| Plot | Bedrooms | Bathrooms | Parking | Roof |
| :---: | :---: | :---: | :---: | :---: |
| 30′ × 65′ | 3 | 2 baths, a toilet and a W.C. | 1 car, covered | Terrace, up an 18-step stair |

<details>
<summary><b>Room sizes from the drawing</b></summary>
<br>

| Space | Size |
| --- | --- |
| Drawing and dining | 15′-9″ × 23′-10″ |
| Bedroom 1 | 16′-7″ × 12′-6″ |
| Bedroom 2 | 16′-7″ × 13′-7½″ |
| Kids' bedroom | 12′-4½″ × 12′-1″ |
| Kitchen | 11′-6″ × 12′-6″ |
| Utility | 11′-6″ × 6′-0″ |
| Open-to-sky court | 9′-2½″ × 6′-0″ |
| Bath (rear) | 7′-0″ × 6′-0″ |
| Store | 7′-0″ × 5′-0″ |
| Puja | 5′-0″ × 5′-0″ |
| Toilet | 9′-0″ × 6′-0″ |
| Bath (front) | 5′-0″ × 6′-0″ |
| W.C. | 4′-6″ × 6′-0″ |
| Parking | 11′-6″ × 20′-9″ |

</details>

## 🧱 How it was made

Everything you see comes from that one drawing. Textures, plants, skies, furniture and even the car were generated in code for this project; no ready-made 3D assets were used.

```mermaid
flowchart TB
    subgraph offline ["Offline: Python + Blender"]
        direction LR
        A["<b>2D floor plan</b><br>(image)"] --> B["<b>Digitise</b><br>walls, openings,<br>stairs, furniture"]
        B --> C["<b>Model the scene</b><br>house, interiors,<br>garden, street"]
        C --> D["<b>Bake the light</b><br>path-traced in<br>Cycles, 3 setups"]
    end
    subgraph web ["In the browser: three.js"]
        direction LR
        E["<b>Load</b><br>mesh, lightmaps,<br>textures"] --> F["<b>Render</b><br>custom shaders,<br>on demand"]
        F --> G["<b>Explore</b><br>outside, roof off,<br>walk inside"]
    end
    offline --> web
```

### Under the hood

- **Baked global illumination**: daylight, daylight with the roof off, and evening with the lamps on were each path-traced in Cycles, denoised with Intel Open Image Denoise and stored as WebP lightmaps (15 in total). Small and curved parts keep their light per vertex. The viewer blends between setups as you switch view or time of day.
- **Reflections per room**: each main room has its own box-projected reflection probe, so floors, glass and metal reflect the space they are in.
- **Filmic colour**: AgX tone mapping, plus specular anti-aliasing so thin handles and railings don't sparkle.
- **Soft foliage**: leaves use alpha-to-coverage for clean, smooth edges.
- **Path finding**: tap-to-walk runs an A* search over a walkable grid of both levels (`nav.json`) that keeps clear of the walls.
- **Small download**: about 331,000 triangles and 130 materials in roughly 9 MB, with the geometry gzip-compressed and the images in WebP.

## 📁 Project structure

```text
Interactive-3D-Architecture/
├── index.html             page layout, controls and styles
├── app.js                 the viewer: three.js r180 + custom shaders, bundled
├── model.json             all geometry, gzip-compressed
├── manifest.json          materials and draw groups
├── nav.json               walkable grid for tap-to-walk
├── lm_<set>_<part>.webp   baked lightmaps (see below)
├── t_*.webp               textures: brick, wood, tiles, fabric, leaves …
├── sky_day.webp           sky for the day
├── sky_dusk.webp          sky for the evening
├── photo_front_day.jpg    path-traced render, shown in the photo viewer
├── poster_l.jpg           loading-screen pictures, wide screen and phone
├── poster_p.jpg
└── .github/workflows/
    └── jekyll-docker.yml  CI: builds the site with Jekyll on every push
```

Lightmap names: `<set>` is `A` (roof off), `D` (daylight) or `N` (evening); `<part>` is `int` (rooms), `furn` (furniture), `ext` (outside walls), `det` (details) or `site` (garden and street).

## 🚀 Run it locally

```bash
git clone https://github.com/Ashadikram/Interactive-3D-Architecture.git
cd Interactive-3D-Architecture
python3 -m http.server 8000
```

Then open **http://localhost:8000**. On Windows, use `python` instead of `python3`.

> [!NOTE]
> Double-clicking `index.html` won't work, because browsers stop pages opened from disk from loading the model files. Any local web server will do, for example `npx serve .`

You need a browser with WebGL 2; current versions of all major browsers have it.

## 🌐 Host your own copy

It's all static files, so GitHub Pages can serve it as it is:

1. Fork this repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two it's live at `https://<your-username>.github.io/Interactive-3D-Architecture/`.

## 📝 Notes and assumptions

The drawing gives room sizes, doors, windows and furniture, but not heights, finishes or surroundings. These were assumed:

- **Heights**: 10′-0″ ceilings, 7′-0″ doors and window heads, roof terrace at 10′-6″ (18 risers of 7″).
- **Look**: the front elevation, colours and materials, bathroom fittings, lamps, plants and décor.
- **Above the stairs**: the roof terrace and the stair tower over the stair marked UP.
- **Setting**: the street, the garden and the neighbouring houses.
- **Sun**: the plan has no north arrow, so the sun was placed to light the front.

## 🙏 Credits

- [three.js](https://threejs.org): 3D engine, © three.js authors, MIT License (bundled in `app.js`)
- [Blender](https://www.blender.org) and Cycles: modelling and light baking
- [Intel Open Image Denoise](https://www.openimagedenoise.org): lightmap denoising
- [esbuild](https://esbuild.github.io): bundling
- [Archivo](https://fonts.google.com/specimen/Archivo): typeface, served by Google Fonts

---

<div align="center">

<sub>Maintained by <a href="https://github.com/Ashadikram">Ashadikram</a> · If you like this project, consider giving it a ⭐</sub>

</div>
