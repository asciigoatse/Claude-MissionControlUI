# 🛰 Mission Control — Ops Dashboard

A retro-futuristic, CRT-styled operational dashboard built with React, Vite, Tailwind CSS, and Shadcn-compatible UI components.

## Features

- **Live telemetry charts** — CPU, Memory, Network, Latency (auto-updates every 2s)
- **System node grid** — status, load bars, ping per node
- **Global topology map** — SVG geo map with pulsing status nodes
- **Alert feed** — leveled alerts (info / warning / critical) with ACK
- **Terminal log** — scrollable real-time system log
- **Resource utilization bars** — CPU, Memory, Network, Storage, GPU
- **CRT aesthetic** — scanlines, glow effects, Orbitron + Share Tech Mono fonts
- **Live clock** in header

## Quick Start

### Prerequisites
- Node.js ≥ 18
- npm ≥ 9

### Install & Run

```bash
cd mission-control
npm install
npm run dev
```

Then open **http://localhost:5173** in your browser.

### Build for production

```bash
npm run build
npm run preview   # serves the built output locally
```

## Project Structure

```
mission-control/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── src/
    ├── main.jsx          # entry point
    ├── App.jsx           # full dashboard
    ├── index.css         # global styles + CRT effects
    ├── lib/
    │   └── utils.js      # cn() helper
    └── components/
        └── ui/
            └── index.jsx  # Shadcn-compatible primitives
                           # (Card, Badge, Progress, Button,
                           #  Tabs, ScrollArea, Separator)
```

## Customization

- **Colors**: edit CSS variables in `src/index.css` (`:root` block)
- **Nodes**: edit the `NODES` array in `App.jsx`
- **Alerts**: edit `INITIAL_ALERTS` in `App.jsx`
- **Refresh rate**: change the `2000` ms interval in `useInterval`
- **Fonts**: swap `Orbitron` / `Share Tech Mono` in `index.html` + `tailwind.config.js`

## Tech Stack

| Layer       | Library                     |
|-------------|-----------------------------|
| Framework   | React 18                    |
| Build tool  | Vite 5                      |
| Styling     | Tailwind CSS 3              |
| UI          | Shadcn-compatible primitives|
| Charts      | Recharts                    |
| Icons       | Lucide React                |
