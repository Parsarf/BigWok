# Big Wok Mongolian Bar-B-Q — Demo Website

## Overview

A premium agency-grade mock website for Big Wok Mongolian Bar-B-Q (Lake Forest, CA). This is a purely presentational demo showcasing cinematic motion, interactive elements, and conversion-focused design.

## Tech Stack

- **HTML5** — Single-file site (`index.html`)
- **CSS3** — Custom animations (fire flicker, heat glow, fade-in, parallax)
- **Tailwind CSS** — Via CDN
- **Vanilla JavaScript** — All interactivity, no frameworks
- **Google Fonts** — Bebas Neue (headings) + Montserrat (body)
- **Images** — Unsplash placeholder CDN

## Project Structure

```
/
├── index.html     # Entire website (HTML + CSS + JS)
├── README.md      # Project documentation
└── replit.md      # This file
```

## Running the App

Served via Python's built-in HTTP server:

```bash
python3 -m http.server 5000 --bind 0.0.0.0
```

Configured as a Replit workflow (`Start application`) on port 5000.

## Deployment

Configured as a **static** deployment with `publicDir: "."`.

## Features

- Animated hero with fire text effect
- Fixed nav with mobile hamburger menu
- "How It Works" 3-step section with heat glow on scroll
- Xiao Bing Biscuit feature section with toasted glow hover
- Flavor Builder menu with combo cards and pricing
- Reviews slider (horizontal scroll-snap)
- Reservations form with group-size slider and mock confirmation modal
- Order Online with slide-out "Crave Bag" cart, tip jar, and checkout modal
- Photo gallery with hover zoom
- Contact section with hours and map link
- All interactive elements are demo-only (no backend)

## Color Palette

| Name     | Hex       | Use             |
|----------|-----------|-----------------|
| Fire Red | `#B22222` | Accents, CTAs   |
| Charcoal | `#222222` | Background      |
| Gold     | `#DAA520` | Headings, icons |
| Cream    | `#FAF9F6` | Body text       |
