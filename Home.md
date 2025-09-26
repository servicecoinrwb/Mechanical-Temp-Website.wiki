# Mechanical Temp HVAC Website

Welcome to the Mechanical Temp Wiki.  
This wiki documents the source code and setup for the Mechanical Temp website — a static, multi-page site designed for lead generation and local SEO.

---

## 📖 Contents
- [[Project Overview]]
- [[Website Structure]]
- [[Key Features]]
- [[Technologies Used]]
- [[Customization & Setup]]
- [[Deployment]]
- [[FAQ]]

# Project Overview

The Mechanical Temp website is a **multi-page static site** built for a local HVAC service company in **Southfield, MI**.

### Goals
- Convert visitors into booked **service calls** and **system estimates**.
- Provide a strong, trustworthy **brand presence**.
- Remain backend-free for simple deployment and upkeep.

> 💡 Tip: Because it’s built with static HTML + JS, it can be hosted free on GitHub Pages or Netlify.

# Website Structure

The website is organized into the following core HTML files:

- **index.html** — Homepage with services overview, testimonials, offers, and lead captures.
- **ac-services.html** — Air conditioning repair, install, and maintenance.
- **furnace-services.html** — Heating and furnace services.
- **commercial-hvac.html** — Commercial clients and national accounts.
- **service-plan.html** — Monthly maintenance plan page.
- **system-selector.html** — Multi-step estimator for new systems.
- **lead-funnel.html** — Internal office tool for handling incoming leads.

# Key Features

## 1. Advanced Lead Generation
- Interactive Appointment Scheduler
- Interactive System Selector
- Direct-to-Text Chat Widget

## 2. SEO & Local Optimization
- Schema.org JSON-LD markup
- Unique metadata on every page
- Sitemap and Google Business Profile links

## 3. Responsive Design
- Mobile-first layout
- Sticky header with hamburger menu

# Technologies Used

- **HTML5** — Core structure
- **Tailwind CSS** — Utility-first styling
- **Vanilla JavaScript** — Interactive UI (menus, modals, forms)
- **EmailJS** — Client-side email + SMS form handling

# Customization & Setup

### 1. Update Business Info
Edit `.html` files → update footer info and JSON-LD schema.

### 2. Configure EmailJS
- Create account
- Make 3 templates: Scheduler, System Selector, Chat Widget
- Replace Service ID + Template IDs in each `<script>` tag

### 3. Verify Google Search Console
- Add site in GSC
- Copy HTML tag code
- Paste into `<meta name="google-site-verification">` in `index.html`

# Deployment

This is a static site → no backend setup required.  
Deploy directly to:

- GitHub Pages
- Netlify
- Vercel
- Any standard web host

# FAQ

### ❓ Do I need a backend?
No — all forms work with EmailJS (client-side).

### ❓ Can I add more pages?
Yes — just copy an existing `.html` file, edit content + metadata.

### ❓ How do I update styles?
Tailwind CSS is loaded via CDN. Update `class` attributes in HTML.



