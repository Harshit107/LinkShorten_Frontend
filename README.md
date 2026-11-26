# Linkify Client — Responsive URL Shortener & QR Code Studio

[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![React Router](https://img.shields.io/badge/React_Router-v6-CA4245?style=for-the-badge&logo=react-router&logoColor=white)](https://reactrouter.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-14.x-0055FF?style=for-the-badge&logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

Linkify is a single-page web application (SPA) built with React 18, React Router v6, and Framer Motion. It serves as the frontend interface for the TrimURL link shortening ecosystem, providing on-the-fly custom short link creation, live dynamic QR code generation, click metrics visualization, and session management.

---

## Table of Contents

- [Features](#features)
- [Architecture & Tech Stack](#architecture--tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Configuration](#environment-configuration)
  - [Running the App](#running-the-app)
- [Application Flow & Routes](#application-flow--routes)
- [Build & Deployment](#build--deployment)
- [Author & License](#author--license)

---

## Features

- **Custom Link Shortening**: Instant client-side URL validation with support for branded aliases and target destination mapping.
- **Dynamic QR Code Studio**: In-browser vector canvas rendering via `react-qrcode-logo` with logo embedding and eye border customization.
- **Analytics Dashboard**: Real-time click counters, device visit trends, and link lifecycle management.
- **Smooth Animations**: Page transitions, modals, and interaction states powered by `framer-motion`.
- **Session Authentication**: JWT token lifecycle management with persistent storage and auto-logout on token expiration.

---

## Architecture & Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Framework** | React 18 | Declarative UI rendering & state management |
| **Routing** | React Router v6 | Client-side routing, protected auth routes & redirect guards |
| **Motion** | Framer Motion | Fluid spring physics and route entrance animations |
| **QR Engine** | `react-qrcode-logo` | High-density canvas QR rendering with custom asset overlay |
| **Styling** | Modular CSS & Responsive Media | Scoped component styling and mobile-first design |
| **Icons** | React Icons (`react-icons`) | Feather, Heroicons, and FontAwesome vector glyphs |

---

## Repository Structure

```text
LinkShorten_Frontend/
├── public/                 # Static assets, favicon, index.html
├── src/
│   ├── component/          # Reusable UI components (auth, header, footer, splash)
│   ├── helper/             # LocalStorage, validation, parameters & common utilities
│   ├── hooks/              # Custom hooks (useServer, useInput)
│   ├── image/              # Visual assets, ecosystem logos & illustrations
│   ├── pages/              # Primary route views (Homepage, Auth, Dashboard, Analytics)
│   ├── styles/             # Global themes & CSS styling
│   ├── utils/              # Base UI primitives (Button, Input, DataKeyValue)
│   ├── App.js              # Router configuration & root provider tree
│   ├── config.js           # API endpoints configuration & environment mapping
│   └── index.js            # React root mount point
├── package.json            # React scripts and dependencies
└── README.md               # Project documentation
```

---

## Getting Started

### Prerequisites

- **Node.js**: v18.0.0+
- **NPM**: v9.0.0+
- Running **TrimURL Backend** API instance (locally or on Cloudflare Workers)

### Installation

```bash
git clone https://github.com/Harshit107/LinkShorten_Frontend.git
cd LinkShorten_Frontend
npm install
```

### Environment Configuration

Configure the backend API URL in `src/config.js` or via environment variables:

```bash
REACT_APP_API_BASE_URL=https://trimurl-api.harshit107.online
```

### Running the App

```bash
# Start local development server (http://localhost:3000)
npm start

# Run unit tests
npm test
```

---

## Application Flow & Routes

| Path | Access | Description |
| :--- | :--- | :--- |
| `/` | Public | Splash landing page with instant anonymous shortener |
| `/login` | Public | User authentication and JWT retrieval |
| `/register` | Public | Account creation & onboarding |
| `/dashboard` | Protected | Authenticated link dashboard, metrics overview & link CRUD |
| `/analytics/:id` | Protected | Detailed click analytics and QR code export |

---

## Build & Deployment

### Production Build

```bash
npm run build
```

This compiles optimized, minified HTML/CSS/JS bundles into the `build/` directory ready for deployment on **Cloudflare Pages**, **Vercel**, or **Netlify**.

---

## Author & License

- **Author**: Harshit Keshari ([@Harshit107](https://github.com/Harshit107))
- **License**: Licensed under the [MIT License](LICENSE).
