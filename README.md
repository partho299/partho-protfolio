# Partho Chondra Mohanto — Portfolio

A responsive black-luxury graphic design portfolio built with HTML5, CSS3 and vanilla JavaScript.

## Run locally
- Open the `partho-portfolio` folder in VS Code.
- Install the **Live Server** extension.
- Right-click `index.html` → **Open with Live Server**.

You can also open `index.html` directly in a browser, but Live Server is recommended.

## Before publishing
1. Replace the placeholder profile block with your own approved photo if desired.
2. Replace all six sample project mockups with real portfolio work. The current artwork is CSS-based concept placeholder content, not client work.
3. Update `YOUR_EMAIL@example.com` and the Fiverr/Facebook links in `index.html`.
4. Configure EmailJS in `js/contact.js`:
   - Public Key
   - Service ID
   - Template ID
   - Template variables: `{{name}}`, `{{email}}`, `{{service}}`, `{{message}}`
5. Test the form, navigation, gallery filters and mobile layout.

## Technology
- HTML5
- CSS3 (responsive layout, transitions, reduced-motion support)
- JavaScript ES6+
- GSAP (optional CDN enhancement)
- EmailJS (contact form integration)
- Google Fonts

## Deploy
Push the folder to a GitHub repository, then import that repository into Vercel. No build command is required; this is a static website.

## Important
Do not place EmailJS private keys or other secrets in browser JavaScript. The EmailJS public key is intended for frontend use; configure allowed domains and anti-spam protections in your EmailJS account.
