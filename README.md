<div align="center">
  <img src="public/logo.png" alt="NFS Programming Logo" width="120" />
  <h1>NFS Programming Portfolio</h1>
  <p><strong>Interactive 3D developer portfolio web application built with React 19, Vite, Three.js, and Framer Motion.</strong></p>
  <p>
    <a href="#overview">Overview</a> •
    <a href="#features">Features</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="#getting-started">Getting Started</a> •
    <a href="#docker">Docker</a> •
    <a href="#deployment">Deployment</a> •
    <a href="#license">License</a>
  </p>
</div>

---

## Overview

**NFS Programming Portfolio** is a client-side Single-Page Application (SPA) built with **React 19**, **Vite 7**, **Three.js / React Three Fiber**, **Framer Motion**, and **Lenis**. It showcases developer background, services, experience timeline, technical skills, and featured projects with 3D WebGL backgrounds, smooth inertial scrolling, an in-browser simulated terminal, and a toggleable developer diagnostics HUD.

---

## Features

- **Interactive 3D Graphics**
  - **Particle Field (`Background3D`)**: WebGL particle field rendered via Three.js and `@react-three/fiber`.
  - **3D Skill Sphere (`SkillSphere`)**: Interactive rotating tag cloud built with `@react-three/drei` (`Text`, `TrackballControls`).
  - **3D Tilt & Parallax (`TiltCard`, `Parallax3D`, `Scroll3DSection`)**: Pointer- and scroll-driven perspective transforms.
- **Motion & UI Effects**
  - **Lenis Smooth Scroll**: Inertial vertical scrolling configured in `App.jsx`.
  - **Custom Magnetic Cursor (`CustomCursor`, `Magnetic`)**: Custom pointer follower with magnetic hover attraction.
  - **Terminal Boot Preloader (`Preloader`)**: Startup loading sequence prior to main content reveal.
  - **Scramble & Reveal Typography (`ScrambleText`, `TextReveal`, `RevealOnScroll`)**: Animated text transitions.
  - **Quick Actions (`QuickActions`)**: Floating action menu for scroll-to-top, Contact route, GitHub, and LinkedIn.
- **In-Browser Terminal (`Terminal`)**
  - Simulated CLI supporting `help`, `bio`, `skills`, `socials`, `email`, `contact`, `whoami`, `quote`, `clear`, `sudo`, and `sudo nfs-engine` / `devmode` (toggles the Developer HUD), with input length and history bounds.
- **Developer Mode HUD (`DevModeDashboard`)**
  - Full-screen diagnostic overlay displaying live FPS, scroll velocity, heap memory (`performance.memory` in Chromium or simulated fallback elsewhere), and simulated system logs.
- **Client-Side Routing**
  - React Router DOM v7 routes with animated page transitions: `/`, `/about`, `/services`, `/experience`, `/skills`, `/projects`, and `/contact`.

---

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Framework** | React 19, React DOM 19 |
| **Build Tool** | Vite 7 (`@vitejs/plugin-react`) |
| **3D / WebGL** | Three.js, `@react-three/fiber`, `@react-three/drei` |
| **Animation & Scroll** | Framer Motion 12, Lenis |
| **Routing** | React Router DOM 7 |
| **Icons** | Lucide React |
| **Linting** | ESLint 9 (`@eslint/js`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`) |
| **Container & Hosting** | Docker (Node 20 Alpine + non-root Nginx 1.27 Alpine), Vercel (`vercel.json`) |

---

## Prerequisites

- **Node.js** `20+` and **npm** `9+` (for local development), **or**
- **Docker** and **Docker Compose** (for zero-local-install containerized runs)

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/nfsprogramming/NFS-Programming.git
   cd NFS-Programming
   ```

2. Install dependencies:
   ```bash
   npm ci
   ```

---

## Configuration

Copy `.env.example` to `.env` if you want to customize the Docker host port:

```bash
cp .env.example .env
```

Available variables in `.env.example`:
- `APP_PORT` — Host port mapped to container port `8080` (default: `8080`)
- `NODE_ENV` — Runtime environment label (default: `production`)

> **Note:** This is a client-side Vite SPA. Never place secrets or private keys in `VITE_*` variables, as Vite embeds them into the public browser bundle.

---

## Usage

Start the Vite development server with Hot Module Replacement:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Project Structure

```text
NFS-Programming/
├── .github/workflows/
│   └── release.yml               # Tag-triggered CI build, audit, and GitHub Release
├── public/
│   ├── favicon.png               # Site favicon
│   ├── logo.png                  # Brand logo
│   └── portrait.jpg              # Developer portrait
├── src/
│   ├── components/
│   │   ├── ui/                   # Reusable UI & 3D primitives (DevModeDashboard, SkillSphere, TiltCard, etc.)
│   │   ├── About.jsx             # Biography & background
│   │   ├── Background3D.jsx      # WebGL particle background
│   │   ├── Contact.jsx           # Direct contact links (mailto, tel, GitHub, LinkedIn)
│   │   ├── CustomCursor.jsx      # Custom cursor
│   │   ├── Experience.jsx        # Career & education timeline
│   │   ├── Hero.jsx              # Landing hero section
│   │   ├── Navbar.jsx            # Navigation bar & mobile menu
│   │   ├── Projects.jsx          # Project showcase & detail modal
│   │   ├── Services.jsx          # Services overview
│   │   ├── Skills.jsx            # Skills & 3D SkillSphere
│   │   ├── Terminal.jsx          # Simulated in-browser terminal
│   │   ├── Testimonials.jsx      # Testimonials component (currently unmounted)
│   │   └── Workflow.jsx          # Engineering workflow section
│   ├── App.jsx                   # Router, Lenis setup, and root layout
│   ├── App.css                   # Component layout styles
│   ├── grain.css                 # Noise grain overlay styles
│   ├── index.css                 # Design tokens, typography, and global styles
│   └── main.jsx                  # React entry point
├── .dockerignore                 # Docker build context exclusions
├── .env.example                  # Environment variable template
├── .gitignore                    # Git ignore rules
├── Dockerfile                    # Multi-stage non-root Nginx container build
├── docker-compose.yml            # Hardened Compose service definition
├── eslint.config.js              # ESLint flat config
├── index.html                    # HTML entry point
├── LICENSE                       # MIT License
├── nginx.conf                    # Production Nginx SPA & security header config
├── package.json                  # Manifest and npm scripts
├── package-lock.json             # Locked dependency graph
├── vercel.json                   # Vercel security headers and SPA rewrites
└── vite.config.js                # Vite configuration
```

---

## Testing & Verification

There are currently no automated unit or end-to-end test suites configured. Code quality and security checks are run with:

```bash
# Lint source files
npm run lint

# Audit dependencies for known vulnerabilities
npm audit --audit-level=high
```

---

## Build

Generate the production static bundle in `dist/`:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Remove the `dist/` directory:

```bash
npm run clean
```

---

## Docker

Run the production build in a hardened, non-root Nginx container without installing Node.js locally:

```bash
# Build and start in detached mode
docker compose up --build -d

# View container logs
docker compose logs -f

# Stop and remove containers
docker compose down

# Full reset (containers, networks, volumes, and local image)
docker compose down -v --rmi local
```

Once running, open **http://localhost:8080** in your browser.

---

## Deployment

The repository includes `vercel.json` configured with production HTTP security headers (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`) and SPA fallback rewrites to `/index.html`.

Deploy via Vercel CLI:

```bash
npx vercel
```

---

## Releases & Downloads

Pre-built web distribution archives (`nfs-programming-vX.Y.Z-web.zip`) and `checksums.txt` are published on the [GitHub Releases](https://github.com/nfsprogramming/NFS-Programming/releases) page.

---

## Limitations

- **Static client-side app:** No backend API or database; contact actions use `mailto:` and `tel:` links rather than a server-side form handler.
- **External assets:** Project card thumbnails load from `images.unsplash.com`, and fonts load from `fonts.googleapis.com` / `fonts.gstatic.com`.
- **Browser APIs:** `performance.memory` in `DevModeDashboard` is Chromium-specific; other browsers display simulated memory values.

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "feat: add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.
