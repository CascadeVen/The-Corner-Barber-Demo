# The Corner Barber: website

A static one-page site with no build step and no dependencies. Booking goes through the client's existing Square Appointments page.

## Files

```
index.html          page markup, SEO meta, LocalBusiness (HairSalon) structured data
css/styles.css      design tokens + all styles (desktop, tablet ≤960px, mobile ≤720px)
js/main.js          mobile menu + current-section nav state (no libraries)
img/                WebP service icons, logo, favicon, apple-touch-icon
robots.txt          replace YOUR-DOMAIN before launch
sitemap.xml         replace YOUR-DOMAIN before launch
```

## Before launch

1. Replace the two `[Client to provide: …]` placeholders in the "Plan your visit" section (hours; address and phone).
2. Once hours and address are confirmed, add `address`, `telephone` and `openingHoursSpecification` to the JSON-LD block in `index.html`, using the same values shown on the page.
3. Replace `YOUR-DOMAIN` in `robots.txt` and `sitemap.xml`, and uncomment the canonical tag in `index.html`, all using the same preferred format (www or non-www).
4. In Square, rename the business from "My Business" to "The Corner Barber". The booking page title currently shows "My Business".

## Deploy (Vercel)

1. Push this folder to a GitHub repository (feature branch first).
2. Import the repo in Vercel. Framework preset: **Other**. No build command. Output directory: `/`.
3. Check the preview deployment, then merge to the production branch.
4. Add the custom domain in Vercel, set the preferred www/non-www redirect, and confirm HTTPS.

No environment variables or secrets are required.
