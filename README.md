# Machi Cyber Space

**An interactive 2D game portfolio built with React and Phaser.**

Welcome to my personal portfolio! Instead of a traditional portfolio website, I decided to create a small interactive world where visitors can explore my projects, learn more about me, and discover my work through a game-like experience.

🌐 **Live Demo:** [portfolio-lucasmachi.vercel.app](https://portfolio-lucasmachi.vercel.app/)

## About the Project

Machi Cyber Space is a personal portfolio designed as a 2D pixel-art adventure.

Visitors can choose between two characters, start exploring a small virtual world, interact with characters, and discover projects represented by different locations on the map.

The experience was designed to make browsing a portfolio more engaging while keeping information and project links accessible.

## Features

- **Interactive 2D World:** Explore a pixel-art environment with character movement and collision detection.
- **Character Selection:** Choose between Recruiter and Friend profiles.
- **Interactive Dialogues:** Talk to the creator and discover information about me and the portfolio.
- **Project Exploration:** Visit featured projects by interacting with locations in the game.
- **Background Music:** Original music with playback and mute controls.
- **Responsive Layout:** Adapted interface and game scaling for different screen sizes.
- **Keyboard Controls:** Navigate the world and interact with objects using the keyboard.

## Technologies

- **React 19** – Component-based interface and state management.
- **JavaScript (ES6+)** – Application logic and interactions.
- **Phaser 3** – 2D game engine, rendering, animations, and gameplay mechanics.
- **Vite** – Development server and production build.
- **CSS3** – Styling, responsive layouts, and animations.
- **ESLint** – Code quality and static analysis.

## Controls

| Key | Action |
|---|---|
| W / A / S / D | Move the character |
| Arrow Keys | Move the character |
| E | Interact with characters and projects |
| C | Toggle collision visualization |

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

1. Clone the repository:

```bash
git clone https://github.com/lucasmachi/portfolio-lucasmachi.git
```

2. Navigate to the project directory:

```bash
cd portfolio-lucasmachi
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm run dev
```

5. Open the local URL provided by Vite in your browser.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Generates the production build |
| `npm run preview` | Previews the production build |
| `npm run lint` | Runs ESLint to analyze the code |

## Project Structure

```text
portfolio-lucasmachi/
├── public/
│   ├── audio/
│   ├── faceset/
│   ├── fonts/
│   ├── map/
│   └── sprites/
├── src/
│   ├── components/
│   │   ├── Game.jsx
│   │   └── collision.js
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── eslint.config.js
```

## Deployment

The project is deployed using Vercel.

**Live Portfolio:** https://portfolio-lucasmachi.vercel.app/

---

**Created by Lucas Machi**

[GitHub](https://github.com/lucasmachi) · [Portfolio](https://portfolio-lucasmachi.vercel.app/)
