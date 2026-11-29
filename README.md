> **نسخة مدمجة:** كل صفحة HTML هنا فيها الـ CSS والـ JS جواها (inline) — مفيش فولدرات css/ أو js/ منفصلة. بس لسه محتاجة فولدر assets/ جنبهم.

# AFTERSTATIC — Website

A multidisciplinary cultural ecosystem born in Alexandria, Egypt. Built with plain HTML5, CSS3, and vanilla JavaScript — no frameworks, no build step.

## Running it locally

No build tools required. Because the JS uses `fetch`-free, same-origin relative paths and the browser blocks some features (like ES modules or certain asset loads) over `file://`, serve the folder with any static server:

```bash
cd afterstatic
python3 -m http.server 8080
# then open http://localhost:8080
```

Or use the VS Code "Live Server" extension, or any static host (Netlify, Vercel, GitHub Pages, S3).

## File structure

```
afterstatic/
├── index.html          Homepage — full cinematic 10-section experience
├── events.html          Filterable event grid (all / upcoming / past / genre)
├── event.html            Reusable event detail template (reads ?id=… )
├── about.html            Vision, mission, DNA, philosophy, Alexandria, future
├── community.html        Belonging, community features, email signup
├── contact.html          Contact info + message form (front-end only)
├── css/
│   └── style.css         Full design system: tokens, layout, components
├── js/
│   ├── main.js            Nav, cursor, grain, scroll reveals, transitions, forms
│   ├── events.js           Event data source + homepage/grid rendering
│   └── event.js            Event detail page population + FAQ accordion
├── assets/
│   ├── images/             Placeholder editorial imagery — replace freely
│   ├── videos/              Drop an optional hero video here (see below)
│   ├── icons/                favicon.svg
│   └── logo/                  Drop a real AFTERSTATIC logo file here if available
└── README.md
```

## Replacing placeholder content

**Images.** Every image referenced on the site lives in `js/events.js` under the `ASSETS` object, plus direct `src` paths in the HTML. Replace files in `assets/images/` with real photography using the same filenames, or update the paths in `ASSETS` / the HTML `src` attributes.

**Hero video.** The hero currently uses a static image. To use a video instead, replace the `<img>` inside `.hero-media` in `index.html` with:

```html
<video autoplay muted loop playsinline poster="./assets/images/hero.jpg">
  <source src="./assets/videos/hero.mp4" type="video/mp4">
</video>
```

**Events.** All event data lives in a single array at the top of `js/events.js`. Add, edit, or remove event objects there — both the homepage scroller and the `/events.html` grid render from this one source. Each event's `id` is used in the URL for its detail page: `event.html?id=afterstatic-007`.

**Ticket links.** Any event without a confirmed ticket URL uses the literal placeholder string `"TICKET_URL"` — replace it with the real link when available. Do not point it at a real ticketing domain until one exists.

**Contact / emails / phone / social links.** Search the HTML files for `EMAIL_PLACEHOLDER`, `TICKET_URL`, and `href="#"` on social icons — replace with real values before launch.

**Logo.** The site currently uses a text wordmark (`.logo` class, "AFTERSTATIC"). If a logo asset becomes available, place it in `assets/logo/` and swap the `<a class="logo">` markup in each page's header/footer for an `<img>`.

## Design system

Color, type, spacing, and layout tokens are defined as CSS custom properties at the top of `css/style.css` (`:root`). Adjust values there to retune the entire site consistently — components consume the tokens rather than hardcoded values.

- **Color:** black / white / silver base, deep red primary accent, toxic green and cold blue reserved for rare, sparing use.
- **Type:** Space Grotesk (display), Inter (body), IBM Plex Mono (labels/metadata/eyebrows).
- **Grid:** 12-column on desktop, fluid `clamp()`-based spacing and type throughout.
- **Motion:** all scroll reveals and the custom cursor respect `prefers-reduced-motion`.

## Future integration

The codebase is structured so a CMS, ticketing API, database, newsletter provider, analytics, or payment system can be wired in later without restructuring:

- Event data is a single JS array (`events.js`) — trivial to swap for a `fetch()` call to a real API.
- Forms (`community.html`, `contact.html`, homepage) are front-end only and show a confirmation message on submit — wire the `submit` handlers in `main.js` to a real endpoint when ready.
- No fake backend behavior, analytics, or tracking scripts have been added — add your own when accounts exist.

## Accessibility

Semantic landmarks, heading hierarchy, skip link, visible focus states, alt text on all images, keyboard-operable navigation and FAQ accordion, and full `prefers-reduced-motion` support are implemented throughout.
