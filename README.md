> **Credits:** **Fahham Bin Fayyaz**, developer at **BinFayyaz Devs**

# Spiral Gallery

A scroll-driven 3D helical card gallery built with HTML, CSS 3D transforms, and vanilla JavaScript. Showcase cards wind along a 3D spiral track; scrolling rotates the helix and pulls each card forward toward the camera in a smooth tunnel effect.

## Features

- **3D Helical Layout**: Positions 8 showcase cards (`Conversation`, `Writing`, `Code`, `Analysis`, `Vision`, `Research`, `Agents`, `Documents`) along a dynamic 3D spiral with depth-based scaling, tilt, and opacity fading.
- **Smooth Scroll Interpolation**: Maps a `900vh` scroll track through a damped `requestAnimationFrame` loop for fluid motion.
- **Live HUD & Progress Bar**: Displays the currently focused card title alongside a scroll progress indicator.
- **Frosted Glass Cards**: Styled with translucent backgrounds, backdrop blur, and vibrant gradient headers.
- **Accessibility & Theming**: Automatically adapts to `prefers-color-scheme` (light/dark) and respects `prefers-reduced-motion`.

## Project Structure

```text
.
├── index.html
└── README.md
```

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder with any static server:

```bash
npx serve .
```

## Deploy to Vercel

This project is ready for zero-config static deployment on Vercel (`index.html` at the repository root):

1. Import this repository in [Vercel](https://vercel.com/new).
2. Keep the default settings (**Framework Preset:** `Other`, **Output Directory:** `.`).
3. Click **Deploy**.
