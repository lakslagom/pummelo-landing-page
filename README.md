# pummelo.me Sunset Notice

This repository contains a simple landing page displaying the sunset notice for pummelo.me, announcing that Cloudlagom has ceased operations and discontinued pummelo.me to focus on paaaid.com.

## Setup for GitHub Pages

1. Push this repository to GitHub
2. Go to your repository settings
3. Navigate to "Pages" section
4. Select the branch (usually `main`) and folder (`/ (root)`)
5. The site will be available at `https://yourusername.github.io/pummelo-landing-page`

## Custom Domain Setup (pummelo.me)

1. The `CNAME` file is already included in this repository
2. In your DNS provider, add a CNAME record:
   - Type: `CNAME`
   - Name: `@` (or leave blank for root domain)
   - Value: `yourusername.github.io`
3. In GitHub repository settings → Pages, enter `pummelo.me` in the Custom domain field
4. Wait for DNS propagation (can take up to 24 hours)

## Files

- `index.html` - Main HTML structure
- `styles.css` - Styling for the sunset notice card
- `CNAME` - Custom domain configuration for GitHub Pages

## Design

The page features:
- Purple gradient background
- White card with rounded corners
- Clean, minimalist design
- Responsive layout for mobile devices
- Accessible color contrast and typography

