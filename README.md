# THE KINGS EMPIRE — Website Source Code

A responsive, static HTML/CSS/JavaScript portfolio website for a fictional Nigerian real estate brand.

## Included
- Home, Properties, Services, About, Sell/List, FAQ and Contact pages
- Dynamic property detail pages (`property.html?id=ke001`)
- Dynamic service detail pages (`service.html?id=property-sales`)
- 12 sample property listings across Nigeria
- 8 service detail pages
- Property search, category/purpose filters and price sorting
- Five-second homepage image carousel with temporary arrows
- Full-screen navigation
- Property inquiry, inspection and listing forms that open WhatsApp

## Important before publishing
This is fictional portfolio content. Replace sample company contact details and verify or replace every listing, price, location, image and service claim before presenting the website as a real business.

In `assets/js/data.js`, update:
- `SITE.whatsapp`
- `SITE.email`
- `SITE.phone`

The forms currently open WhatsApp with a pre-filled message. They do not store submissions or send email automatically. The WhatsApp number is a placeholder.

## Run locally
Open `index.html` in a browser. For best results, use a simple local development server.

## Deploy to Vercel
1. Upload the project folder to a GitHub repository.
2. Import the repository into Vercel.
3. Choose **Other** as the framework preset.
4. Leave build command and output directory empty/default for a static site.
5. Deploy.

No build step or package installation is required.

## File structure
- `index.html` and other `.html` files: page entry points
- `assets/css/styles.css`: design and responsive styling
- `assets/js/data.js`: sample property and service content
- `assets/js/app.js`: page rendering and interactions


## Homepage carousel and image assets
The homepage hero now uses the three supplied slider photographs, renamed for clarity:
- `assets/images/hero-coastal-villa.png`
- `assets/images/hero-tuscan-villa.png`
- `assets/images/hero-mountain-retreat.png`

The hero, featured-property row, and homepage services row use swipeable side-peek carousels. They advance automatically, support touch/trackpad/drag scrolling, and have no visible arrow controls. The Services directory presents each service in its own section.
