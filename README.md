# Homepage

Personal homepage of Sihang Yu, built with [Astro](https://astro.build) and hosted on GitHub Pages.

Every push to `main` is built and deployed by `.github/workflows/deploy.yml`.

- `src/content.js` holds all the text on the page.
- `src/styles/global.css` holds the colours and layout.
- `src/lib/sun.js` computes the sun path over Espoo shown in the hero.

```bash
npm install
npm run dev
npm run build
```
