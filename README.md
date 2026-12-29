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

## Performance Optimization

Performance optimization was carried out to improve resource loading, reduce asset sizes, and provide a more efficient experience on desktop and mobile devices.

The project was evaluated using Google Lighthouse through Chrome DevTools, with separate desktop and mobile tests.

### Identified Issues

The initial performance analysis revealed opportunities to improve:

- Audio file size and unnecessary early loading.
- Image asset sizes.
- Font delivery and loading configuration.
- Resource loading behavior.

### Implemented Improvements

#### 1. Audio Optimization

The main menu music was changed from WAV to MP3.

- Replaced the WAV reference with `pongmainmenu.mp3`.
- Updated the MIME type to `audio/mpeg`.
- Set `preload="none"` to avoid downloading the audio before it is needed.

| Format | Approximate Size |
|---|---:|
| WAV | 2.7 MB |
| MP3 | 169.6 KB |

The audio was tested in Chrome DevTools to confirm that the MP3 loads after user interaction and that playback continues to work correctly.

#### 2. Image Optimization

Seven PNG assets were converted to WebP using lossless compression.

The original PNG files were preserved, and the application references were updated to use the optimized WebP versions.

| Asset | Original PNG | Optimized WebP |
|---|---:|---:|
| faceset_creator | 3.19 KB | 0.28 KB |
| faceset_friend | 3.16 KB | 0.28 KB |
| faceset_recruiter | 3.29 KB | 0.32 KB |
| tilemap_packed | 4.92 KB | 4.14 KB |
| spritesheet_creator | 5.07 KB | 0.98 KB |
| spritesheet_friend | 5.59 KB | 0.97 KB |
| spritesheet_recruiter | 5.97 KB | 1.01 KB |
| **Total** | **31.19 KB** | **7.98 KB** |

**Result: approximately 74.4% reduction in total image file size.**

Lossless compression was used to preserve image quality and transparency.

#### 3. Font Optimization

The original `Copyduck.ttf` font was converted to `Copyduck.woff2`.

The font references were updated in the application:

- Updated the `@font-face` declaration to use WOFF2.
- Configured `font-display: swap`.
- Kept the font preload in `index.html`.
- Corrected the font resource reference to prevent failed requests.

The font was tested in Chrome DevTools, confirming that the WOFF2 file loads successfully.

#### 4. Loading Strategy

Resource loading was reviewed to avoid unnecessary downloads.

- Audio loading is deferred until user interaction.
- Assets required by the initial interface remain available immediately.
- Game maps and spritesheets are loaded when the game experience is initialized.

### Lighthouse Results

Performance was evaluated before and after the optimizations using Google Lighthouse.

Tests were performed separately for desktop and mobile environments.

| Environment | Before | After |
|---|---:|---:|
| Desktop Performance | 100 | 100 |
| Mobile Performance | 85 | 97 |

### Validation

After implementing the optimizations, the following checks were performed:

- Verified that the application references the MP3 audio file instead of WAV.
- Confirmed that audio loading is deferred until interaction.
- Checked that the updated image references use WebP.
- Verified that the WOFF2 font loads successfully.
- Checked the browser Network panel for failed resource requests.
- Tested audio playback and visual appearance.
- Generated a production build successfully using Vite.

**Production build command:**

```bash
npm run build
```

The build completed successfully. Vite displayed a warning about the JavaScript bundle exceeding 500 kB after minification. This does not prevent the production build from completing and remains a possible future optimization through code splitting.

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
