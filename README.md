# The Corner Barber: website

A static multi-page site with no build step and no dependencies. Booking stays on the client's Square Appointments page, opened as an external link.

## Pages and URLs

| URL         | File            | Page identifier |
|-------------|-----------------|-----------------|
| `/`         | `index.html`    | `// HOME`       |
| `/about`    | `about.html`    | `// ABOUT`      |
| `/services` | `services.html` | `// SERVICES`   |
| `/gallery`  | `gallery.html`  | `// GALLERY`    |
| `/contact`  | `contact.html`  | `// CONTACT`    |
| any unknown | `404.html`      | `// 404` (noindex) |

`vercel.json` turns on `cleanUrls`, so `/about` serves `about.html`, and `/about.html` and `/about/` redirect (308) to `/about`. Direct visits and refreshes on every URL return the page, not a 404.

## Other files

```
css/styles.css      design tokens + all styles
js/main.js          mobile menu (the active page is set in each page's HTML with aria-current="page")
img/                WebP service icons, logo, favicon, apple-touch-icon
sitemap.xml         the five public pages
robots.txt          points to the sitemap
vercel.json         clean URLs, no trailing slash
```

All asset and page links are root-relative (`/css/…`, `/about`), so they work from any URL.

## Domain

Canonical tags, `og:url`, `sitemap.xml`, `robots.txt` and the JSON-LD `url` all use `https://thecornerbarberdemo.vercel.app`. When a custom domain is connected, find and replace that value across all files, then redeploy.

## Still needed from the client

- Business hours and address/phone (Contact page placeholders). Once supplied, also add them to the JSON-LD on the home page.
- Photos for the Gallery page (6 placeholder slots).
- Rename the Square business from "My Business" to "The Corner Barber".

## Deploy

Replace the repository contents with this folder (on a feature branch), push, check the Vercel preview deployment, then merge to production. Vercel settings: Framework preset **Other**, no build command, output directory `/`. No environment variables.
