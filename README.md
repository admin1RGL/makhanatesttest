# nucreations.co.in

One-page 3D site: Next.js (static export), React Three Fiber, GSAP ScrollTrigger, Lenis, Rapier.

    npm install
    npm run dev        # http://localhost:3000
    npm run build      # writes ./out and lists missing brand details
    npm run preview    # serves ./out on http://localhost:4173

**Edit content:** `src/config/site.ts` holds brand details, flavours and all copy.

**Deploy:** upload the contents of `out/` to any static host, at the root of the domain, with HTTPS on.

**Checks (need Google Chrome installed; build first):**
`node scripts/check.mjs` tests frame rate, interactions and console errors. `npm run shots` screenshots every section into `shots/`.
`node scripts/stills.mjs` re-renders the no-WebGL / reduced-motion images and `public/og.jpg`; run it after changing the scene or flavours, then build again.

**Handy URLs:** `?still` shows the still version, `?q=low` or `?q=high` forces a quality level.
