# AGENTS.md

Personal website of Encore Shao, served at https://icmoc.com. Static HTML and CSS with no build step, dependencies or test suite.

## Layout

- `index.html`: the whole site, including inline JS, meta tags and JSON-LD
- `css/index.css`: styles, with dark and light themes via `data-theme`; bump `?v=` on its link in `index.html` when it changes
- `404.html`: self-contained error page with its own inline styles
- `llms.txt`, `agents.txt`, `robots.txt`, `sitemap.xml`: files for crawlers and AI agents
- `assets/avatar.svg`: source of the illustrated avatar; `assets/avatar.jpg` (800x800), `favicon.ico` and the other icons are rendered from it
- `assets/encore.png`: the original photo, no longer used on the page
- `assets/projects/`: one SVG illustration per project card, in a shared style (800x500, or 800x760 for `pc-featured` cards)
- `backup/`: old versions, do not edit

Preview with `python3 -m http.server` from the repository root.

## Keeping the bio consistent

The bio on https://blog.icmoc.com is the source of truth. When it changes, update every copy here:

- `index.html`: title, description, keywords, Open Graph tags, JSON-LD, hero text, the `roles` array, and the About section
- `llms.txt`, `agents.txt` and `README.md`

The first entry in `roles` must match the static text in `#typed-role`, which is what crawlers see without JavaScript.

Update `lastmod` in `sitemap.xml` when page content changes. Do not add facts that are not on the site or the blog. This site intentionally does not name an employer, even if the blog does.

Projects appear in both the cards in `index.html` and `llms.txt`; keep them in step.

## Deploying

Files are copied to the server by hand. Published files must be world-readable (mode 644), or nginx returns 403.
