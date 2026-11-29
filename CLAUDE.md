# Cadence website: project brief for Claude Code

Cadence (founderscadence.com) is an independent development arm for venture portfolios, based in Barcelona.
Founder: Rodin Affourtit. Partner: Stefan van Eerde (Shadow Leaders, a network of about 80 specialists).

## The product, in one system
1. **The Check**: a private 15-minute interview (Cadence Intelligence) that each founder does alone, then a free conversation with a person and one step for the week.
2. **The Sprint**: six to eight weeks on one problem, with one goal and one number, and someone who has solved it before (a founder coach, a certified psychologist for founder load, or an expert from Shadow Leaders).
3. **The check-in**: fifteen minutes every three months.
4. **The Cadence Weekend**: once a year, four founding pairs at a private lakehouse on Lake Banyoles, near Girona.
5. **For funds**: the free Portfolio Pulse, an aggregate view of the portfolio. Funds only see counts across five teams or more.

## Hard rules (never break these)
- Funds only ever see aggregates of **5 or more teams**. Never individual teams, never individual founders, never who took part, never anyone's words.
- Never show share splits, equity or cap-table details anywhere on the site.
- **No invented endorsements, testimonials, logos or people presented as real.** Names of researchers, experts and coaches must belong to real people who agreed to be shown, or be clearly marked as example profiles.
- University logos (VU Amsterdam, Universitat de Barcelona, Esade) and the line "Method developed with researchers from" go live only once each institution has confirmed in writing. They are not on the site now.
- Any example data is labelled "Example". Never present it as client results.
- Never use the words "Trojan horse", or any wording that makes the free Pulse or the free Check sound like bait.
- No prices on the site. "AI" at most once per page; otherwise say "Cadence Intelligence", and use it sparingly.
- Not therapy, not mediation.
- Tone: product and system, scientific and calm. Not dreamy, not retreat-y, not churchy. Short sentences, no hype.

## Working rules
- Work on the session's `claude/*` branch. **Every push to `main` goes live**, so push to `main` only when Rodin says "publish".
- Before publishing, show a preview (an Artifact built from the page with CSS, JS and fonts inlined) and check desktop (1440) and phone (390) with Playwright: no page errors, no horizontal overflow.
- After a push to `main`, poll the live page with curl until the change shows (about 1 to 2 minutes), then confirm.
- Keep `drafts/` out of the deploy (it is outside `site/`).

## Site structure (plain static HTML, no build step)
- Public pages in `site/`: `index.html` (funds home, /), `founders.html`, `method.html`, `pulse.html`, `weekend.html`, `trust.html`, `about.html`, `contact.html`. Legal: `privacy.html`, `aviso-legal.html`. `partner.html` is unlisted (blocked in robots.txt).
- Header on every page: Cadence · For funds · For founders · The method · The weekend · Trust · About · one clay button.
- `site/site.css`: shared styles and brand tokens in `:root`. Page-specific styles live in a `<style>` block in each page (prefixes such as `fx-` founders, `hx-` home, `mz-`/`me-` method).
- `site/site.js`: shared motion. `data-rv` reveal on scroll, `data-count`, `data-draw`, `data-par` and `data-mv` parallax. The `.mo` class on `<html>` means motion is allowed; everything must still work with reduced motion.
- Fonts are self-hosted in `site/fonts` (`fonts.css`). Instrument Serif and Inter Tight are preloaded on every page.
- Older pages (`privacy`, `aviso-legal`, `partner`) still use `site/css/` and `site/js/`.
- Photos in `site/img/` (weekend photos have `-900` phone versions), share images in `site/img/share/`, people in `site/img/people/`.
- SVG illustrations are inline in the HTML. Edit them in place.

## Brand
- Colours (tokens in `site.css`): paper surface, ink text, clay #a8472a (primary buttons), sun #e9a07f, water blues `--d1` to `--d4`, signal #5fe0b9 (data accents on dark), panel #0e1926.
- Type: Instrument Serif (display), Inter Tight (body), JetBrains Mono (labels and readouts).
- Light pages; data, trust and Intelligence parts are dark.

## Calls to action
- Founders: "Start your free Check" → https://app.founderscadence.com/start (new tab).
- Funds: "Start a free Portfolio Pulse" → `pulse.html`; booking a call → https://cal.com/founderscadence/30min-cadence (new tab).
- Weekend: "I'm interested" → `contact.html`.
- There are no forms on the site.

## SEO and analytics (set up 29 Nov 2026)
- Every public page has a canonical link, Open Graph and X cards with its own share image (`img/share/<page>.jpg`), and Organization JSON-LD (with the LinkedIn company page). The weekend page also has FAQPage JSON-LD.
- `sitemap.xml` (8 pages), `robots.txt` (with Sitemap line) and `llms.txt` are live. When a page is added or removed, update all three.
- Google Search Console (Domain property) and Bing Webmaster Tools are set up, and all 8 pages were submitted.
- Cloudflare Web Analytics: the beacon snippet (token `84785a7e4aa647b3b1377d1dcd684222`) sits before `</body>` on every page. Add it to any new page. The privacy policy already mentions it.
- Lighthouse, 29 Nov: SEO 100 on every page, desktop speed 98 to 100, mobile 94 to 100.
- Checklist and notes: Notion page "Website SEO and AI search day" (Cadence HQ → Tasks).

## Waiting for confirmation (live on the site now)
- Reinier Kobus and Craig Pritsky (Shadow Leaders) shown as example experts on the method page: their consent.
- "Certified psychologist" (method and trust pages, `llms.txt`).
- "About 80" experts in the Shadow Leaders network.
- "Paid for by your fund" in the founders hero.
- Example numbers (runway 9 → 15 months, Pulse dashboard counts), all labelled "Example".

## Hosting
- Cloudflare Workers static assets (`wrangler.jsonc`, assets directory `site`), deployed from `main` through the GitHub integration. Pretty URLs work (`/founders`, `/method`). The domain registrar is also Cloudflare.
- Keep it static until the platform starts. The platform (Check, reports, fund dashboard) is a separate app at app.founderscadence.com, on Supabase (EU region).
