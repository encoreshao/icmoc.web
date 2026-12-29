# icmoc.com

The personal website of Encore Shao, an AI-native builder and engineering leader based in Shanghai, China.

**Live site:** https://icmoc.com

Encore builds AI-native products, autonomous agent systems, and intelligent workflows, and is an open source author with a bias for shipping things that actually get used.

## What's on the site

- **Hero:** an illustrated portrait in an animated landscape, with day and night versions and a button to pause the motion
- **Projects:** screenshots of live products, with links to their websites, source code and articles
- **Open source libraries** and **client and earlier work**
- **Writing:** selected articles from the [blog](https://blog.icmoc.com/en/)
- **About** and **Contact**

## Featured projects

| Project | What it does |
| --- | --- |
| [LoopX](https://loopx.ranbot.online/) | Mac app that runs scheduled AI loops over issues, email and meetings, then hands you the result to approve |
| [RanBOT](https://ranbot.online/) | Multi-agent automation platform driven by plain-language workflows |
| [GitHub Trending](https://github.ranbot.online/) | Shows which repositories are rising on GitHub |
| [Bookmark Dashboard](https://bookmark.linktr.cn/) | Chrome extension that turns the new tab into an AI-powered bookmark manager |
| [RanBOTer](https://viewer.ranbot.online/) | Browser extension that summarizes pages and answers questions about them |
| [Excalidraw Recording Studio](https://video.ranbot.online/) | Whiteboard that records, transcribes and exports walkthroughs |
| [Agent Skills](https://skills.ranbot.online/) | Searchable collection of open source skills for AI agents |
| [DataGraph](https://data-graph.ranbot.online/) | Turns CSV and Excel files into charts by chatting with AI |
| [AI RSS Reader](https://rss.ranbot.online/) | RSS reader with AI summaries and a daily digest |
| [Happy Game House](https://game.icmoc.com/) | Free browser games in Chinese for kids and families |

## Running it locally

The site is static HTML, CSS and a little plain JavaScript. There is nothing to install or build.

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Project structure

| Path | Contents |
| --- | --- |
| `index.html` | The whole site, including metadata and structured data |
| `404.html` | Error page |
| `css/index.css` | Styles, with day and night themes |
| `assets/` | Portrait, icons, landscape layers and project screenshots |
| `llms.txt`, `agents.txt`, `robots.txt`, `sitemap.xml` | Files for search engines and AI agents |
| `AGENTS.md` | Guidance for coding agents working in this repository |
| `rails/` | A standalone page about a Rails login system |
| `backup/` | Earlier versions of the site |

## Contact

- Email: encore.shao[at]gmail.com
- [Blog](https://blog.icmoc.com)
- [GitHub](https://github.com/encoreshao)
- [LinkedIn](https://www.linkedin.com/in/encoreshao/)
- [Twitter / X](https://twitter.com/encoreshao)

---

© 2026 Encore Shao. All rights reserved.
