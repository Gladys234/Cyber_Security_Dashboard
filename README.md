# Cyber Security Dashboard

A lightweight React + Vite web dashboard that bundles a small suite of local cyber security utilities for developers and security enthusiasts. Built with Vite and React, this project provides tools such as a Hash Checker, IP Lookup, Password Tool, System Monitor, and Threat Feed — all organized into a responsive UI with a theme toggle and sidebar navigation.

**Quick summary:**
- **Tech:** React, Vite, JavaScript
- **Purpose:** Local utilities for quick security checks and monitoring during development or demonstrations

**Features:**
- **Dashboard:** Overview and quick access to available tools.
- **Hash Checker:** Compute and verify common hashes.
- **IP Lookup:** Query geolocation and ASN data for IP addresses.
- **Password Tool:** Evaluate password strength and generate strong passwords.
- **System Monitor:** Basic system stats view (UI-level monitoring components).
- **Threat Feed:** Display curated or sample threat intelligence items.
- **Theme Toggle & Layout:** Light/dark modes and responsive sidebar navigation.

**Table of Contents**
- **Overview**
- **Getting Started**
- **Usage**
- **Project Structure**
- **Contributing**
- **License & Credits**

**Overview**

This repository is a single-page application scaffolded with Vite and React. The focus is on modular UI components and small utility modules in `src/utils` to support each tool page. It is intended as a local utility dashboard — not a production threat intelligence platform.

**Getting Started**

Prerequisites:
- Node.js (recommended >= 16)
- npm (or `pnpm`/`yarn` if you prefer)

Install dependencies and run the dev server:

```
npm install
npm run dev
```

Open the app in your browser (Vite usually serves at `http://localhost:5173`).

Build for production:

```
npm run build
npm run preview
```

**Usage**

- Navigate the sidebar to open each tool page.
- Use the Theme Toggle in the navbar to switch themes.
- Utility modules are implemented in `src/utils` and are synchronous/local by design — they do not call external APIs unless explicitly wired to do so.

**Project Structure**

- `index.html` — App entry HTML used by Vite.
- `src/main.jsx` — React entry point.
- `src/App.jsx` — Top-level app component and routing.
- `src/pages/` — Each tool page (e.g., `Dashboard.jsx`, `HashChecker.jsx`, `IpLookupTool.jsx`, `PasswordTool.jsx`, `SystemMonitor.jsx`, `ThreatFeed.jsx`).
- `src/components/` — Reusable UI components (Navbar, Sidebar, ToolCard, ThemeToggle, etc.).
- `src/layouts/` — App layout components like `Mainlayout.jsx`.
- `src/utils/` — Utility modules (e.g., `hashChecker.js`, `iplookup.js`, `password.js`).
- `public/` — Static assets served by Vite.

**Notes on Extensibility & Safety**

- This project is primarily a local demo and learning tool. If you add features that perform network calls or expose system information, be mindful of privacy and security implications before deploying publicly.
- Sanitize and validate any user input added to the tools to avoid vulnerabilities.

**Contributing**

Contributions are welcome. Suggested workflow:

1. Fork the repo and create a feature branch.
2. Make changes and add tests where applicable.
3. Open a pull request with a clear description of your change.

Please open issues for bugs or feature requests.

**License & Credits**

This repository does not include a license file by default. If you want to publish or share this project publicly, add a license (for example, `MIT`) in a `LICENSE` file.

Credits: Created with Vite and React. UI components and utilities are authored in this repository.

