# AI Agents for Businesses Website

Static 5-page small-business website built with plain HTML, Tailwind CSS via CDN, and a tiny bit of JavaScript.

## Files

- `index.html` - Home page
- `about.html` - About page
- `services.html` - Services page
- `contact.html` - Contact page (Formspree form included)
- `reviews.html` - Review placeholders
- `favicon.ico` - Site favicon

## Local preview

Open `index.html` in your browser, then use the top navigation to move between pages.

## Deploy on Netlify

1. Create a Netlify account at [https://www.netlify.com](https://www.netlify.com).
2. In Netlify, choose **Add new site** -> **Deploy manually**.
3. Drag and drop this project folder (or upload the files).
4. Netlify will publish the site and give you a live URL.
5. Optional: connect a custom domain in **Site settings** -> **Domain management**.

Because this is static HTML, no build command or publish directory configuration is required when uploading directly.

## Swap the Formspree placeholder

1. Create a form endpoint in Formspree.
2. Open `contact.html`.
3. Find the form action:

   `action="https://formspree.io/f/PASTE_FORMSPREE_ID_HERE"`

4. Replace `PASTE_FORMSPREE_ID_HERE` with your real Formspree form ID.
5. Save and redeploy (or re-upload) the updated file to Netlify.
