# aswinasok.com

Single-page site: plain HTML, CSS and JS with no build step.

## Before going live
1. **Booking link:** `BOOKING_URL` in `index.html` is set to `https://calendly.com/asokaswin/free-growth-strategy-call`. In Calendly, create a 30-minute event called "Free growth strategy call" and point `BOOKING_URL` at that event's link (for example `https://calendly.com/asokaswin/free-growth-strategy-call/strategy-call`). Visitors then go straight to the call instead of choosing between event types. Add a question for "Website" and "Your growth question" to the event.
2. **Profiles:** LinkedIn, Medium and GitHub links live in the booking section, the footer and the JSON-LD `sameAs`.
3. **Lead magnet:** the "A lead magnet, running live" section links to the free Gumroad list and opens it as an on-page overlay via `gumroad.js`.

## Deploy on GitHub Pages
1. Create a public repo (named `aswinasok.com`) and upload every file in this folder.
2. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Settings → Pages → Custom domain: `aswinasok.com` (the `CNAME` file already sets this). Tick **Enforce HTTPS** once it's available.
4. At your domain registrar, add these DNS records:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `<your-github-username>.github.io`

## Optional
- **Analytics:** add a Plausible or GA4 snippet in `<head>`. CTA clicks and quiz completions are already sent as events if either is present.
- **Search Console:** verify the domain and submit `sitemap.xml`.

## Files
- `index.html`: the page, including the schema.org structured data
- `llms.txt`: a plain summary for AI assistants
- `robots.txt`: allows search and AI crawlers
- `sitemap.xml`, `CNAME`
