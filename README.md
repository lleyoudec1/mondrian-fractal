# Mondrian Fractal

An interactive fractal painting inspired by Piet Mondrian. Click any cell to zoom in and discover a new composition — up to 5 levels deep.

## Demo

Open `Mondrian.html` in any modern browser. No build step, no dependencies to install.

## Features

- **Authentic Mondrian compositions** — recursive BSP that prefers splitting the longest dimension, with asymmetric ratios, mirroring Mondrian's compositional instincts
- **Correct color distribution** — ~58% white, ~15% red, ~14% cobalt blue, ~13% yellow
- **5 levels of depth** — each level renders a new deterministic composition; the same cell always generates the same sub-world
- **FLIP zoom animation** — panels expand from the exact position of the clicked cell (480ms, custom cubic-bezier)
- **Immersion effects** — backdrop blur and radial vignette applied to the root painting while exploring
- **Delayed inner fade** — the inner composition fades in after the zoom animation settles
- **Breadcrumb trail** — shows your current depth path (Tableau › Niveau 2 › …)
- **Depth dots** — five dots at the bottom track your position; the active level is highlighted in red
- **Close button** — animated entrance (rotation + scale spring); click or click outside the panel to go back one level

## Usage

| Action | Result |
|---|---|
| Click a cell | Zoom in one level |
| Click outside the panel | Go back one level |
| Click × | Go back one level |

## How it works

### Seeded RNG

Each composition is generated from a numeric seed using a fast 32-bit hash. The seed is deterministic: `(parentSeed × 6271 + cellIndex × 1337 + colorCode) >>> 0`. The same cell always produces the same sub-composition.

### BSP algorithm

The canvas starts as a single 100×100 rectangle. At each step:

1. Split probability decreases with depth (100% → 95% → 85% → 65%) to guarantee rich top-level compositions and sparser deeper ones.
2. The cut direction prefers the longer dimension (ratio > 1.2), as Mondrian tended to break up elongated rectangles.
3. The split ratio is drawn uniformly from [0.25, 0.75] for asymmetry.
4. Rectangles smaller than 8% of the parent are never split further.

### Line rendering

Black lines are simulated by using a black `background` on the container and offsetting each cell inward by `lineWidth / 2` on all sides. Line thickness decreases by one pixel per depth level (minimum 3px).

## Stack

- React 18 (UMD, no bundler)
- Babel Standalone (JSX transpilation in-browser)
- Vanilla CSS animations
