# Dangri Desert Camp — Luxury Website Starter

A responsive multi-page static website built with HTML, CSS and vanilla JavaScript.

## Pages
- `index.html` — luxury landing page
- `about.html` — story and brand values
- `stay.html` — three camp categories and FAQ
- `experiences.html` — safari, dining and activities
- `gallery.html` — clickable image gallery
- `contact.html` — contact information and map
- `booking.html` — enquiry form that prepares a WhatsApp message

## Run locally
Open `index.html` in a browser, or use VS Code Live Server. No build tools are required.

## Before publishing
1. Replace all illustrative Unsplash photos with approved original Dangri property photographs.
2. Verify phone, email, address, rates, package inclusions and accommodation features with the camp.
3. The booking form is an enquiry-to-WhatsApp flow only. It does not check live inventory, store bookings, take payments or send admin notifications. A real availability/payment/admin system requires a secure backend and payment provider integration.
4. Add the official logo, favicon, privacy policy, terms, analytics consent and SEO/social metadata.
5. Test all links and forms on mobile and desktop.

## Main settings
- WhatsApp number: `script.js` → `WA_NUMBER` (country code + number, digits only).
- Rates: `script.js` → `rates` object. Rates are indicative and should be verified before use.
- Colours and typography: `style.css` → `:root` variables.

## Deploy
Upload the folder contents to any static hosting provider (for example Netlify, GitHub Pages or your web host). For a custom domain, point DNS to the hosting provider.
