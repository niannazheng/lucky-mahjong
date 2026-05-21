# Lucky Mahjong

A casino table game prototype. Caribbean Stud-style play with mahjong tiles — build a winning 7-tile hand, beat the dealer, get paid.

Self-contained single-file build. No backend, no install, just open in a browser.

## Share with friends — fastest path

1. **Download** this folder (or the zip it came in)
2. Go to [vercel.com/new](https://vercel.com/new) — sign in with GitHub, Google, or email (free)
3. **Drag the folder onto the page** (or zip it and upload)
4. Click **Deploy** — about 30 seconds later you have a live URL like `lucky-mahjong-abc123.vercel.app`
5. Send that URL to anyone — works on desktop, mobile, anywhere

The free tier handles plenty of traffic. No credit card needed.

## Alternative deployment options

### Vercel CLI (if you prefer terminals)

```bash
npm install -g vercel
cd lucky-mahjong-vercel
vercel
```

Accept the defaults when prompted. The CLI gives you the URL when it's done. Run `vercel --prod` later to push updates.

### GitHub-connected (best if you want to keep iterating)

1. Push this folder to a new GitHub repo
2. On [vercel.com/new](https://vercel.com/new), click **Import Git Repository** and pick the repo
3. Click **Deploy** — every future `git push` redeploys automatically

### No-deploy: just open the file

If you don't want to deploy at all, `index.html` works fine when opened directly in a browser (`file://...`). Send the file as an email attachment or in a Drive folder.

## What's in here

- `index.html` — the whole game (HTML + CSS + JS inline, ~140 KB)
- `vercel.json` — minimal Vercel config (disables HTML caching so redeploys show up immediately)
- `README.md` — this file

## How to play

The game walks new players through it on first launch (title screen → instructions → table). The quick version:

1. Pick a chip, click the **Ante** circle to place your bet
2. Optionally add side bets (**Pure Suit**, **Lucky 8s**)
3. Press **Deal** — you get 7 tiles face-up, dealer gets one face-up + six face-down
4. Mark up to 3 of your weakest tiles with ✕, then **Draw** (raises 2× your ante) or **Stand** (keep your hand)
5. Dealer reveals their hand. Higher rank wins. Dealer must qualify with at least One Pair.

**Hand ranks (best to worst):** Pure Dragon (Pung of 9s + Pair of 8s, 100:1) · Pung + Pair (8:1) · Chow + Pair (3:1) · Two Pair (1:1) · One Pair (1:1) · High Card (loss)

The bigger wins (Chow+Pair and above) trigger a celebration — screen shake, color flash, and a cascade of gold coins for the biggest hands.

## Features to point your friends at

- **`?`** button (bottom-right) — full paytable and rules
- **Lucky Beginner Mode** pill (top-left) — turns on by default. Stops weak hands from auto-losing while you're learning. Toggle it off for the real house edge.
- **Backtick (`)** or the `</>` badge — opens a debug panel for forcing specific hands and outcomes (mostly useful for showing off the celebration tiers)

## Notes

- Wallet starts at $1,000 and resets on page refresh — this is a prototype, no persistence
- Designed for desktop; mobile-responsive but tighter screens lose some breathing room
- House edge is ~4.67–5.81% on the main bet, higher on side bets (Pure Suit ~8.76%, Lucky 8s ~10.02%)
