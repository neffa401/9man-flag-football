# 9Man Flag Football App

A complete flag football league management app — teams, players, live scoring, stats, standings, schedules, and more.

## Deploy in 5 Minutes (Free)

### Option 1 — Vercel (Recommended, free forever)

1. Create a free account at [github.com](https://github.com)
2. Create a new repository called `9man-flag-football`
3. Upload all these files into that repo
4. Go to [vercel.com](https://vercel.com) → "Add New Project" → import your GitHub repo
5. Click **Deploy** — Vercel auto-detects Vite/React. No settings needed.
6. Your app will be live at `https://your-project.vercel.app`

### Option 2 — Netlify (also free)

1. Go to [netlify.com](https://netlify.com) → "Add new site" → "Deploy manually"
2. Run `npm install && npm run build` locally (requires Node.js 18+)
3. Drag and drop the `dist/` folder into Netlify
4. Done — live at `https://your-site.netlify.app`

### Option 3 — GitHub Pages

1. Push this repo to GitHub
2. Go to repo Settings → Pages → Source: GitHub Actions
3. Add a workflow file (`.github/workflows/deploy.yml`):

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm install && npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

## Run Locally

Requires [Node.js 18+](https://nodejs.org)

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Build for Production

```bash
npm install
npm run build
```

Output is in the `dist/` folder — upload anywhere.

## Features

- Multiple league management with league profiles
- 9-Man Circuit A & B divisions
- Team profiles with logo, city, roster (35-man)
- Player profiles with photos and editable stats
- Live game scoring with multiple simultaneous games
- Game clock + play clock with rewind/fast-forward
- 4Q / OT / Final scoreboard with winner/loser
- Live stat recording per player (name, #, position)
- Standings for League, Circuit A, Circuit B, Combined — with bonus points
- Season schedule, weekly matchups, playoff brackets
- Stat leaders (Top 10 per category)
- Events/tournaments with images, contact, entry fee
- Referees & Rulebook with quiz + anonymous pass/fail ticker
- Suspensions & banned player/team list
- Editable theme (5 presets + custom colors)
- Editable app name, tagline, and tab labels
- Social media links per team and per league
- Current champions: Nationals FL A/B, Summer Nationals A/B
- All data stored in browser localStorage (persists offline)
