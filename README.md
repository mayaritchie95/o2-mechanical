# O2 Mechanical Ltd — Website

Website for O2 Mechanical Ltd — commercial & residential HVAC serving Newmarket and the GTA. Static HTML/CSS/JS, no build step or dependencies.

## Pages
- **index.html** — Home (hero + free quote, 24/7 emergency mention, financing, services overview, projects, reviews + "Leave a Review", service areas, lead form, FAQ)
- **about.html** — About O2 (Canadian/family owned, licensed, fast service, financing) + service-area coverage with a "do we serve your area?" checker
- **commercial.html** — Commercial HVAC services
- **residential.html** — Residential HVAC services
- **connect.html** — Contact / quote request form (name, contact info, services needed, timeline) + service-area info

## How it works
- Pure HTML + CSS + vanilla JS. No build step, no dependencies. Just open `index.html` or upload the whole folder to any web host.
- Fonts (Red Hat Display + Roboto) are bundled in `/fonts` and load locally.
- **Forms**: on submit, the form validates and opens the visitor's email app with the details pre-filled to **service@o2mechanical.ca** (no server needed). If you'd prefer leads to arrive automatically without the visitor's email app, wire the form to a service like Formspree/Netlify Forms — ask your developer.
- **Reviews**: the reviews section currently invites visitors to leave a Google review (linked to your Google profile: https://share.google/gX6gmmGU9UpTXSCGR). Once you have reviews you're happy with, that section can be swapped for review cards or a live Google review widget.

## Images
The site now uses your real O2 Mechanical job photos throughout (in `/img`). To swap any photo later, replace the file in `/img` with a new image **of the same filename** (keep the name, e.g. `img/hero.jpg`). Square or landscape JPGs around 1200px+ work best; they're cropped automatically to fit each slot.

Key filenames: `hero.jpg`, `commercial-hero.jpg`, `residential-hero.jpg`, `about-team.jpg`, `tech-working.jpg`, `van.jpg`, `commercial-building.jpg`, `contact.jpg`, the service images (`rooftop-unit.jpg`, `boiler.jpg`, `ac-split.jpg`, `refrigeration.jpg`, `ventilation.jpg`, `gas.jpg`, `ductwork.jpg`, `water-heating.jpg`, `maintenance.jpg`, `construction.jpg`, `residential-ac.jpg`, `residential-furnace.jpg`, `residential-water.jpg`, `residential-iaq.jpg`, `pool-heater.jpg`), and `project-1.jpg` … `project-6.jpg`.

Note: there was no refrigeration-specific photo in the set, so the Refrigeration card uses a commercial mechanical-room shot — swap in a walk-in cooler/freezer photo when you have one.

## Brand
- Logo: `logo.png` (transparent) and `footer-logo.png` (white wordmark for the dark footer), `favicon.png`.
- Colours are set as CSS variables at the top of `styles.css` — orange `#ed712b`, charcoal `#2b2e33`, white.

## SEO & structured data
- **Local schema (JSON-LD):** every page carries `HVACBusiness` schema with your name, address, phone, email, geo-coordinates, opening hours (24/7), service list and the GTA cities you serve. The home page adds `FAQPage` schema; Commercial and Residential add `Service` + `BreadcrumbList` schema. This is what powers rich results and Google's local/Map understanding of your business.
- **Meta:** each page has an optimized title, meta description, canonical URL, Open Graph + Twitter cards (with a share image at `img/og-image.jpg`), and geo meta tags.
- **sitemap.xml** and **robots.txt** are included and reference the sitemap.
- **IMPORTANT — domain:** all the SEO URLs use `https://www.o2mechanical.ca`. If you launch on a different domain, do a find-and-replace of `https://www.o2mechanical.ca` across the `.html` files, `sitemap.xml` and `robots.txt`.
- After launch: verify the site in **Google Search Console**, submit `sitemap.xml`, and claim/connect your **Google Business Profile** (then add its URL to the `sameAs` field in the schema for a stronger local signal). Test your schema at search.google.com/test/rich-results.

## Conversion features
- Sticky mobile **Call Now / Free Quote** bar pinned to the bottom of the screen on phones.
- Prominent 24/7 phone number in the header, hero, and footer of every page.
- Hero trust row (Licensed · Commercial & Residential · Financing) and clear primary CTAs throughout.
- Quote forms open the visitor's email pre-filled to service@o2mechanical.ca (see note above about automating lead delivery).

## Legal pages
Three legal pages are included and linked in the footer of every page:
- **privacy.html** — Privacy Policy (written for Canada's PIPEDA)
- **terms.html** — Terms of Service (Ontario governing law; quotes are non-binding, etc.)
- **accessibility.html** — Accessibility statement (references Ontario's AODA / WCAG 2.0 AA)

These are solid, honest starting templates tailored to your business. They are **not legal advice** — have them reviewed by a lawyer before launch if you want full assurance, especially if you later add online payments, analytics/tracking, or automated form handling.

## Business details baked in
- Phone / 24/7 line: 905-999-9540
- Email (leads): service@o2mechanical.ca
- Address: 320 Harry Walker Pkwy N, Unit 9, Newmarket, ON L3Y 7B8
- Service area: Newmarket + GTA, travels beyond for specialty projects
