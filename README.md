# WebinarSooezyAcademy — Agents on Shift

[![Live Site](https://img.shields.io/badge/Live_Site-webinars.sooezy.academy-2ea44f?style=for-the-badge)](https://webinars.sooezy.academy/)

Official landing page for **Sooezy Academy's "Agents on Shift"** live webinar series and **Agentic AI Bootcamp Season 2** introductory sessions. Built as a single-page static site with a dark cyber-ops aesthetic and an interactive Terminal Mode.

## Features
- **Classic / Terminal Mode Toggle:** Switches the interface between the standard layout and a full monospace terminal edition (`sooezy@academy:~$`, `./webinars`, etc.) with `localStorage` persistence.
- **Hero & Crisis Scenario Matrix:** 2×2 threat scenario grid paired with a custom CSS slide-down animation (`prefers-reduced-motion` supported).
- **Simulation Protocol & Webinar Schedule:** 3-column overview of the 45-minute live Zoom format and bilingual episode archive (Turkish & English intro sessions).
- **Waitlist Registration Form:** Multi-select webinar checkboxes with custom client-side validation and automated contact registration.

## Tech Stack
- **Markup & Styling:** HTML5, Tailwind CSS (CDN), custom CSS animations & cyber-grid/scanline overlays
- **Typography:** Space Grotesk, Inter, and JetBrains Mono (Google Fonts)
- **Interactivity:** Vanilla JavaScript

## Project Structure
```text
.
├── index.html      # Main landing page, styles, and interactive scripts
├── assets/         # Logo and Agent Perry hero/section visuals
└── README.md
