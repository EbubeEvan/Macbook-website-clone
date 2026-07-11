<div align="center">
  <h1>MacBook Pro Landing Page</h1>

  <p>An immersive, Apple-style 3D product showcase built with React, Three.js, and GSAP. Features interactive 3D models, scroll-driven animations, cinematic video transitions, and a premium dark UI.</p>
</div>

---

## Table of Contents

- [About](#about)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Development](#development)
  - [Production Build](#production-build)
- [Scripts](#scripts)
- [Assets](#assets)
- [License](#license)

---

## About

This project is a single-page React application that replicates Apple's MacBook Pro product page. It combines **Three.js** for real-time 3D rendering, **GSAP** for scroll-driven animations, and **Tailwind CSS** for styling to create a premium, cinematic browsing experience.

The site includes an interactive 3D product viewer with color and size switching, scroll-pinned video sections, animated feature showcases, and a responsive layout that adapts across all device sizes.

---

## Tech Stack

| Category | Technology | Version |
| --- | --- | --- |
| Framework | [React](https://react.dev/) | ^19.1.1 |
| Build Tool | [Vite](https://vitejs.dev/) | ^7.1.7 |
| 3D Rendering | [Three.js](https://threejs.org/) | ^0.180.0 |
| 3D Integration | [@react-three/fiber](https://github.com/pmndrs/react-three-fiber) | ^9.3.0 |
| 3D Utilities | [@react-three/drei](https://github.com/pmndrs/drei) | ^10.7.6 |
| Animation | [GSAP](https://gsap.com/) | ^3.13.0 |
| Styling | [Tailwind CSS](https://tailwindcss.com/) | ^4.1.13 |
| State Management | [Zustand](https://zustand-demo.pmnd.rs/) | ^5.0.8 |
| Responsive Queries | [react-responsive](https://github.com/yocontra/react-responsive) | ^10.0.1 |

---

## Features

- **Interactive 3D Product Viewer** -- Drag-to-rotate 3D MacBook models rendered in WebGL with studio-quality lighting (Environment maps, spotlights, Lightformers).
- **Color & Size Switching** -- Toggle between Space Gray and Silver finishes, and switch between 14" and 16" models with animated transitions.
- **Scroll-Driven Animations** -- GSAP ScrollTrigger powers pinned sections, timeline sequencing, parallax effects, and scroll-synced video playback.
- **Video + Image Masking** -- SVG mask overlays on video sections that scale and transform on scroll for cinematic reveals.
- **Feature Showcase** -- 3D spinning MacBook with a video texture on the screen that changes in sync with scroll position, accompanied by sequential feature card animations.
- **Masonry Highlights Grid** -- Staggered scroll-triggered animations with gradient-bordered cards for key product features.
- **Responsive Design** -- Fluid layouts and adaptive animations for mobile, tablet, and desktop (breakpoint at 1024px).
- **Global State Management** -- Zustand store for 3D model properties (color, scale, texture) with clean action-based API.

---

## Project Structure

```
gsap_macbook_landing/
├── public/
│   ├── fonts/          # Apple-style .otf font files (9 weights)
│   ├── models/         # 3D GLB model files (macbook, macbook-14, macbook-16 + transformed)
│   ├── videos/         # Hero, game, and feature demo .mp4 files
│   └── *.png, *.svg    # Static assets (icons, backgrounds, feature images)
├── src/
│   ├── main.jsx        # React entry point
│   ├── App.jsx         # Root component assembling all sections
│   ├── index.css       # Global styles, Tailwind config, @font-face, design tokens
│   ├── store/
│   │   └── index.js    # Zustand store (color, scale, texture)
│   ├── constants/
│   │   └── index.js    # Nav links, feature data, performance images, footer links
│   └── components/
│       ├── NavBar.jsx           # Fixed header with Apple logo and navigation
│       ├── Hero.jsx             # Hero section with title, video, and buy CTA
│       ├── ProductViewer.jsx    # Interactive 3D product viewer with controls
│       ├── Showcase.jsx         # Video + image mask with ScrollTrigger pinned timeline
│       ├── Performance.jsx      # GPU performance section with animated images
│       ├── Features.jsx         # 3D spinning MacBook with feature callouts
│       ├── Highlights.jsx       # Masonry grid with scroll-triggered animations
│       ├── Footer.jsx           # Apple-style footer
│       ├── three/
│       │   ├── ModelSwitcher.jsx # Animated 14"/16" model transitions
│       │   └── StudioLights.jsx  # Studio lighting setup
│       └── models/
│           ├── Macbook.jsx       # MacBook model for Features section
│           ├── Macbook-14.jsx    # 14" model for ProductViewer
│           └── Macbook-16.jsx    # 16" model for ProductViewer
├── index.html
├── vite.config.js
├── eslint.config.js
└── package.json
```

---

## Getting Started

### Prerequisites

Ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/)
- [Git](https://git-scm.com/)

### Installation

```bash
git clone <your-repo-url>
cd gsap_macbook_landing
npm install
```

### Development

```bash
npm run dev
```

Opens at [http://localhost:5173](http://localhost:5173).

### Production Build

```bash
npm run build
npm run preview
```

The production build outputs to `dist/`.

---

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Create optimized production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint on the project |

---

## Assets

- **3D Models** -- MacBook GLB models sourced from [Sketchfab](https://sketchfab.com/) by jackbaeten (CC-BY-4.0). Transformed using `gltfjsx`.
- **Fonts** -- Apple-style .otf font files (Ultralight through Black weights).
- **Videos** -- Hero, gaming, and feature demo MP4 files.
- **Icons & Images** -- SVG icons, PNG backgrounds, and feature screenshots.

---

## License

This project is for educational purposes.

---

<div align="center">
  Built with React, Three.js, GSAP, and Tailwind CSS
</div>
