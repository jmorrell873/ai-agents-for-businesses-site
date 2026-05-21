# AI Agents for Businesses Website

Static 5-page small-business website built with plain HTML, Tailwind CSS via CDN, and a tiny bit of JavaScript.

## Files

- `index.html` - Home page
- `about.html` - About page
- `services.html` - Services page
- `contact.html` - Contact page (consultation form emails submissions)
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

## Contact form email delivery

The contact form on `contact.html` sends name, email, and message to `aiagentsforbusinesses@gmail.com` via [FormSubmit](https://formsubmit.co).

**First-time setup:** After you deploy, submit the form once. FormSubmit will email `aiagentsforbusinesses@gmail.com` an activation link—click it so future submissions are delivered.

No API keys or backend are required for a static Netlify deploy.
