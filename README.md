# Divine Treasures: demo site

Demo website concept for **Divine Treasures Fine Gifts & Home Decor**, 719 S Main St on the Georgetown Square, TX 78626, (512) 688-5184. Gifts, jewelry, clothing, home decor and chocolate truffles. Online it only has a Facebook page.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Georgetown (Central) time. The owner edits one file: `data/hours.json` (holidays and a banner message go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks; they are demo-only and send nothing. Wire to a real endpoint and validate on the server before launch.
- **Images:** optimized WebP photos from the public Google Maps listing (contributor shots). Swap for the owner's own photos or get permission before launch.

## Pain points it answers
- Low visibility next to busier Square shops, and nothing to browse once tourists leave: a **"New on the shelves" lookbook** with filters (jewelry, home, clothing, sweets) the owner can refresh weekly.
- People who see something on Facebook can't reserve it: a **"Hold an item" form**.
- Holiday hours are hard to find: live hours with holiday exceptions in `data/hours.json`.
- Gift-givers don't know where to start: a short **gift-idea guide**.

## Look
Cormorant Garamond (italic display) + Outfit (text). Plum, champagne and blush, with arched "shop window" frames.

## To confirm (marked * on the site)
- **That the shop is still open.** Hours come from an older public listing; the move to 719 S Main was in 2019.
- All products and prices on the cards are placeholders for the shop's own photos.
- Christmas Eve/Day hours are placeholders.
