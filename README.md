# Geopolitical Neural Map

An interactive briefing page that shows geopolitical stories as a connected network instead of a list of headlines. Each story has a place on the map, an urgency level and links to the other stories it touches.

**Live page:** https://claude.ai/artifact/BJtzfvJjrkZhbrGEZBvBwQ

## Two versions

| Version | Folder | Edition | What it has |
| --- | --- | --- | --- |
| Redesign | [`index.html`](index.html) | September 18, 2026 | World map and connections diagram on one page, light and dark themes, side panel for each story |
| Original | [`original/index.html`](original/index.html) | December 30, 2026 | Dark interface with three tabs: Neural Graph, Timeline and World Map |

The live page linked above is the original version. The copy here also fixes unescaped apostrophes in the story text that stopped the page's script from running.

## Run it

No build step or dependencies to install. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000 for the redesign or http://localhost:8000/original/ for the original.

## How it works

- Plain HTML, CSS and JavaScript, with SVG for the drawing.
- Stories live in the `NODES` array inside each page. Links between them are in `EDGES`, and map positions are in `GEO`.
- The redesign loads its land outline from `map-land.js` and projects story coordinates with the Equal Earth formula.
- The redesign loads the Figtree font from Google Fonts and falls back to system fonts offline.

## About the content

Each edition is a snapshot from its date. The story text carries no source links, so check it before relying on it.
