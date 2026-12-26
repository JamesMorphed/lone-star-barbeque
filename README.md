# Lone Star Barbeque — website

Static homepage for Lone Star Barbeque (15 Northwood Road, Ramsgate, Kent CT12 6RR). Plain HTML/CSS/JS, no build step, no framework — this repo *is* the deploy output.

## Structure

```
index.html          the whole homepage (styles + markup + behaviour)
404.html            branded not-found page (fixes the soft-404 issue, see below)
robots.txt          allows all crawling, points at sitemap.xml
sitemap.xml         single-URL sitemap for Search Console submission
site.webmanifest    icons + theme colour for "add to home screen"
favicon.ico / favicon-*.png / apple-touch-icon.png   real favicon, built from the Texas star mark
fonts/              self-hosted Bevan + Noto Sans (woff2)
img/                photography, logo lockups, Just Eat badge, ticket-fringe pattern, menu.pdf, og-image.jpg
_headers            Cloudflare Pages cache-control rules
```

## SEO notes (September 2026 audit)

Fixed in this pass: real favicon (was a blank `data:,` placeholder), canonical tag, `robots.txt` + `sitemap.xml` (neither existed), a proper `404.html` (Cloudflare Pages was falling back to the homepage with a 200 status for every unmatched URL, a "soft 404" that confuses crawlers and Search Console), Open Graph + Twitter Card tags with a real 1200×630 share image, `schema.org` Restaurant structured data (name, address, phone, price range, cuisine, menu link), a keyword-bearing `<title>`, and explicit `width`/`height` on the two images that weren't inside an aspect-ratio-boxed container (avoids layout shift).

Deliberately not added:

- **`aggregateRating` / review schema** — Google's structured-data guidelines don't allow self-served review markup on your own site unless it's pulling genuine, attributable third-party reviews. The reviews marquee is fine as content; it shouldn't be marked up as machine-readable review schema without a real review-platform integration behind it.
- **`openingHoursSpecification`** — the exact opening time was never confirmed (see the "Friday–Sunday, until 9:30pm" caveat), so hours schema was left out rather than guessed. Add it once the opening time is confirmed, it's a genuine local-search ranking factor.
- **`sameAs` social links** — still pointing at `#` in the footer; add the real Instagram/Facebook/TikTok URLs there and they can go into the schema too.

Still open, worth doing when there's time: this is a single page, so there's no dedicated indexable URL for "menu", "about" or "find us" search intent, splitting those into real pages (or at least real subpages behind the current anchors) would help beyond what one homepage can rank for. Image files could also be served as WebP/AVIF with a build step for a Core Web Vitals bump, and the two Just Eat/social placeholders noted below are still outstanding.

## Deploying on Cloudflare Pages

1. In the Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git**, pick this repo.
2. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/`
3. Deploy. Every push to `main` redeploys automatically.
4. Add the custom domain under **Custom domains** once it's live and the client's happy with it.

There's nothing to configure beyond that — no environment variables, no functions, no database.

## Known placeholders to fill in before launch

- **Just Eat link**: every "Order" button points at Lone Star's own listing, `https://www.just-eat.co.uk/restaurants-lone-star-barbeque-ramsgate-ct12/menu`. If the listing address changes, replace it wherever it appears in `index.html` (search for `just-eat.co.uk`).
- **Social links** — Instagram / Facebook / TikTok icons in the footer point at `#`. Add the real handles when confirmed.
- **Hero photography** — no pit/fire photography was supplied, so the hero currently uses a platter shot (`img/hero.jpg`). Swap in pit/flame photography if the client shoots some.

## Live reviews (FeedSpring)

The reviews section on the homepage (`.proof`) is wired up for FeedSpring's Google Reviews "Attributes" (headless) integration, using the real feed ID:

- `<script src="https://scripts.feedspring.com/google-reviews-attrs.js" async defer></script>` is loaded in `<head>`.
- The feed container (`#reviewsTrack`, inside the scrolling `#reviewsMarquee`) carries `feedspring="google_0Az0aYJ6hQamjl3oqk1Yp"` and `feed-options="render:dynamic|limit:16"`.
- A single `<article feedspring="post" class="review-card">` acts as the template FeedSpring clones once per review it returns; `feed-field` attributes inside it (`review`, `name`, `star`/`star-inactive`) get filled in per review, and `feed-field="average-rating"` / `feed-field="total"` at the container level show the aggregate score and review count.
- Star glyphs use plain `★`/`☆` text characters rather than FeedSpring's default SVG stars, to match the brand system's rule that the star glyph is never an SVG or image; capped at 5 visible per card regardless of how many the feed returns.
- Long review text clamps to 5 lines with a trailing "…" so no card can balloon in height.
- Until the script loads (or if it's ever blocked), the static fallback text shows instead — it never fabricates a fake review, just says reviews are loading.
- A small inline-SVG Google "G" mark sits next to the aggregate rating, for attribution.

**Reviews marquee behaviour** — once FeedSpring populates the 16 review cards, a small script (bottom of `index.html`, in the same IIFE as the rest of the page's JS) duplicates the set once and auto-scrolls it left-to-right in an infinite loop:
- Hovering (desktop) or a press-and-hold (mobile) pauses it; releasing/moving away resumes it.
- A plain click (or a quick tap on mobile) toggles a persistent pause on/off, independent of hover.
- Dragging (mouse or touch) or scrolling/trackpad-swiping over it moves through the reviews manually, faster than the auto-scroll pace.
- Speed eases in and out smoothly on every start/stop/resume rather than snapping.
- Respects `prefers-reduced-motion`: the automatic scrolling is disabled, but manual drag/scroll still works.
- The duplicated (visually-looping) copy of each card is marked `aria-hidden` so screen readers only ever hear the real 16 reviews once.

This covers **Google reviews only**. Facebook Page reviews aren't available through FeedSpring, so that's left off for now.

There's also an Instagram carousel ("Follow the smoke", just above the footer), using FeedSpring's Instagram Attributes integration:

- `<script src="https://scripts.feedspring.com/instagram-attrs.js" async defer></script>` is loaded in `<head>`.
- The container carries `feedspring="inst_ItTv0xubV8xcaxzzKTNTu"` and `feed-options="render:dynamic|limit:10"`.
- A single `<a feedspring="post" class="insta-card" feed-field="link">` is the template FeedSpring clones per post — `feed-field="link"` sets the card's `href` to the post's Instagram permalink, and the `<img feed-field="img">` inside it sets the image `src`.
- It's a plain CSS horizontal scroller (`scroll-snap`, no JS slider library), so it works the same on touch and with a mouse/trackpad without any extra dependency, in keeping with the rest of the site having no build step.

## Performance pass (September 2026, mobile PageSpeed audit)

James ran Google PageSpeed Insights on mobile and asked for the performance score to be improved, since most visitors are on mobile. Fixes made, mapped to what PSI flagged:

- **Images converted to WebP** — the hero photo, the four board/gallery photos, the pit/atmosphere/shop photos and the two logo/badge PNGs (`just-eat`, `logotype-white`) are now `.webp`. The photos kept their real dimensions (they aren't actually oversized for a retina phone screen once you do the maths on the CSS display size × device pixel ratio — PSI's own "oversized image" check doesn't account for DPR); the two flat-graphic logo PNGs were genuinely ~7× larger than they're ever displayed, so those were resized down as well as converted. About 700KB shaved off the total page weight. The original `.jpg`/`.png` files have been deleted now nothing references them.
- **Cumulative Layout Shift (mobile)** — PSI's "layout shift culprits" pointed at the hero text block. The cause: `.hero`'s height was set with `vh` units, which mobile Safari/Chrome recalculate as the address bar collapses/expands on scroll, shifting the bottom-anchored hero text. Added a `min-height:min(94svh,780px)` rule after the `vh` one — browsers that support the newer `svh` (small viewport height) unit use it and stop recalculating on scroll; older browsers just keep the original `vh` rule.
- **Forced reflow** — PSI flagged a specific line reading `hero.offsetHeight` inside the scroll handler that shows/hides the sticky order bar. Reading element geometry inside a scroll handler forces the browser to redo layout on every scroll event. Fixed by caching the hero's height once (and on resize) instead of reading it every scroll tick.
- **Non-composited animation** — the ticket-fringe stripe under the header was animating `background-position`, which can't run on the compositor thread and competes with scrolling/interaction for main-thread time. Rebuilt it as a `transform:translateX` animation on an oversized inner element inside an `overflow:hidden` wrapper — same visual effect, runs on the compositor.
- **LCP (Largest Contentful Paint)** — the hero photo is the LCP element on this page. Added `fetchpriority="high"` on the `<img>` itself and a matching `<link rel="preload" as="image" fetchpriority="high">` in `<head>`, so the browser starts fetching it immediately instead of discovering it partway through parsing the page.
- **Cache lifetimes** — `/img/*` was set to cache for 7 days in `_headers`; bumped to `public, max-age=31536000, immutable` (1 year), matching `/fonts/*`, since these are versioned-by-filename assets that don't change in place.

## Photography and hero carousel (October 2026)

Photo slots in `img/`: `hero-1..5.webp` (hero carousel), `platter-wild-west`, `platter-texas-ranger`, `platter-pit-boss`, `board-chicken`, `board-smash`, `board-thighs`, `board-fries`, `pit-ribs`, plus the existing `shop.webp` for Find us.

**Cache rule:** `_headers` caches `/img/*` for a year (immutable). To change a photo, save it under a NEW filename and update `index.html`. Reusing a filename means returning visitors keep seeing the old image.

**Hero carousel:** 5 slides with a WebGL "smoke and ember" dissolve (code is the `hero` block at the end of the inline script in `index.html`).
- Slide 1 is a normal `<img>` (preloaded, so LCP and no-JS are unaffected). Slides 2 to 5 load after the page `load` event.
- It renders only during the 1.5s transitions, DPR capped at 1.5.
- Falls back to a CSS crossfade if WebGL is missing or the context is lost. Skipped entirely on Save-Data or 2g.
- Autoplay has a pause button (WCAG 2.2.2), pauses when the tab is hidden or the hero is off screen, supports dots and swipe. With `prefers-reduced-motion` there is no autoplay and no pause button.
- To add or swap slides, edit `heroSrcs` in the script and add matching width/height-consistent images (3:4 portrait crops work best).

## Google Analytics (GA4)

The GA4 `gtag.js` snippet (`G-KDQX3RKHV8`) is installed as high in `<head>` as possible, right after the charset meta tag, per Google's own install guidance — this is standard practice for tracking accuracy of page views and traffic sources. The script itself loads `async`, so its position in `<head>` doesn't block or slow down rendering.

Once this is live, check **GA4 → Reports → Realtime** for traffic starting to appear. To answer "who's coming from what source and what are they clicking on" (as asked), the next steps are typically: confirm Realtime shows visits after deploy, then look at **Reports → Acquisition → Traffic acquisition** for source/medium, and add GA4 event tracking (or just watch the automatic "click" events GA4 collects by default) for outbound clicks like the Just Eat and phone number buttons.

## Local preview

No build tooling needed — open `index.html` directly in a browser, or serve the folder:

```
python3 -m http.server 8080
```

## Page speed pass (October 2026)

- Fonts are preloaded (`bevan-400`, `noto-400`) so the hero text no longer shifts when they arrive (CLS 0.126 to 0).
- `gtag.js` (170 KB) loads after the page has settled, or on first touch/scroll. Hits are queued in `dataLayer`, so nothing is lost.
- The menu PDF only loads when the menu pop-up is opened (`data-src` on the iframe).
- Images use `srcset`: phones get `hero-N-sm`, `platter-*-640`, `board-*-480`, `pit-ribs-640`, `shop-480`. Desktop still gets the full files.
- Hero slides 2 to 5 wait for a first touch/scroll/click, or 7 seconds after load, before they download and the shader starts.
