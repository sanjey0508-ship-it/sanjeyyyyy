# Sanjey - Freelance Portfolio Website

Static website (plain HTML, CSS, JS). No build step needed.

## Files
- `index.html`, `about.html`, `services.html`, `portfolio.html`, `contact.html`: the 5 pages
- `404.html`: shown for wrong links
- `.pages.yml`: Pages CMS configuration
- `data/content.json`: editable content (projects, testimonials, pricing, contact links)
- `images/`: images uploaded through Pages CMS
- `og-image-v4.png`: link preview image (LinkedIn, WhatsApp)
- `style.css`: all styling
- `main.js`: all content (services, skills, projects, steps) and the enquiry form logic

## Edit content
Projects, in-progress cards, client words, pricing and contact links live in `data/content.json`.
Edit them in Pages CMS (config: `.pages.yml`, section "Website Content"). Images go in `images/`.
Always hard-refresh Pages CMS before saving and never save an empty form (it overwrites the file).
`main.js` still holds the same lists as a fallback, plus services, skills and process steps.

## Deploy on Vercel
1. Push these files to the **root** of a GitHub repo
2. Vercel -> Add New -> Project -> import the repo
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Deploy.

## SEO setup
- Replace `https://sanjucreovx.vercel.app` in every `.html`, `robots.txt` and `sitemap.xml` with your real site URL (one find-and-replace across the project).
- After editing `main.js` content, run `npm i jsdom` then `node tools/prerender.js` so the static HTML stays in sync (crawlers read it without JavaScript).
- Submit `sitemap.xml` in Google Search Console and add your Google Business / social profile links to `sameAs` in the JSON-LD in `index.html`.
