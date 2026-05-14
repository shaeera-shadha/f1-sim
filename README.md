<div align="center">

# 🏎️ OptTrax — F1 Strategy & Racing Line Intelligence

**Precision racing-line intelligence, cinematic telemetry, and track-first analytics — right in your browser.**

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-r183-000000?style=flat-square&logo=three.js)](https://threejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4-38BDF8?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Live Demo](https://img.shields.io/badge/Live-opttrax.vercel.app-E10600?style=flat-square&logo=vercel)](https://opttrax.vercel.app)

</div>

---

## 🌟 What is OptTrax?

OptTrax is an advanced **Formula 1 track analysis and race strategy simulator** built entirely on the web. It combines real physics-based racing-line computation, tyre degradation modelling, and beautiful 3D track rendering into a single interactive experience — no app download required.

Whether you want to understand why a driver brakes 80 metres before the Monza chicane, or simulate how a Soft-to-Hard one-stopper compares to a Medium-Medium two-stopper at Spa, OptTrax gives you the tools to find out.

---

## ✨ Features

### 🗺️ Interactive 3D Track Maps
- Fully rendered 3D circuit layouts using **Three.js + React Three Fiber**
- Smooth pan, zoom, and orbit controls
- Cinematic dark-asphalt ribbon style with glow effects

### 🏁 Racing Line Intelligence
Built on a **minimum-curvature algorithm with Catmull-Rom spline interpolation** and gradient descent optimisation:

| Overlay | Description |
|---|---|
| **Optimal Racing Line** | The computed fastest path through every corner |
| **Speed Gradient** | Colour-coded speed heatmap across the full lap |
| **Braking Zones** | Where and how hard a car decelerates |
| **Throttle Zones** | Full-throttle and partial-throttle sections |
| **Apex Points** | Geometric and late-apex markers per corner |
| **DRS Zones** | Detection and activation points |
| **Fast / Slow Zones** | Quick visual read of the circuit rhythm |

### 🧪 Strategy Engine
A physics-informed predictor that models:
- **Tyre compounds** — Soft, Medium, Hard (dry) · Intermediate, Full Wet (wet)
- **Track temperature effects** — lap time penalty grows with deviation from optimal temp window
- **Tyre degradation** — compound-specific degradation modifier alters race pace
- **Lap & race time prediction** — computed from track base times, compound modifiers, temp penalty, and wear penalty
- **Strategy recommendations** — contextual, human-readable tactics per compound + track + temp combo

### 📡 Live Telemetry Simulation
- Multi-car animated lap progress on the 3D map
- Real-time speed readout per car
- Tyre wear tracking and pit stop triggers for 4 simulated cars
- Minimap with live position dots

### 🏟️ Available Circuits

| Circuit | Country | Length | Corners | Lap Record |
|---|---|---|---|---|
| 🇮🇹 Monza | Italy | 3.337 km | 19 | 1:12.909 |
| 🇬🇧 Silverstone | United Kingdom | 5.891 km | 18 | 1:27.097 |
| 🇧🇪 Spa-Francorchamps | Belgium | 7.004 km | 19 | — |
| 🇧🇭 Bahrain | Bahrain | 5.412 km | 15 | — |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | [Next.js 16](https://nextjs.org/) (App Router, React 19) |
| **3D Engine** | [Three.js r183](https://threejs.org/), [React Three Fiber](https://r3f.docs.pmnd.rs/), [Drei](https://github.com/pmndrs/drei) |
| **Styling** | [TailwindCSS v4](https://tailwindcss.com/), CSS Modules, Framer Motion |
| **State** | [Zustand v5](https://zustand-demo.pmnd.rs/) |
| **Language** | TypeScript 5 |
| **Icons** | [Lucide React](https://lucide.dev/) |
| **Typography** | Titillium Web (F1's official font), Geist |
| **Deployment** | [Vercel](https://vercel.com/) |

---

## 📂 Project Structure

```
f1-sim/
├── public/
│   └── Video Project.mp4        # Hero background video
├── src/
│   ├── app/
│   │   ├── layout.tsx            # Root layout, fonts, metadata
│   │   ├── page.tsx              # Landing page — hero, strategy, map
│   │   ├── map/page.tsx          # Standalone map route
│   │   └── strategy/page.tsx     # Standalone strategy route
│   ├── components/
│   │   ├── Track3DScene.tsx      # Three.js canvas — all 3D rendering
│   │   ├── MapSection.tsx        # Map container, filter controls, info panel
│   │   ├── StrategySection.tsx   # Tyre selector, temp slider, prediction display
│   │   ├── FilterStrip.tsx       # Toggle buttons for map overlays
│   │   ├── InfoPanel.tsx         # Corner & track stats overlay
│   │   ├── Minimap.tsx           # 2D minimap with live car dots
│   │   ├── SpeedLegend.tsx       # Speed colour scale legend
│   │   ├── ControlsHint.tsx      # Keyboard/mouse controls tooltip
│   │   ├── Navbar.tsx            # Top navigation bar
│   │   ├── RotatingText.tsx      # Animated hero headline cycling
│   │   └── BlurText.tsx          # Blur-in text animation
│   ├── lib/
│   │   ├── tracks.ts             # Circuit definitions — geometry, corners, pit lane
│   │   ├── racingLine.ts         # Racing line optimizer — curvature, splines, speed
│   │   ├── strategyEngine.ts     # Tyre + temperature strategy predictor
│   │   ├── store.ts              # Zustand global state
│   │   ├── useProcessedTrack.ts  # Hook: pre-computes track geometry for render
│   │   └── utils.ts              # Shared helpers
│   └── styles/
│       └── tokens.css            # Design tokens — colours, spacing, type scale
├── package.json
├── next.config.ts
└── tsconfig.json
```

---

## 🧠 How It Works

### Racing Line Computation (`racingLine.ts`)

1. **Spline interpolation** — raw track waypoints are up-sampled to 200 smooth points via Catmull-Rom splines.
2. **Curvature calculation** — the cross-product of successive velocity vectors gives signed curvature at each point.
3. **Speed profile** — speed is inversely proportional to curvature; hairpins (radius ≈ 12 m) slow to ~105 km/h while straights reach up to 360 km/h.
4. **Braking/throttle detection** — braking zones are detected where speed derivative is strongly negative; throttle zones where it is positive and sustained.
5. **Optimisation** — gradient descent minimises total curvature by nudging intermediate points laterally within the track width, converging on the geometric racing line.

### Strategy Engine (`strategyEngine.ts`)

```
lap_time  = base_lap × compound_modifier × (1 + temp_penalty + wear_penalty)
race_time = lap_time × total_laps
top_speed = track_top_speed × speed_modifier × (1 − temp_penalty × 0.3)
```

- `temp_penalty` = normalised deviation from the track's optimal temperature window, capped at 12%
- `wear_penalty` = `(degradation − 1) × 0.04` per compound
- Recommendations are contextual: temperature window, compound family, and track characteristics all influence the strategy call

### State Management (`store.ts`)

Global Zustand store manages:
- Active track selection
- Tyre compound and track temperature
- Camera zoom state and target
- All 8 overlay filter toggles
- 4-car simulation state (progress, speed, tyre wear, pit status)

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18
- **npm**, **yarn**, **pnpm**, or **bun**

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/shaeera-shadha/f1-sim.git
cd f1-sim

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm run start
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

Ideas for future additions:
- 🏟️ More circuits (Suzuka, Monaco, Austin, Zandvoort…)
- 🌧️ Weather transition simulation (dry → wet mid-race)
- 🧩 Side-by-side compound comparison mode
- 🤖 ML-based lap time prediction with historical data
- 📱 Mobile touch controls for the 3D map

```bash
# Fork → create feature branch → commit → open PR
git checkout -b feature/your-feature-name
```

---

## 📄 License

This project is open source. Original repository: [gau-rhv/f1-sim](https://github.com/gau-rhv/f1-sim).

---

<div align="center">

**Built with passion for Formula 1 and modern web technologies.**

[🌐 Live Demo](https://opttrax.vercel.app) · [🐛 Report a Bug](https://github.com/shaeera-shadha/f1-sim/issues) · [💡 Request a Feature](https://github.com/shaeera-shadha/f1-sim/issues)

</div>
