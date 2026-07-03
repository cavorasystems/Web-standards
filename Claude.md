# Global Web Development Standards

These rules apply to every webpage or website built in any project.

---

## Required files at the root of every web project

- `robots.txt` — tells Google it can crawl the site, points to sitemap
- `sitemap.xml` — lists all public pages with last-modified date
- `404.html` — branded error page matching the site design, with a "Back to home" link
- `CLAUDE.md` — project-specific notes (tech stack, client info, conventions)

---

## Every HTML page must include in `<head>`

### SEO basics
<meta name="description" content="..." />
<link rel="canonical" href="https://DOMAIN.com/PAGE" />

### Open Graph (social sharing previews)
og:image must ALWAYS be an absolute URL — never a relative path like assets/img/foo.jpg
<meta property="og:type" content="website" />
<meta property="og:site_name" content="SITE NAME" />
<meta property="og:title" content="..." />
<meta property="og:description" content="..." />
<meta property="og:image" content="https://DOMAIN.com/assets/img/social-preview.jpg" />
<meta property="og:url" content="https://DOMAIN.com/" />

### Twitter / X card
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="..." />
<meta name="twitter:description" content="..." />
<meta name="twitter:image" content="https://DOMAIN.com/assets/img/social-preview.jpg" />

### Icons
<link rel="icon" type="image/png" href="assets/img/favicon.png" />
<link rel="apple-touch-icon" href="assets/img/favicon.png" />
Both are required. apple-touch-icon shows when someone saves the site to their iPhone home screen.

### Schema.org structured data
For any business or service website, always include JSON-LD structured data.
This feeds Google's search results with business info (name, location, services).

---

## HTML structure

Always wrap page content in a main landmark so screen readers can navigate:
<nav aria-label="Main navigation">...</nav>
<main id="main-content">
  <!-- all page content here -->
</main>
<footer>...</footer>

Every section must have aria-labelledby pointing to its heading:
<section id="services" aria-labelledby="services-heading">
  <h2 id="services-heading">Our Services</h2>
</section>

---

## Contact / CTA

Never use a bare mailto: link as the primary contact method.
On many phones it silently does nothing — the visitor disappears.

Always use Formspree (free tier, no backend needed).
Go to formspree.io, sign up free, create a New Form, paste the ID into the form action URL.

---

## Video on websites

- Set preload="metadata" in HTML — loads only duration/poster, not the full file
- If a video needs to be seekable (scroll-driven hero), switch to preload="auto" in JavaScript after page load, desktop only
- Never use preload="auto" in HTML when there are multiple videos

---

## Accessibility checklist

Before shipping any page:
- main landmark wraps the page content
- Every section has aria-labelledby pointing to its heading ID
- nav has aria-label="Main navigation"
- All form inputs have a label with matching for and id
- All images have alt text (decorative images use alt="")
- apple-touch-icon is declared
- og:image uses an absolute URL
- Animations respect prefers-reduced-motion

---

## Analytics

Every site needs analytics before it goes live. Ask the client first.
Recommended: Plausible Analytics (privacy-respecting, $9/month) or Umami (self-hosted, free).
Do not add Google Analytics without confirming with the client.

---

## Before marking any site as done — run this list

1. All meta tags present (description, canonical, OG, Twitter, icons)
2. og:image is an absolute URL
3. Schema.org JSON-LD block included
4. Contact form using Formspree (not mailto:)
5. main landmark and section aria-labelledby in place
6. robots.txt, sitemap.xml, 404.html exist at repo root
7. Video uses preload="metadata" in HTML
8. Analytics discussed with client
