# O2 Mechanical Ltd — Website

A 5-page static website for O2 Mechanical Ltd, built in the style of the Accelerate Plumbing template, rebranded for O2 Mechanical (commercial & residential HVAC, Newmarket & the GTA).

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
- **Reviews**: the review cards are placeholders. The "Leave a Review" button links to your Google profile (https://share.google/gX6gmmGU9UpTXSCGR). Replace the placeholder cards with real reviews, or embed a live Google review widget.

## Images
The site now uses your real O2 Mechanical job photos throughout (in `/img`). To swap any photo later, replace the file in `/img` with a new image **of the same filename** (keep the name, e.g. `img/hero.jpg`). Square or landscape JPGs around 1200px+ work best; they're cropped automatically to fit each slot.

Key filenames: `hero.jpg`, `commercial-hero.jpg`, `residential-hero.jpg`, `about-team.jpg`, `tech-working.jpg`, `van.jpg`, `commercial-building.jpg`, `contact.jpg`, the service images (`rooftop-unit.jpg`, `boiler.jpg`, `ac-split.jpg`, `refrigeration.jpg`, `ventilation.jpg`, `gas.jpg`, `ductwork.jpg`, `water-heating.jpg`, `maintenance.jpg`, `construction.jpg`, `residential-ac.jpg`, `residential-furnace.jpg`, `residential-water.jpg`, `residential-iaq.jpg`, `pool-heater.jpg`), and `project-1.jpg` … `project-6.jpg`.

Note: there was no refrigeration-specific photo in the set, so the Refrigeration card uses a commercial mechanical-room shot — swap in a walk-in cooler/freezer photo when you have one.

## Brand
- Logo: `logo.png` (transparent) and `footer-logo.png` (white wordmark for the dark footer), `favicon.png`.
- Colours are set as CSS variables at the top of `styles.css` — orange `#ed712b`, charcoal `#2b2e33`, white.

## Business details baked in
- Phone / 24/7 line: 905-999-9540
- Email (leads): service@o2mechanical.ca
- Address: 320 Harry Walker Pkwy N, Unit 9, Newmarket, ON L3Y 7B8
- Service area: Newmarket + GTA, travels beyond for specialty projects
