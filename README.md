# 🌌 CosmicExplorer — Interactive NASA Space Dashboard

> A fully animated, real-time space exploration website powered by NASA's Open APIs.

---

## Overview

CosmicExplorer is a front-end web experience that pulls live data from NASA's public APIs and presents it through a dark, cinematic interface with smooth animations and interactive elements. Every time the page loads, it connects to NASA's servers and fetches fresh data — a new astronomy picture, the latest Mars rover photos, and today's near-Earth asteroid feed.

This project was designed and built as a showcase of modern front-end development: fluid animations via GSAP, responsive grid layouts, and real-time API integration — all in a single HTML file with zero build tools or dependencies to install.

---

## Live Features

### 🔭 Astronomy Picture of the Day
Pulls NASA's daily featured space image and sets it as a full-screen parallax hero background. The title, description, date, and copyright credit are all fetched live from NASA's APOD endpoint. Every day the page looks different.

### 🪐 Planet Explorer Dashboard
An interactive grid of all 8 solar system planets. Clicking any planet opens an animated drawer revealing real planetary statistics — diameter, distance from the Sun, day length, temperature — alongside a description. No API call needed here; the data is accurate and built in.

### 📷 Mars Rover Photo Feed
Fetches real imagery captured by NASA's Curiosity rover on Mars. You can filter by Martian Sol (day number) and by camera type (FHAZ, RHAZ, MAST, NAVCAM). Click any photo to open it in a full-screen lightbox. Images are sourced directly from NASA's Mars Photos endpoint.

### ☄️ Near-Earth Asteroid Radar
Tracks asteroids making a close approach to Earth based on today's date. Each asteroid is ranked and color-coded by proximity and hazard status — green for safe, amber for caution, red for potentially hazardous. Data is fetched live from NASA's NeoWs (Near Earth Object Web Service).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 — Flexbox, Grid, CSS custom properties |
| Animations | GSAP 3 (GreenSock) + ScrollTrigger |
| Data | NASA Open APIs (fetch / JSON) |
| Fonts | Orbitron, Inter, Share Tech Mono (Google Fonts) |
| Architecture | Single-file, no framework, no build step |

---

## NASA APIs Used

All data is sourced from **[api.nasa.gov](https://api.nasa.gov)** — NASA's official public API portal. The following endpoints are used:

| API | Endpoint | What it powers |
|---|---|---|
| APOD | `/planetary/apod` | Hero background image + title + description |
| Mars Rover Photos | `/mars-photos/api/v1/rovers/curiosity/photos` | Mars photo feed with Sol + camera filters |
| NeoWs Feed | `/neo/rest/v1/feed` | Asteroid radar with hazard classification |

> NASA's APIs are free to use. You can get your own API key at [api.nasa.gov](https://api.nasa.gov) in under 5 minutes. New keys may take a few minutes to activate after registration.

---

## Getting Started

No installation, no build tools, no dependencies. Just open the file.

**1. Clone the repository**
```bash
git clone https://github.com/your-username/cosmic-explorer.git
cd cosmic-explorer
```

**2. Add your NASA API key**

Open `index.html` and find line ~1162:
```javascript
const NASA_KEY = 'YOUR_KEY_HERE';
```
Replace `YOUR_KEY_HERE` with your key from [api.nasa.gov](https://api.nasa.gov).

**3. Open in browser**
```bash
open index.html
```
Or just double-click the file. No server required.

---

## Project Structure

```
cosmic-explorer/
└── index.html      # Entire application — HTML, CSS, and JS in one file
└── README.md       # This file
```

---

## Screenshots

| Section | Description |
|---|---|
| Hero | Full-screen NASA APOD image with animated title overlay |
| Planets | 8-planet grid with click-to-expand stat drawers |
| Mars | Rover photo grid with Sol input and camera filter buttons |
| Asteroids | Live ranked list with pulsing green / amber / red hazard dots |

---

## Known Notes

- The DEMO_KEY provided by NASA has a rate limit of 30 requests/hour per IP. A personal key allows up to 1,000 requests/hour.
- The Mars rover feed defaults to Sol 1000 on load. You can enter any Sol between 1 and ~4000.
- The APOD endpoint occasionally returns a video (YouTube embed) instead of an image. On video days, the hero shows a deep-space gradient background instead.
- NASA's NeoWs feed is grouped by date; the radar always shows today's close approaches.

---

## License

Copyright © 2025 **Mariam Tsagareishvili**. All rights reserved.

This project and all its source code, design, and content are the exclusive property of Mariam Tsagareishvili. No part of this project may be reproduced, distributed, modified, or used in any form without explicit written permission from the author.

Space imagery and astronomical data are provided by NASA and are in the public domain as works of a US federal agency.

---

*Built with curiosity. Powered by NASA. Designed for the stars.*
