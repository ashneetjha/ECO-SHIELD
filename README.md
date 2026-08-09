# ECO-SHIELD

Protecting communities with geo-intelligence: ECO-SHIELD helps citizens discover nearby waste processing/recycling plants, visualize impact areas on maps, and support responsible disposal via partner integrations.

![Status](https://img.shields.io/badge/status-active-success)
![Built with React](https://img.shields.io/badge/React-18.2-61dafb?logo=react)
![Vite](https://img.shields.io/badge/Vite-5.4-646cff?logo=vite)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet)
![i18next](https://img.shields.io/badge/i18next-25-blue)
![License: ISC](https://img.shields.io/badge/License-ISC-lightgrey)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

---

## ✨ Features

- **Plant Locator** — Search by pincode / location; compute nearest facilities using `geolib`.
- **Interactive Maps** — React-Leaflet (OSM/MapLibre tiles) with markers, popups, and distance overlays.
- **Internationalization** — `i18next` + browser language detection.
- **Payments (optional)** — Razorpay test integration (client key only; server order creation optional).
- **Backend (optional)** — Minimal Express + MongoDB API for plants/purchases if you want a real database.
- **Secure Config** — `.env` for API keys; no secrets committed.

> Frontend works standalone with a local `plantsData.json`. Backend is **optional** as of now

---

## 🧱 Tech Stack

- **Frontend**: React 18, Vite 5, React Router, React-Leaflet 4, MapLibre GL (optional), AOS, Tailwind (present in devDeps)
- **Data/Utils**: Geolib, Axios
- **i18n**: i18next 25, `i18next-browser-languagedetector`, `i18next-http-backend`
- **Payments**: Razorpay (client) · *(PayPal: use `@paypal/react-paypal-js` if needed)*
- **Backend (optional)**: Node/Express, Mongoose/MongoDB
- **Build**: ESLint, PostCSS/Autoprefixer

---

## ⚙️ Requirements

- **Node**: `>=20.19.0` (or `>=22.12.0`)
- **npm**: `>=10`
- Internet access for map tiles/geocoding.
- Keys for features you enable (OpenCage, Google Maps JS, Razorpay, etc.).

> The project enforces Node at install time to avoid “works on my machine” issues.

---

## 🚀 Quick Start (Frontend only)

```bash
# 1) Clone
git clone https://github.com/<your-username>/eco-shield.git
cd eco-shield

# 2) Install exactly what's locked
npm ci

# 3) Configure env
cp .env.example .env   # on Windows, copy the file manually
# Fill keys as needed (you can run without some features)

# 4) Run
npm run dev
# Local: http://localhost:5173

eco-shield/
├─ public/
├─ src/
│  ├─ components/
│  │  ├─ MapView.jsx
│  │  ├─ Locator.jsx
│  │  └─ PaymentGate.jsx
│  ├─ pages/
│  │  ├─ Home.jsx
│  │  └─ LocatorPage.jsx
│  ├─ data/
│  │  └─ plantsData.json
│  ├─ i18n/
│  │  └─ index.js
│  ├─ styles/
│  │  └─ index.css
│  ├─ main.jsx
│  └─ App.jsx
├─ server/           # (optional backend)
│  ├─ server.js
│  ├─ routes/
│  │  └─ plants.js
│  └─ models/
│     └─ Plant.js
├─ .env.example
├─ package.json
└─ README.md

Scripts
npm run dev       # Start Vite dev server
npm run build     # Build production bundle
npm run preview   # Preview production build locally
npm run lint      # Lint sources
