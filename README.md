# t.OC — The Orange Curve (Static Site Starter)

A no-build, ready-to-deploy landing site for **t.OC**. Single `index.html` with sections: Home, About, Services, Crew (newsletter), and Contact.

## Quick start
1. Open `index.html` locally to preview.
2. Replace placeholders:
   - Email/phone/social in the **Contact** section.
   - Formspree action URLs (`https://formspree.io/f/your-id`) if you want working forms.
   - Logos/graphics in `assets/` if you wish.
3. Commit to a GitHub repo.

## Deploy free (choose one)

### GitHub Pages
- Create a repo, push files.
- In **Settings → Pages**, select `main` branch `/root` (or `/docs`) and save.
- Your site appears at `https://<username>.github.io/<repo>`.  
- Add a **CNAME** file with your domain (e.g., `theorangecurve.com`) or set a custom domain in Pages.

### Cloudflare Pages
- Create a new Pages project, connect your repo, framework preset: **None** (static).
- Build command: _None_, Output folder: `/`.
- Add your domain (automatic SSL), set the Pages project as the site.

### Netlify / Vercel (Free tiers)
- Drag-and-drop the folder or connect Git. No build step required.

## Customize
- Colors live in `styles.css` (change `--accent` and `--accent-2`).
- Fonts use Google Fonts **Inter**; swap as needed.
- Update favicon/mark in `assets/` (SVG).

## Notes
- The newsletter & contact forms point to Formspree as an example. Replace with:
  - **Netlify Forms**, **Vercel Serverless**, or **Cloudflare Pages Functions** if you prefer.
- This is a single-page site; nav anchors scroll to sections.

© 2025 The Orange Curve
