Conversation Log
You are the Documentation Agent for ChaosCanvas-2. Write a clean, concise README.md covering: a one-sentence pitch, the Neon Future theme, the 4 adversarial AI personas (78-Yr Accessibility Advocate, Rage-Clicking Gamer, Colorblind User, Distracted Commuter), the 4 UI states (empty, loading, success, error), and how to run index.html locally.

Checking the contents of the workspace before drafting README.md.

I created README.md based directly on index.html. It covers:

One-sentence pitch (plus a brief note that the current app is a client-side static prototype using FileReader and simulated scans).
Neon Future theme (dark void #05050d grid backdrop, cyan/violet/pink accents, glassmorphic .neon-card surfaces, glowing CTAs, shimmer loaders, Tailwind CDN, and the 390px Mobile Preview toggle).
All 4 adversarial AI personas with their exact severity badges and insights: 78-Yr Accessibility Advocate (HIGH), Rage-Clicking Gamer (HIGH), Colorblind User (MED), and Distracted Commuter (LOW).
All 4 UI states (empty, loading, success, error), their DOM sections, triggers, and interactive state-switcher pills.
Local run instructions for opening index.html directly (Windows/macOS/Linux) or serving it with python -m http.server 8000.
# ChaosCanvas-2
ChaosCanvas-2 unleashes four adversarial AI personas on your UI screenshot or code to catch accessibility, contrast, and interaction flaws before you ship.
> **Note:** This repository is a self-contained static prototype ([index.html](./index.html)). Screenshot uploads stay in the browser via `FileReader`, and stress-test scans run as a client-side simulation.
## Neon Future Theme
Built with Tailwind CSS (via CDN) and custom CSS in `index.html`, the **Neon Future** UI pairs high-contrast legibility with a dark sci-fi palette:
- **Backdrop:** Deep void (`#05050d`) layered with a subtle `32px` grid and radial cyan/magenta glows.
- **Accents:** Neon cyan (`#00f0ff`), violet (`#8b5cf6`), and neon pink (`#ff00aa`) gradients for CTAs and active states.
- **Surfaces & Motion:** Glassmorphic cards (`.neon-card` with blur and cyan border glow), glowing primary buttons (`.neon-btn-primary`), and shimmer skeleton loaders.
- **Responsive Preview:** Includes a **Mobile Preview** header toggle that constrains the workspace to `390px` width.
## Adversarial AI Personas
Each scan evaluates the target screen through four persona lenses, displayed with severity badges in the **Success** state:
| Persona | Severity | Sample Insight |
| :--- | :--- | :--- |
| **78-Yr Accessibility Advocate** | `HIGH` | Increase secondary label font size above `12px` for low-vision readability on mobile screens. |
| **Rage-Clicking Gamer** | `HIGH` | Primary button should show a loading lock immediately on click to prevent duplicate runs. |
| **Colorblind User** | `MED` | Pair status colors with clear icons and text labels so alerts never rely on hue alone. |
| **Distracted Commuter** | `LOW` | Thumb-friendly full-width buttons make one-handed mobile testing effortless. |
## UI States
You can jump between all four states anytime using the **Preview UI State** pill bar, or trigger them through the page controls:
1. **Empty** (`#state-empty`) — Prompts you with **No UI loaded yet**, offering **Upload Screenshot** and **Run Demo Stress Test** actions.
2. **Loading** (`#state-loading`) — Shows a pulsing `ANALYZING` status above shimmering skeleton placeholders for the preview and four persona cards (simulated `1.1s` delay).
3. **Success** (`#state-success`) — Displays `SCORE: 82 / 100`, the scanned target (demo checkout screen or uploaded image) overlaid with an SVG heatmap/gaze-path, the four persona insight cards, and **Run Another Scan**.
4. **Error** (`#state-error`) — Displays **Could not analyze this screen** for simulated timeouts with a **Retry Scan** button (also reachable via **Simulate Error State**).
## Run Locally
No build step or package installation is required (an internet connection is needed for the Tailwind CSS CDN).
### Option 1: Open directly
