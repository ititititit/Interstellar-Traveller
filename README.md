# 🚀 Stellar Traveller

**A browser-based space exploration game built on the real sky.** Fly between 9,000+ real stars from the Yale Bright Star Catalogue, drop into procedurally generated solar systems, orbit any planet or moon, and beam down to walk on worlds that are shaped by their real physical properties.

No install. No build step. No server. It's a single self-contained HTML file.

▶ **[Play it here](https://USERNAME.github.io/REPO/)** &nbsp;·&nbsp; 📦 **[Latest release](https://github.com/USERNAME/REPO/releases)**

<!-- Add screenshots to /docs and uncomment:
![Cockpit view](docs/cockpit.png)
![Surface view](docs/surface.png)
-->

---

## ✨ Features

### The real sky
- **9,041 real stars** from the Yale Bright Star Catalogue (via the HYG database), placed at their true 3D positions from parallax. Distances for stars without a parallax are estimated from spectral type and brightness.
- Stars are drawn with **true radii**, **true temperature-based colours** and **true apparent brightness** for wherever you are standing, so constellations change shape as you travel.
- **Our Solar System uses real data**: orbital elements, radii, masses, temperatures, axial tilts, day lengths and the major moons, all positioned for the current date.

### Procedural solar systems
- Every other star gets a **deterministic planetary system** generated from its catalogue number: the same star always has the same planets.
- Planet type, mass, radius, temperature and atmosphere are **estimated from the star's luminosity and orbital distance** (frost line, habitable zone, greenhouse effects).
- **Elliptical, inclined Keplerian orbits**, tilted rotation axes, rings, moons, and (on gas giants) storms like Jupiter's Great Red Spot.

### Flight
- **Cockpit view** with true-scale, true-perspective rendering of stars, planets and moons, orbit lines, and a dashed course line.
- **Fly to & orbit**: pick *any* body (star, planet or moon) and the autopilot flies there, slows down automatically near stars, and settles into orbit.
- **Manual control** with throttle from walking pace to many light-years per minute, plus full orbit controls (radius, speed, direction, tilt).
- **Star map** and a **system map** with pan, zoom and target tracking.
- **Scanner** that reveals size, mass, gravity, escape velocity, temperature, orbit, year, day length, axial tilt, seasons, composition and atmosphere.

### Beam down to the surface
- Procedurally generated terrain from each planet's characteristics, with a **curved horizon**, haze, and a round-world feel.
- **An authentic sky**: the real stars as seen from that system, the correct moons with correct phases, sibling planets, and a day/night cycle with a sky colour appropriate to the atmosphere (blue on Earth, butterscotch on Mars with blue sunsets, black and starry on airless worlds).
- **Water worlds** with waves and reflections, **methane lakes** on Titan, **lava fields**, ice plains and dunes.
- **Gas and ice giants**: fly over the cloud deck, then descend through the clouds into the dark, lightning-lit depths until the hull pressure limit.
- **Landmarks and ore deposits** with a compass, bearing list and auto-walk: volcanoes, craters, lava lakes, cliffs, fissures, geysers, ruins, ore mounds, and the occasional **alien monolith**.

---

## 🎮 Controls

Every on-screen button has a keyboard equivalent. Press **H** in game for the key list.

### Cockpit
| Key | Action |
|---|---|
| `W` / `S` | Throttle up / down (takes manual control) |
| `X` / `Z` | All stop / full cruise |
| `A` `D` / arrows | Yaw / pitch (or drag) |
| `Tab` | Cycle targets (including moons) |
| `O` or `Enter` | **Fly to the selected body and orbit it** (or double-click it) |
| `M` | Toggle manual / autopilot |
| `[` `]` | Orbit closer / farther |
| `,` `.` | Orbit slower / faster |
| `R` · `I` `K` | Reverse orbit · tilt orbit plane |
| `Space` | Scan target |
| `B` | Beam down (while in orbit) |
| `1` `2` `3` | Cockpit / star map / system map |

### System map
Mouse wheel or `+` `−` zoom · drag to pan · `T` track the selected body · `0` reset.

### On the surface
| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move (or `F` to auto-walk) |
| arrows / drag | Look |
| `Q` / `E` | Lower / raise altitude (descend into gas-giant clouds) |
| `Shift` | Boost |
| `Z` / `C` | Slower / faster |
| `N` / `G` | Next landmark / walk to it |
| `L` | Toggle sky labels |
| `[` `]` | Slow / speed up time |
| `B` or `Esc` | Beam back up |

---

## 🧭 Quick start

1. Open the game. You start in orbit around **Earth**.
2. Press `2` for the **star map**, click a star (try Sirius, Vega or Alpha Centauri), then press **Fly to & orbit**.
3. When you arrive, press `3` for the **system map**, pick a planet or moon and fly there.
4. Press `Space` to **scan** it, then `B` to **beam down**.
5. On the surface press `N` to select a landmark, and `G` to walk there.

---

## 🛠 Run it locally

There is nothing to build. Either:

```bash
git clone https://github.com/USERNAME/REPO.git
cd REPO
# just open index.html in a browser
```

or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 🌐 Host your own copy (GitHub Pages)

1. Fork or upload this repo to GitHub.
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root.**
3. Your game will be live at `https://USERNAME.github.io/REPO/`.

---

## 📁 What's in the box

```
index.html     The entire game: code, styles and the embedded star catalogue
README.md      This file
LICENSE        MIT licence (code)
NOTICE.md      Data attribution and licence (star catalogue)
```

The game is one self-contained file of plain HTML, CSS and JavaScript with no dependencies and no network requests.

## 🔬 How it works (the short version)

- **Rendering** is done with the Canvas 2D API: a custom 3D projection for the cockpit and sky, a per-pixel sphere shader for planets seen from orbit, and a voxel-space heightfield raycaster for terrain.
- **Orbits** are solved with Kepler's equation, using real orbital elements for the Solar System.
- **Procedural generation** uses seeded random numbers (from the star's catalogue number, then the planet and the surface location), so the universe is consistent and repeatable.
- **Time** runs in-system at an adjustable rate; interstellar legs advance the clock as if travelling at 10× light speed.

## ⚠️ Known limitations

- Planetary surfaces are a flat map with curvature applied, not a true sphere. They don't wrap, and the poles can't be reached by walking.
- The catalogue stops at about magnitude 6.5, so dim nearby stars such as Proxima Centauri and Barnard's Star are not included yet.
- Most landmark features are terrain and simple structures; there are no interiors, weather or life yet.
- Generated planetary systems are plausible, not scientifically predictive.
- Built for desktop browsers first; touch controls work but are basic.

## 🗺 Ideas for the future

- Surface scanner, sample collection and mining
- Weather, clouds and atmospheric effects
- A walkable surface vehicle and base building
- The full HYG catalogue (including dim nearby stars) and known exoplanet systems
- Structure interiors and exploration goals

Contributions, bug reports and ideas are welcome. Please open an issue.

---

## 📜 Licence and credits

- **Code** is released under the [MIT License](LICENSE).
- **Star data** is derived from the [HYG Database](https://github.com/astronexus/HYG-Database) by David Nash, which combines Hipparcos, the Yale Bright Star Catalogue and the Gliese Catalogue of Nearby Stars. It is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See [NOTICE.md](NOTICE.md).
- **Solar System** orbital elements and physical data are based on public NASA/JPL values.

Built with curiosity about the real sky. Fair skies, traveller. ✦
