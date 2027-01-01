# UC Irvine Virtual Campus · 云逛 UCI

> An unofficial, fan-made 3D twin of the University of California, Irvine — built from real OpenStreetMap survey data, walkable in your browser.
> 一座用真实测绘数据搭起来的 UC Irvine 浏览器 3D 校园。校友作品，非官方。

**▶ Live demo: https://wenchensheng.github.io/uci-virtual-campus/**

Built by a UC Irvine alumnus (B.A. 2019) now living in Buffalo, NY — a way to walk the ring again from across the country.

## What's inside

- **1,131 buildings, 1,402 trees, 196 named buildings** — placed from OpenStreetMap data, not invented
- Walk the campus in **first or third person** (WASD + mouse on desktop, joystick on mobile)
- **Aldrich Park** at the center and **Ring Road** around it — UCI's circular layout, as it really is
- Day / dusk / night with lit windows, plus rain and jacaranda-bloom toggles
- Ring Road shuttle buses, pedestrians, cyclists — and the rabbits of Aldrich Park
- **Three enterable interiors**: the Langson Library reading room, a student-center food court, a physics lecture hall
- Bilingual landmark story cards with licensed real photos, and a five-stop **Alumni Memory Line** tour
- Big-map teleport, building search, and a photo mode with a UC Irvine frame

## Controls

- **Desktop**: click 开始漫游 (Start roaming) → WASD to walk, mouse to look. `Esc` or `P` releases the mouse. `V` switches first/third person, `K` switches 中文/English
- **Mobile**: on-screen joystick + drag to look

## Data & credits

- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the ODbL
- Ground and facade textures: [Poly Haven](https://polyhaven.com) (CC0)
- Landmark photos: Wikimedia Commons (CC licenses, credited in-app)
- Character animation measurements referenced from Quaternius' Universal Animation Library (CC0)

## Tech

Three.js in a single self-contained HTML file (~4 MB — no build step, no server, just open it). Pipeline: OSM extract → `campus.json` → procedural scene generation, with component-built landmarks (Langson Library, Engineering Tower, Ayala Science Library, the Student Center, Gateway Study Center, Aldrich Hall).

## Disclaimer

Unofficial fan work. Not affiliated with or endorsed by the University of California, Irvine. No official logos, crests, or mascot artwork are used; campus and building names are used descriptively only.