# CSS Challenge

Three focused CSS exercises built with plain HTML and CSS (no JavaScript, no libraries).

## Challenges
| Page | What it shows |
|---|---|
| `flexbox.html` | Feature cards and testimonials in a Flexbox row (3 across on desktop, stacked below 768px), using `justify-content`, `align-items`, `gap` and flexible widths, with hover effects. Also a call-to-action strip aligned with `space-between`. |
| `grid.html` | A dashboard with 8 cards in `repeat(4, minmax(0, 1fr))` columns that becomes 2 and then 1 column, plus a 6-tile `auto-fit` gallery. |
| `animation.html` | Button hover, loading spinner, fade-in reveal, card lift and animated underline link, using `transition`, `transform` and `@keyframes`. Motion is reduced with `prefers-reduced-motion`. |

## File structure
```
css-challenge/
├── index.html
├── flexbox.html
├── grid.html
├── animation.html
├── css/
│   ├── base.css        shared tokens, typography, header, cards
│   ├── flexbox.css
│   ├── grid.css
│   └── animation.css
├── screenshots/
│   ├── flexbox-desktop.png
│   ├── flexbox-mobile.png
│   ├── grid-challenge.png
│   └── animation-component.png
└── README.md
```

## Setup
Open `index.html` in a browser. To deploy, enable GitHub Pages for the `main` branch.
---

## CSS Layout & Animation Challenge

### Objective
Practise CSS layout (Flexbox and Grid) and pure-CSS animation techniques through a set of small challenges.

### Tech Stack
- HTML5
- CSS3 (keyframes, transitions, Grid, Flexbox)
- Tailwind CSS (CDN)
- JavaScript
- Lucide Icons

### Features Implemented
- Flexbox challenge with desktop and mobile views
- CSS Grid challenge with a grid overlay toggle
- Button hover effects (lift, glow, ripple)
- Loader and spinner animations with pause / play control
- Fade-in sequences that can be re-triggered
- Layered and positioned element demos

### Live Link
 (https://claude.ai/artifact/DpCk1maAhPpJQd7YyySQnu)
### Git Hub Link
 https://psaikiran2002.github.io/Week-1-Assignments-CSS-Layout-Animation-Showcase/

 ### Screenshots
![Flexbox desktop view](screenshots/flexbox-desktop.png)
![Flexbox mobile view](screenshots/flexbox-mobile.png)
![Grid challenge result](screenshots/grid-challenge.png)
![Animation component state](screenshots/animation-state.png)

### Author: P saikiran

GitHub: @Psaikiran2002

LinkedIn: https://www.linkedin.com/in/pilli-saikiran-500a61235

Email: saikiran.reddi2002@gmail.com
---


## Notes
- Absolute positioning is used only for the animated underline pseudo-element.
- Responsive behaviour was checked at 390px, 768px and 1280px widths.
