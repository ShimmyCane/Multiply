# Lessons

## 2026-12-21 restructure to the house style

- A shared CSS file loaded after the page CSS overrides any `:root` variables the page sets. Set the page's kit colours on `body` in the page CSS instead, so they win for everything in the drawer.
- Shared kit scripts loaded after the page script are not yet defined when the page script first runs. Guard any `Kit.*` call from the page script, and call `Kit.init` in a small script after `js/kit.js`.
- Two fixed buttons in the same bottom-right corner (a ⚙️ and a page link) cover each other. Move page links into the page's top area.
- Research from web search is mostly practitioner pages. Say so in the research files, and keep the sources next to each claim.
