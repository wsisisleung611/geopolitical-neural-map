# Geopolitical Neural Map

A world briefing you can click through. Each of the 24 stories has an urgency level, its sources and links to related stories, and most have a place on the map.

**Live page:** https://claude.ai/artifact/BJtzfvJjrkZhbrGEZBvBwQ

## Two versions

| Version | File | What it has |
| --- | --- | --- |
| Redesign | [`index.html`](index.html) | World map and connections diagram on one page, light and dark themes, side panel for each story |
| Original | [`original/index.html`](original/index.html) | Dark interface with three tabs: Neural Graph, Timeline and World Map |

Both read the same stories from [`stories.js`](stories.js). The ones here are a sample edition from December 31, 2026. The live page uses the redesign and is refreshed every morning, Bangkok time, so open it for current news.

## Run it

No build step or dependencies to install. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000 for the redesign or http://localhost:8000/original/ for the original.

## How it works

- Plain HTML, CSS and JavaScript, with SVG for the drawing.
- Stories live in the `NODES` array in `stories.js`. Links between them are in `EDGES`, and map positions are in `GEO`.
- The redesign loads its land outline from `map-land.js` and projects story coordinates with the Equal Earth formula.
- The redesign loads the Figtree font from Google Fonts and falls back to system fonts offline.

## Updating the stories

Edit `stories.js` only. For every update:

1. Set `DIGEST_DATE`. The page headers read it.
2. Rewrite the stories and give each one its sources in `src`.
3. Open each source and check names, dates, figures and quotes against it.
4. Use no em dashes, and write long text inside backticks so apostrophes cannot break the script.
5. Run `node --check stories.js`, then open both pages.

## About the content

Each edition is a snapshot from its date, and every story links to its sources. "What happened" and "Numbers to know" are reported facts. "Why it matters" is analysis. The main claims in the December 31, 2026 edition were compared with web search results and corrected where they differed. The linked articles have not been opened and checked line by line.
