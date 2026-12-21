# iHelpBuild portfolio

Three.js + GSAP + Vite (TypeScript). See README.md for structure and content editing.

- Install: `npm ci`. Type-check and build: `npm run build`.
- Visual test: start `npm run dev` (port 5181) in the background, run
  `node snap.mjs`, then look at the desktop and mobile images in `shots/`.
- Hosting: Vercel project `ihelpbuildsphere`, connected to this repo. `main` is
  production (https://ihbnew.vercel.app); other branches get preview deploys.
- The owner often works from a phone: after a change, share the preview link and
  a mobile screenshot. Merge to `main` only when they ask to go live.
