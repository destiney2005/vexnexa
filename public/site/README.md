# VexNexa website

Static concept of the new VexNexa website (earth and ochre palette, motion layer).
It is a self-contained folder of plain HTML, CSS and JavaScript and does not touch
the Next.js app in `app/`.

`next.config.js` rewrites `/` to `index.html` in this folder, so this is the home page.
The other pages are served at `/site/<page>.html`. `sitemap.xml` lists all seven pages.

- `css/styles.css` base styles, `css/enhance.css` motion and depth layer
- `js/main.js` mobile menu, `js/enhance.js` scroll animations, tilt and parallax
- Photographs are AI-generated concept visuals.
