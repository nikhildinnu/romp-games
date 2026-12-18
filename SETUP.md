# Setup: develop on a laptop, play on a tablet

## Laptop (development)
1. Install Node.js 22+ and Git.
2. `git clone https://github.com/nikhildinnu/romp-games.git && cd romp-games`
3. `npm install`
4. `npm run dev` then open http://localhost:5180 (add `?sim` to play with mouse/arrow keys, no camera).
5. `npm run check` before pushing.

## Tablet (playing)
The camera only works over HTTPS, so host the built site:
1. Sign in at vercel.com (or Netlify / Cloudflare Pages) with GitHub, and import `nikhildinnu/romp-games`.
2. Build command `npm run build`, output directory `dist` (Vercel detects Vite automatically).
3. Every push to `master` redeploys; other branches get preview links.
4. On the tablet, open the HTTPS link in Chrome, allow the camera, then menu > Add to Home screen.
5. Landscape, camera facing the room, stand back until your whole body is visible.

## No laptop?
Steps 1-3 of the tablet section can be done entirely in the tablet's browser. Code changes can be made in a Claude
session and pushed to GitHub; Vercel then redeploys by itself.

## Quick test without hosting
`npm run build && npm run play`, then expose port 4173 through a tunnel (Cloudflare Tunnel or ngrok) for a temporary HTTPS link.
