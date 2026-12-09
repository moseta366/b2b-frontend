# B2B Commerce - Dealer Finder (React, static)

A static React front end (Vite) for the B2B commerce backend. It has two modes:

- **Demo mode** (default): works with no server, using fictional sample data. Good for showing the project anywhere.
- **Live mode**: connects to the real FastAPI backend (Settings tab: API URL, email, password).

Screens: Overview, Find dealers (company website to dealer list, CSV export), Scrape a website, Settings.

## Run it

You need Node.js 20.19+ or 22.12+ (the current LTS).

```bash
npm install
npm run dev
```
Open the address it prints (usually http://localhost:5173).

## Use it with the real backend (Live mode)

1. Start the backend: `uvicorn app.main:app --reload --port 8001`
2. In the app open **Settings**, choose **Live**, keep the API URL `http://127.0.0.1:8001/api/v1`, and log in.
3. The backend must allow this origin (CORS). By default it allows all origins for local development.

## Build a static site

```bash
npm run build
```
This creates the `dist` folder: plain HTML, CSS and JavaScript. Upload that folder to any static host
(Netlify drag-and-drop, Vercel, Cloudflare Pages, GitHub Pages).

Note: a site served over https can only reach an https API, so Live mode on a deployed site needs the backend
deployed with https (for example on Render).

## Files

| File | Purpose |
|---|---|
| `src/App.jsx` | Page shell, tabs, and mode/login settings |
| `src/api.js` | API client: demo mode (sample data) and live mode (real backend), CSV helper, safe-link helper |
| `src/demoData.js` | Fictional sample dealers and a sample scrape result |
| `src/components/Overview.jsx` | Project overview |
| `src/components/DealerFinder.jsx` | Dealer discovery form, job progress, leads table, CSV export |
| `src/components/Scraper.jsx` | Scrape one website and show its public business details |
| `src/components/Settings.jsx` | Demo/Live switch and login |
| `src/styles.css` | Styling |
