# Carbon Footprint Estimator

A simple, self-contained web app to estimate carbon emissions from transport. Built with plain HTML, CSS, and JavaScript. Includes dark mode, validation, and a local persistent history. The scan feature has been removed per project requirements.

## Features
- Transport emissions calculator (car, bus, train, walk)
- Inline validation and clear results
- Dark mode toggle (persisted)
- Local history stored in your browser (clearable)
- Responsive UI with modern card layout

## Tech Stack
- HTML
- CSS
- JavaScript (no frameworks)

## Project Structure
```
scan-main/
├─ index.html          # Main app (root for GitHub Pages)
├─ README.md
├─ LICENSE             # MIT
└─ scan-main/
   └─ scan/
      └─ scaaaan.html  # Legacy location (kept for reference)
```

## Getting Started
1. Download or clone this repository.
2. Open `index.html` in your browser.
   - Recommended: use a local server for best experience (e.g., VS Code Live Server or `npx serve`).

### Run with a simple local server (optional)
- VS Code: Right-click `index.html` → "Open with Live Server".
- Node.js (if installed):
  ```bash
  npx serve .
  ```
  Then open the printed URL (it should serve `index.html`).

## Usage
1. Choose a transport mode.
2. Enter the distance in kilometers.
3. Click "Calculate" to view estimated emissions.
4. Your calculations are saved in History; click "Clear History" to remove them from this device.

## Customization
- Emission factors are defined in `scaaaan.html` inside `calculateTransportEmissions()`:
  ```js
  const factors = { car: 0.21, bus: 0.05, train: 0.02, walk: 0 };
  ```
  Adjust these values as needed.

## Deployment
### GitHub Pages
1. Commit your changes and push to GitHub.
2. In GitHub repo Settings → Pages:
   - Source: select your branch (e.g., `main`).
   - Build and deployment: choose "Deploy from a branch".
   - Branch: select `main` and `/root` (since `index.html` is at repo root).
3. Save. After a few minutes, your site will be live at the provided URL.

### Netlify/Vercel (optional)
- Set the publish directory to the repository root (contains `index.html`).

## Screenshots (optional)
Add screenshots or a short GIF of the app here.

## Contributing
Issues and pull requests are welcome. Please keep the app lightweight and dependency-free.

## License
MIT License. See `LICENSE` file.
