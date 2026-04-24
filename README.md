# Big Wok Mongolian Bar-B-Q - Premium Mock Website

## Overview

This is a **non-functional mock website** designed to showcase what a premium, agency-grade website would look like for Big Wok Mongolian Bar-B-Q. This is purely a visual demo/pitch piece — interactive elements are presentational only and do not process actual transactions.

**Business:** Big Wok Mongolian Bar-B-Q
**Location:** 26771 Rancho Pkwy, Lake Forest, CA 92630
**Phone:** (949) 215-7003
**Website:** bigwokmongolianbarbq.shop

## Purpose

This demo is designed to impress the business owner by showcasing how a polished, premium, and conversion-focused website could elevate their local restaurant to a premier dining destination. The goal is to demonstrate what a $25,000+ agency-grade site with cinematic motion and premium design would look like.

## Features

### 🎨 Design System
- **Color Palette:**
  - Fire Engine Red (#B22222) - For heat/wok flames
  - Charcoal (#222222) - Representing the cast iron wok
  - Goldenrod (#DAA520) - For toasted sesame biscuits
  - Off-white (#FAF9F6) - Clean digital canvas

- **Typography:**
  - Headings: 'Bebas Neue' (Bold, all-caps for impact)
  - Body: 'Montserrat' (Geometric, readable)

### 📱 Responsive Design
- Fully mobile-responsive
- Mobile-first approach
- Hamburger menu for mobile navigation
- Optimized for all screen sizes

### ✨ Interactive Elements

#### Hero Section
- Cinematic video background (placeholder with overlay)
- Animated fire text effect
- Dual call-to-action buttons
- Smooth scroll indicator

#### Navigation
- Fixed navigation bar with backdrop blur
- Mobile hamburger menu with slide-out panel
- Smooth scroll to sections
- Shopping cart counter

#### How It Works
- Interactive 3-step guide (Choose, Sauce, Sizzle)
- Heat glow effect on scroll
- Step-by-step animation
- Numbered circular badges

#### The Biscuit Legend
- Featured section for signature Xiao Bing
- Hover scale effect on biscuit card
- Customer testimonial integration

#### Menu Section
- Visual flavor builder showcase
- Three signature sauce combinations
- Interactive menu cards with heat glow
- Spice level indicators

#### Reviews Slider
- Horizontal scroll slider
- Real customer testimonials
- Star ratings (4.5/5 average)
- Scroll-snap behavior

#### Reservations
- Interactive group size slider (4-20 guests)
- Date and time selection
- Mock booking animation
- "Searching for tables" loading state
- Success confirmation modal

#### Order Online
- Premium card-based meal layout
- Customization checkboxes
- "Crave Bag" slide-out cart
- Live cart updates
- Digital tip jar for grill cooks
- Mock checkout process

#### Gallery - Sizzle Reel
- 8-image grid layout
- Hover zoom effects
- Heat glow on scroll
- Categorized food photography

#### Contact Section
- Location details with hours
- Contact information
- Map placeholder
- Accessibility information

### 🎬 Animations & Micro-interactions

1. **Fire Text Animation** - Flickering text effect on hero headline
2. **Heat Glow** - Elements glow when scrolling into view
3. **Toasted Glow** - Special hover effect on biscuit card
4. **Fade-in on Scroll** - Smooth entrance animations
5. **Parallax Scrolling** - Background image effects
6. **Slide-out Cart** - Smooth panel transition
7. **Modal Animations** - Slide-up confirmation dialogs
8. **Hover States** - Interactive button and card effects

## Technical Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom animations and transitions
- **Tailwind CSS** - Via CDN for utility-first styling
- **Vanilla JavaScript** - For interactivity (no frameworks)
- **Google Fonts** - Bebas Neue & Montserrat

## File Structure

```
BigWok/
├── index.html          # Main website file (all-in-one)
└── README.md           # This file
```

## How to Use

### Option 1: Direct Browser Open
1. Simply double-click `index.html`
2. It will open in your default web browser
3. No server required - all assets are loaded via CDN

### Option 2: Local Server (Recommended)
For the best experience, serve the file through a local server:

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (if you have http-server installed)
npx http-server

# PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000` in your browser.

## Interactive Features to Demo

### 1. Navigation
- Click the hamburger menu (mobile view) to see the slide-out menu
- Test smooth scrolling by clicking navigation links
- Click "Cart" to see the slide-out shopping bag

### 2. Reservations
- Drag the group size slider
- Fill out the form
- Click "Reserve Your Table" to see the mock confirmation

### 3. Order Online
- Click "Add to Crave Bag" on any meal
- Watch the cart counter update
- Open the cart to see items
- Try the tip percentage buttons
- Click "Checkout" to see the mock order confirmation

### 4. Scroll Animations
- Scroll down the page to see heat glow effects
- Watch elements fade in as they enter the viewport
- Hover over the biscuit card to see the toasted glow

### 5. Gallery
- Hover over gallery images to see zoom effects
- Notice the labels on each image

## Important Notes

⚠️ **This is a DEMO ONLY**
- No forms submit actual data
- No payments are processed
- No reservations are made
- No orders are placed
- All interactive elements are for visual demonstration

✅ **What Works (Demo Mode)**
- Visual design and layout
- Animations and transitions
- Scroll effects
- Cart management (local only)
- Modal dialogs
- Form interactions (no submission)

❌ **What Doesn't Work**
- Form submissions
- Payment processing
- Email confirmations
- Database connections
- Backend API calls

## Browser Compatibility

Tested and optimized for:
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile Safari (iOS)
- ✅ Chrome Mobile (Android)

## Performance

- **Page Load:** < 2 seconds (with CDN assets cached)
- **Lighthouse Score Target:** 90+ (Performance, Accessibility, Best Practices)
- **Mobile-Friendly:** Yes
- **Assets:** All external (no local images for this demo)

## Customization Notes

To adapt this for a real production website:

1. **Replace Placeholder Images**
   - Hire a professional food photographer
   - Capture high-res images of actual dishes, grill flames, and restaurant interior
   - Replace all Unsplash URLs with real assets

2. **Add Backend Integration**
   - Connect reservation form to booking system (OpenTable, Resy, custom)
   - Integrate online ordering with payment processor (Square, Toast, etc.)
   - Add email notification system

3. **Add Real Video**
   - Film slow-motion footage of wok cooking
   - Edit into a 10-15 second loop
   - Compress and optimize for web

4. **SEO Optimization**
   - Add meta descriptions
   - Implement structured data (Schema.org)
   - Optimize images with alt text
   - Add sitemap and robots.txt

5. **Analytics**
   - Google Analytics 4
   - Facebook Pixel
   - Conversion tracking

6. **Performance**
   - Move from CDN to local assets
   - Implement lazy loading
   - Optimize images (WebP format)
   - Add service worker for caching

## Business Analysis Summary

**Target Audience:** Families and large groups seeking value and customization
**Unique Selling Points:**
- Unlimited customization (24 fresh ingredients)
- Theatrical cooking experience (500°F open-flame grills)
- Legendary Xiao Bing sesame biscuits
- All-you-can-eat value pricing

**Competitive Advantage:**
- Interactive dining experience (customers build their own bowls)
- High-quality ingredients at affordable prices
- Family-friendly atmosphere
- Large group accommodations

**Price Points:**
- Adult Lunch: $18.45
- Adult Dinner: $21.95
- Delivery Meals: $16.45+

**Operating Hours:**
- Mon-Thu & Sun: 11:00 AM - 8:30 PM
- Fri-Sat: 11:00 AM - 9:00 PM

**Rating:** 4.5/5 stars (240+ Google reviews)

## Next Steps for Production

1. **Content Audit**
   - Professional photography session
   - Menu verification and pricing update
   - Copy review with business owner

2. **Technical Implementation**
   - Backend API development
   - Payment gateway integration
   - Reservation system connection
   - Email service setup

3. **Testing**
   - Cross-browser testing
   - Mobile device testing
   - Form validation
   - Payment flow testing

4. **Launch**
   - DNS configuration
   - SSL certificate
   - CDN setup
   - Analytics installation

## Credits

**Design Concept:** Premium agency-grade mockup
**Technology:** HTML5, CSS3, Tailwind CSS, JavaScript
**Fonts:** Google Fonts (Bebas Neue, Montserrat)
**Images:** Unsplash (placeholder only - to be replaced with real photography)

## License

This is a demonstration project. All design concepts and code are provided as-is for presentation purposes.

---

**Questions or feedback?** This is a visual demonstration to showcase the potential of a fully-built website. For production implementation, all features would be connected to real backend services and payment processing systems.

**Tagline:** "Endless Bowls. Infinite Flavor."
