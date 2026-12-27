# AGENTS.md

Personal website of Encore Shao, served at https://icmoc.com. Static HTML and CSS with no build step, dependencies or test suite.

## Layout

- `index.html`: the whole site, including inline JS, meta tags and JSON-LD
- `css/index.css`: styles, with day and night themes via `data-theme`; bump `?v=` on its link in `index.html` when it changes
- `404.html`: error page; shares `css/index.css`
- `llms.txt`, `agents.txt`, `robots.txt`, `sitemap.xml`: files for crawlers and AI agents
- `assets/portrait.svg`: source of the illustrated portrait. It is also inlined in `index.html` so it can blink and move; change both together. `assets/avatar.jpg` (800x800), `favicon.ico` and the other icons are rendered from it
- `assets/encore.png`: the original photo, no longer used on the page
- `assets/work/`: real screenshots of the live products (WebP, 1280 wide; long pages are 3000 tall and scroll inside their frame on hover). Do not use illustrations or stock photos for projects; list projects without a live site as text
- `assets/scene/`: hero landscape layers for day and night, animated in `css/index.css`. Keep the pause button and the `prefers-reduced-motion` rules working
- `backup/`: old versions, do not edit

Preview with `python3 -m http.server` from the repository root.

## Keeping the bio consistent

The bio on https://blog.icmoc.com is the source of truth. When it changes, update every copy here:

- `index.html`: title, description, keywords, Open Graph tags, JSON-LD, hero text, and the About section
- `llms.txt`, `agents.txt` and `README.md`

Update `lastmod` in `sitemap.xml` when page content changes. Do not add facts that are not on the site or the blog. This site intentionally does not name an employer, even if the blog does, and uses only the name "Encore Shao".

Projects appear in both the project list in `index.html` and `llms.txt`; keep them in step.

## Deploying

Files are copied to the server by hand. Published files must be world-readable (mode 644), or nginx returns 403.
