# Clifton Tan — Portfolio

My personal portfolio site, live at **[cliftan.github.io](https://cliftan.github.io/)**.

A modern, animated single-page site built with React, TypeScript, and Framer Motion. I'm a Computing Science student at Simon Fraser University, and this is where I show the things I've built.

## Featured Projects

### [Bias Beat](https://bias-beat-library.onrender.com) — K-Pop Rhythm Game + Beatmap Library
K-pop-focused Windows rhythm game (Electron) with Quaver/osu!mania-style 4K/7K gameplay, a full beatmap editor, skin editor, and silent auto-updates via GitHub Releases, plus a companion beatmap library website (Flask + PostgreSQL on Render/Neon) with accounts, uploads, and song previews.
- **Tech:** Electron, JavaScript, Flask, PostgreSQL, Render, GitHub Actions
- **Code:** [github.com/Cliftan/bias-beat](https://github.com/Cliftan/bias-beat)
- **Download:** [github.com/Cliftan/bias-beat/releases](https://github.com/Cliftan/bias-beat/releases)
- **Library:** [bias-beat-library.onrender.com](https://bias-beat-library.onrender.com)

### [TeamForge GO](https://teamforgego.onrender.com) — Pokémon GO PvP Team Generator
Full-stack team generator that builds meta teams from live PvPoke rankings for all 11 Daydream Destinations formats, with user accounts, saved teams, and a personal Pokémon box (CalcyIV CSV import) that syncs across devices. Also supports ABB / ABA / Budget styles, anchored teams built around one Pokémon, and reroll without a page refresh.
- **Tech:** Python, Flask, SQLite, Render
- **Code:** [github.com/Cliftan/pokemon-go-pvp-generator](https://github.com/Cliftan/pokemon-go-pvp-generator)

### SquadUp
AI-powered event planner that suggests events based on your interests and location.
- **Tech:** React, Node.js, Gemini API, Ticketmaster API

### AI in Competitive Play
An adaptive AI combat bot built in Godot that combines real-time pathfinding and reinforcement learning to simulate competitive gameplay.
- **Tech:** Godot, GDScript, Python, Reinforcement Learning, A* Search

### Amazon Web Scraper
A web scraper that scrapes Amazon search results and saves the data to an Excel file.
- **Tech:** Python, BeautifulSoup, Pandas, Selenium

### Kanatype
A typing game that helps users improve their typing speed and accuracy.
- **Tech:** React, HTML, CSS, JavaScript

### SFU Meal Planner
A website for students at SFU to plan their meals and track their nutrition.
- **Tech:** React, HTML, CSS, JavaScript

### Finance Manager
A personal finance manager app that helps users track their expenses and income.
- **Tech:** C++, SQLite

## Features

- 🎨 Modern, responsive design with smooth animations
- ⚡ Built with React 18 and Vite for fast development
- 🎭 Framer Motion for beautiful animations
- 💅 Tailwind CSS for styling
- 📱 Fully responsive mobile-first design
- 🎯 Smooth scrolling navigation
- 🌈 Gradient effects and glassmorphism

## Tech Stack

- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Framer Motion** - Animation library
- **Tailwind CSS** - Utility-first CSS framework
- **React Icons** - Icon library
- **React Intersection Observer** - Scroll animations

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm

### Run locally

```bash
git clone https://github.com/Cliftan/cliftan.github.io.git
cd cliftan.github.io
npm install
npm run dev
```

Then open `http://localhost:5173`.

### Build and deploy

```bash
npm run build    # output goes to dist/
npm run deploy   # publishes dist/ to the gh-pages branch (this is what serves cliftan.github.io)
```

To edit the projects shown on the site, update the list in `src/components/Projects.tsx`.

## Project Structure

```
cliftan.github.io/
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── Landing.tsx
│   │   ├── About.tsx
│   │   ├── Projects.tsx
│   │   └── Contact.tsx
│   ├── assets/
│   │   ├── BiasBeat.jpg
│   │   ├── BiasBeatIcon.svg
│   │   ├── CMPT310_Poster.png
│   │   └── Resume.pdf
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── public/
│   ├── clifton-favicon.svg   # CT monogram site icon (+ png/ico/apple-touch variants)
│   └── favicon.ico
├── index.html
├── package.json
├── tsconfig.json
├── tailwind.config.js
└── vite.config.ts
```
