# CLAUDE.md - AI Assistant Guide for Gierki Matma

## Project Overview

**Gierki Matma** ("Math Games") is a Polish-language educational gaming platform for teaching mathematics to children in grades 4-6 (ages ~9-12). It is a fully static site hosted on GitHub Pages at the custom domain `liczby.fun`.

### Current Games

| Game | Status | Directory | Topic |
|------|--------|-----------|-------|
| Agentka Cyferka | Live | `/agentka-cyferka/` | Parallelogram geometry |
| Kapitan Ułamek | Coming soon | — | Fractions |
| Detektyw Procent | Coming soon | — | Percentages |

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript (ES6+)** — no frameworks, no build tools
- **No package.json, no npm dependencies, no bundler**
- **GitHub Pages** for hosting, **CNAME** file maps to `liczby.fun`
- **Google Fonts** (Nunito) — the only external dependency
- **localStorage** for persisting game state across sessions
- **Web Audio API** for sound effects

## Repository Structure

```
/
├── index.html                  # Hub/landing page with game cards grid
├── CNAME                       # Custom domain: liczby.fun
├── .gitignore                  # Ignores .DS_Store, midjourney_session/
├── images/                     # Hub page images
│   ├── favicon.png
│   ├── hub-banner.png
│   ├── kapitan-ulamek.png
│   └── detektyw-procent.png
└── agentka-cyferka/            # First complete game
    ├── index.html              # Entire game in a single file (~489 lines)
    └── images/                 # 24 PNGs (~43MB) — level backgrounds, UI art
```

## Architecture & Code Conventions

### Single-File Game Architecture

Each game is a **self-contained `index.html`** with embedded `<style>` and `<script>` blocks. There is no build step — files are served directly.

### Game Code Structure (Agentka Cyferka)

The game file contains three embedded sections:

1. **CSS** (~220 lines) — uses CSS custom properties, grid, flexbox, animations
2. **HTML** — screen-based views identified by `id="scr-*"` (e.g., `scr-intro`, `scr-levels`, `scr-mission`)
3. **JavaScript** (~300+ lines) — game logic with embedded data

**Key data structure:**
```javascript
const LEVELS = [
  {
    id: 1,
    code: 'AKADEMIA',
    name: 'Akademia Agentów',
    req: 0,  // stars needed to unlock (0 = always open)
    intro: '...',
    missions: [
      {
        id: 1,
        b: 'Mission brief text',
        q: 'Question with <span> markup',
        t: 'i',    // 'i' = numeric input, 'a' = multiple choice
        u: 'cm²',  // unit label
        a: 35,     // correct answer
        e: 'Explanation HTML',
        h: ['Hint 1', 'Hint 2']
      }
      // ... 10 missions per level
    ]
  }
  // ... 5 levels total, 50 missions
];
```

**State management:**
```javascript
const KEY = 'agent_cyferka_v3';
// State shape in localStorage:
state = {
  levels: {
    1: { results: {}, history: [] },
    2: { results: {1: true, 2: false}, history: [...] }
  }
}
```

**Screen/view IDs:**
- `scr-intro` — character intro, player nick input
- `scr-levels` — level selection grid
- `scr-lvl-intro` — level briefing with typewriter effect
- `scr-map` — mission grid for current level
- `scr-mission` — individual mission gameplay
- `scr-lvl-done` — level completion with stars
- `scr-debrief` — final game summary

### Naming Conventions

- **All user-facing text is in Polish** — game content, UI labels, explanations
- **JavaScript:** camelCase (`curLvl`, `curMission`, `playerNick`)
- **Abbreviated variable names:** `lvl` (level), `mid` (mission id), `msg` (message), `res` (result)
- **CSS/HTML ID prefixes:**
  - `scr-` for screen/view containers
  - `btn-` for buttons
  - `lvl-` for level-related elements
  - `st-` for stats

### UI/UX Theme

- Spy/hacker terminal aesthetic: green-on-black CRT monitor style
- CSS variable `--g: #00ff88` for primary accent color
- Monospace fonts (`Courier New`, `Lucida Console`)
- Typewriter text reveal animation, "flash" screen transitions, blinking cursors

## Development Workflow

### No Build Step

Edit HTML/CSS/JS files directly. Changes deploy automatically when pushed to the default branch via GitHub Pages.

### Testing

No automated test suite. Testing is manual — open `index.html` in a browser and play through the game.

### Adding a New Game

1. Create a new directory at the repo root (e.g., `/kapitan-ulamek/`)
2. Add an `index.html` with embedded CSS and JS following the single-file pattern
3. Add an `images/` subdirectory for game art
4. Update the hub `/index.html` to link to the new game (replace "coming soon" lock)

### Deployment

Push to the default branch on GitHub. GitHub Pages serves the site automatically at `liczby.fun`.

## Important Guidelines for AI Assistants

1. **Language:** All user-facing text (game content, UI, explanations) must be in **Polish**. Code comments and variable names can be in English.
2. **No frameworks:** Do not introduce npm, React, Vue, or any build tooling. Keep the pure static HTML/CSS/JS approach.
3. **Single-file pattern:** Each game should be a single `index.html` with embedded styles and scripts.
4. **Image size awareness:** The repo is image-heavy (~62MB). Optimize new images before adding. Avoid unnecessary image preloads.
5. **localStorage keys:** Each game should use a unique versioned key (e.g., `agent_cyferka_v3`). Bump the version suffix when changing the state schema.
6. **Accessibility:** Follow WCAG AA standards — sufficient color contrast, `aria-labels`, keyboard navigation support.
7. **Unlock progression:** Levels unlock based on stars earned in previous levels (typically 7/10 missions needed).
8. **Mobile-first responsive design:** All games must work well on mobile devices.
9. **No external API calls** — all game data is embedded in the JavaScript. The site must work fully offline (except fonts).
