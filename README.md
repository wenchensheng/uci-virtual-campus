# 云逛校园 · Virtual Campus

> An unofficial, fan-made 3D walk around the campus of the University of California, Irvine. Built on OpenStreetMap data, running in your browser.
> 一座用开放地图数据搭起来的 UC Irvine 浏览器 3D 校园。校友个人作品，非官方。

**▶ Live demo: https://wenchensheng.github.io/uci-virtual-campus/**

Built by a UC Irvine alumnus (B.A. 2019) now living in Buffalo, NY — a way to walk the ring again from across the country.

## What's inside

- **1,130 buildings (195 with names) and 1,407 trees** placed from OpenStreetMap; the eucalyptus groves in the park and the street trees were added by hand
- **Aldrich Park** in the middle and **Ring Road** around it, in first or third person
- **The way to lunch, as it really runs**: Langson Library, down the steps of Gateway Plaza, past the flag poles, over **Watson Bridge** and Campus Drive to University Center
- **A hot-air balloon** that lifts you more than a hundred metres over the campus; it hops over the roofs by itself and sets you down on open ground
- **Three more ways to get around**: skateboard, bicycle, and a campus bus you can ride all the way round, seven stops
- **Every tree can be climbed**, about two thousand of them; twelve old oaks in the park have three branches to sit on
- **Irvine's own clock**: sun, moon and lit windows follow the real local time, or pick an hour; rain and jacaranda bloom on request
- **Morning sea fog** that lies on the roofs until noon, and a sea of cloud when the balloon comes out above it
- **Graduation season**: a gown, a group on the library steps, three, two, one, caps in the air, and the picture takes itself
- **Class is out**: at ten to the hour people pour out of the lecture halls and cross to the next one; from ten to four invented student clubs stand along Ring Road
- **A disc on the lawn**: walk up to the people throwing it and they throw to you too
- **The campus album**: twelve things worth photographing, each of which becomes a postcard
- **Three interiors**: the Langson Library reading room, a student-center food court, a physics lecture hall
- **Fifteen bilingual story cards**, eight with real photographs, and a six-stop **alumni memory walk**
- **One timed lap of the ring** through sixteen hoops, with separate records for board and bicycle
- People who stop to chat, and the rabbits of Aldrich Park
- Big map, building search, and a photo mode that marks every picture as unofficial
- Works on phones, upright or sideways

## Controls

| Key | What it does |
|---|---|
| `W A S D`, mouse | walk, look |
| `Shift` | run, or push harder on wheels |
| `Space` | jump; rings the bell on the bicycle |
| `E` | get on or off the bus, climb a tree, join a picture, throw the disc |
| `G` | hot-air balloon; again to land |
| `B` / `C` | skateboard / bicycle |
| `X` | stroll, and back to jogging |
| `F` | the story of the place you are at |
| `M` / `T` / `J` | big map / photo / campus album |
| `V` | first or third person |
| `1` `2` `3` | three fixed views |
| `K` | 中文 / English |
| `Tab` | menu |
| `P` or `Esc` | free the mouse |

In the balloon: `W A S D` drifts, `Space` rises, `Shift` sinks, `E` lands. On a phone: left stick to walk, drag to look, buttons on the right, everything else in the menu.

## Data and credits

- **Map**: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The derived data is inside the page (`window.CAMPUS`) and is offered under the same licence.
- **3D engine**: [three.js](https://threejs.org) r186, MIT. The licence text is at the top of the engine script.
- **Title lettering**: outlines from Noto Serif CJK, SIL Open Font License 1.1.
- **Character proportions**: measured against Quaternius' Universal Base Characters and Animation Library, CC0.
- **Photographs**, all from Wikimedia Commons, reduced in size:

| Story card | Author | Licence | Original |
|---|---|---|---|
| Langson Library | Mikejuinwind123 | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) | [file](https://commons.wikimedia.org/wiki/File:UC_Irvine,_Langson_Library.JPG) |
| Engineering Tower | Allyunion at English Wikipedia | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [file](https://commons.wikimedia.org/wiki/File:UC_Irvine_Engineering_Tower.jpg) |
| Science Library | GregsWikidContributions | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [file](https://commons.wikimedia.org/wiki/File:Ayala_Science_Library.jpg) |
| Student Center | SinisterLizard | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [file](https://commons.wikimedia.org/wiki/File:UCI_Student_Center.jpg) |
| Gateway Study Center | GregsWikidContributions | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [file](https://commons.wikimedia.org/wiki/File:UC_Irvine,_UCI_Libraries_Gateway_Study_Center.jpg) |
| Aldrich Hall | Mikejuinwind123 | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) | [file](https://commons.wikimedia.org/wiki/File:UC_Irvine,_Administration_Clock.JPG) |
| Aldrich Park | Florian Boyd | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) | [file](https://commons.wikimedia.org/wiki/File:Aldrich_Park,_UCI.jpg) |
| Bren Events Center | BirdKr at English Wikipedia | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) | [file](https://commons.wikimedia.org/wiki/File:UCI_Bren_Events_Center_Basketball_Court_2008.jpg) |

- **Facts in the stories** were checked on 1 January 2027 against the UC Irvine Libraries' *Anteater Chronicles* (special.lib.uci.edu), news.uci.edu, the Anteater Antics blog, the Aldrich Hall page of dfa.uci.edu, shuttle.uci.edu and the student paper *New University*. Memories are told as memories.
- Ideas about light, time of day and movement came from studying other campus simulators, Stanford Simulator first among them. No code or assets were taken from any of them.

## What is real and what is not

Positions and outlines of buildings, roads and trees come from the map. Heights are partly estimated. Roofs, steps, the bridge, the plazas and everything indoors are modelled by hand from photographs and memory, not surveyed. The bus is invented: its look and its timetable are not those of any real shuttle. Shop fronts, signs and the student clubs are invented too, and the graduation gowns are plain ones. The fog comes in every morning here; the real one is not so reliable.

## Tech

three.js in a single self-contained HTML file (about 4 MB): no build step, no server, just open it. The readable source is the last script in the page.

## Disclaimer

A personal fan project, free and without ads. It is not affiliated with, authorized or endorsed by the University of California or UC Irvine. The names of the university and its buildings are used only to say where things are. No seal, logo, mascot artwork or shop logo is used; the bronze anteater was modelled from the animal itself. The page collects no data, sets no cookies and asks no other site for anything; language, sound, lap records and postcards stay in your own browser.
