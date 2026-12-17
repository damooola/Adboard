# Current state

Updated: 2026-12-17

- First local web prototype implemented with dependency-free HTML/CSS/JavaScript and a Node.js development server.
- Responsive HeyClicky-inspired noticeboard design, original CSS ad creatives, desktop-window details and warm sage/paper palette.
- Implemented interest selection, personalised feed, category filters, timed demo views, duplicate reward prevention, demo balance and activity history.
- Implemented local advertiser drafts with brand, headline, creative message, audience interest, budget and goal.
- Interests, reward history and campaign drafts persist in browser localStorage.
- All rewards are simulated. Redemption only explains future availability. No authentication, backend, payment, video verification, campaign delivery or reporting.
- `npm run check` passed. `node tests/flows.mjs` passed behavioural checks for filtering, reward timing, duplicate prevention, persistence, history, campaign saving and escaping.
- Local server starts at http://localhost:5173 with elevated localhost permission in this environment.
- No installed browser automation tool; actual browser layout/accessibility review remains outstanding.
- Local Git repository initialised on `main`; initial prototype committed (`bad4cb4`). Public GitHub repository created at https://github.com/damooola/Adboard; `main` pushed and tracks `origin/main`. No work in vault-mobile-2.

## Next task
Review desktop and mobile visuals in a browser with the user, refine the direction, then decide the backend/authentication and pilot scope.
