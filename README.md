# Can't shower '29 — Chat Wrapped & CS29rillion

A mobile-friendly (iOS & Android), zero-backend Spotify Wrapped & **CS29rillion** trivia site for the **Can't shower '29** Telegram group chat (`64,909` messages, `255` members, Apr 2025 – Nov 2026).

## Files
- `index.html` — NU CS '29 Terminal-Wrapped dashboard, **CS29rillion** game + Leaderboard, Story Mode, Interactive SVG Lore Map, 20-Month Chronicles, 4×4 + Full-List MBTI Matrix, and "Who Said It?" Quiz
- `data.js` — Pre-mined chat statistics, deduplicated professor rankings, CS29rillion rarity prompts, and per-member My Wrapped cards
- `README.md` — Hosting & optional Live Cloud Leaderboard setup

## Host on GitHub Pages (2 Minutes)
1. Create a new GitHub repository (e.g., `cant-shower-29-wrapped`).
2. Push the files inside `wrapped-site/`:
   ```bash
   cd wrapped-site
   git init
   git add index.html data.js README.md
   git commit -m "Add Can't shower '29 Wrapped + CS29rillion"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/cant-shower-29-wrapped.git
   git push -u origin main
   ```
3. Go to **Settings → Pages → Deploy from a branch** → select `main` / `/ (root)` → **Save**.
4. Share `https://<YOUR_USERNAME>.github.io/cant-shower-29-wrapped/` in the group chat!

## Optional: Enable Live Shared Cloud Leaderboard for CS29rillion
By default, CS29rillion saves scores locally + lets friends import/export Telegram score codes (`CS29::...`). To enable a **live shared leaderboard** for everyone using the link, edit the first two lines of `data.js`:

### Option A: JSONBin.io (Free, easiest — 1 minute)
1. Create a free bin on [jsonbin.io](https://jsonbin.io) containing `[]` (make it Public Read, or use your Master/Access Key).
2. Set in `data.js`:
   ```js
   window.CS29_LEADERBOARD_CONFIG = {
     provider: 'jsonbin',
     endpoint: 'https://api.jsonbin.io/v3/b/<YOUR_BIN_ID>',
     apiKey: '<YOUR_API_KEY>'
   };
   ```

### Option B: Supabase REST (Free)
Create a table `cs29_scores` (`name text, depth int, date text, tag text`) with public `SELECT` & `INSERT` RLS policies and set:
```js
window.CS29_LEADERBOARD_CONFIG = {
  provider: 'supabase',
  endpoint: 'https://<YOUR_PROJECT>.supabase.co/rest/v1/cs29_scores',
  apiKey: '<YOUR_SUPABASE_ANON_KEY>'
};
```
