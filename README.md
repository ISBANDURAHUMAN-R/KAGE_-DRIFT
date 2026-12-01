# ◈ KAGE DRIFT — 3D Anime-Inspired Cyberpunk Drift Racing

<p align="center">
  <img src="assets/banner.png" alt="KAGE_DRIFT Banner" width="100%">
</p>

<p align="center">
          MASTER THE CORNER. OWN THE NIGHT.
  Enter the streets. Feel the speed. Become the shadow.
</p>

<p align="center">
  <a href="https://isbandurahuman-r.github.io/KAGE_-DRIFT/">
    <img src="https://img.shields.io/badge/PLAY-LIVE_GAME-DC143C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Play KAGE DRIFT">
  </a>
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/KAGE_-DRIFT/actions/workflows/deploy.yml">
    <img src="https://github.com/ISBANDURAHUMAN-R/KAGE_-DRIFT/actions/workflows/deploy.yml/badge.svg" alt="Deploy to GitHub Pages">
  </a>
  <img src="https://img.shields.io/badge/TypeScript-5.4-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Three.js-r165-black?style=flat-square&logo=threedotjs" alt="Three.js">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Vite-5.4-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
</p>

---

## ✴︎ About

**KAGE DRIFT** is a browser-based 3D drifting experience inspired by underground JDM racing and futuristic cyberpunk aesthetics.

Built with Three.js, React 18, TypeScript, Tailwind CSS, and Vite, the game puts players behind the wheel to master corners, control high-speed drifts, activate nitro boosts, and race through a neon-lit environment.

Play directly in your browser without installing a desktop game.

## ❖ Key Features

- **3D Racing Environment:** Immersive browser-based racing powered by Three.js and WebGL.
- **Drift Mechanics:** Speed-responsive steering and handbrake-based drifting.
- **Nitro Boost:** Activate N₂O hyper boost for additional acceleration.
- **Dynamic Camera:** Switch between chase, far, and hood camera views.
- **Mobile Gamepad:** Touch-friendly steering, acceleration, braking, drift, and nitro controls.
- **Racing HUD:** Tachometer, interactive minimap, audio controls, and music selector.
- **Track Reset:** Quickly return to the track centerline.
- **Responsive Experience:** Keyboard and touch-based gameplay.

## ➴ System Architecture

```mermaid
flowchart TD
    A["Player Input"] --> B["React Game Interface"]

    B --> C["Input Controller"]
    C --> D["Vehicle Physics and Movement"]

    subgraph Racing["3D Racing Engine"]
        D --> E["Acceleration and Braking"]
        D --> F["Steering and Drift"]
        D --> G["Nitro Boost"]
        E --> H["Vehicle State"]
        F --> H
        G --> H
    end

    H --> I["Three.js Scene"]
    I --> J["3D Vehicle Rendering"]
    I --> K["Track and Environment"]
    I --> L["Dynamic Camera"]

    H --> M["Racing HUD"]
    M --> N["Tachometer and Minimap"]
    M --> O["Audio Controls"]

    P["Keyboard Controls"] --> C
    Q["Mobile Touch Gamepad"] --> C

    I --> R["WebGL Rendering"]
    R --> S["Browser Display"]
```

## ❖ Controls

### Desktop Keyboard

| Key | Function |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake / Reverse |
| `A` / `←` | Steer left |
| `D` / `→` | Steer right |
| `SPACE` | Handbrake / Drift |
| `SHIFT` | Activate N₂O boost |
| `C` | Cycle camera views |
| `R` | Reset to track centerline |

### Mobile Touch Gamepad

- **Left Thumb:** Left and right steering.
- **Right Thumb:** Accelerate, brake, drift, and N₂O boost.
- **HUD:** Tachometer, minimap, audio mute, and music selector.

## ⬢ Technologies Used

- **Frontend:** React 18, TypeScript 5.4
- **3D Engine:** Three.js r165, WebGL
- **Styling:** Tailwind CSS
- **Build Tool:** Vite 5.4
- **Deployment:** GitHub Pages
- **Input:** Keyboard and touch controls

## ⟡ Requirements

- Modern web browser with WebGL support.
- Node.js and npm for local development.
- Internet connection for the hosted version.

## ▲ Installation

```bash
git clone https://github.com/ISBANDURAHUMAN-R/KAGE_-DRIFT.git
cd KAGE_-DRIFT

npm install
npm run dev
```

Open the local development URL provided by Vite.

### Production Build

```bash
npm run build
npm run preview
```

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

KAGE DRIFT is an independently developed 3D browser racing game combining drifting mechanics, JDM-inspired visuals, and cyberpunk atmosphere.
