# Opportunity search engine

Yuli's daily digest of online projects, hackathons, case competitions and social initiatives.

Live page: https://yuligzlz06-ops.github.io/opportunity-search-engine/

## How it updates

- `index.html` is the page. It reads every pick from `data/digests.json`.
- Each night a new day is added to the start of the array in `data/digests.json`:

```json
{"date": "YYYY-MM-DD", "picks": [
  {"id": "short-unique-id", "name": "", "org": "", "type": "Hackathon | Case competition | Startup / social impact | Volunteering | ...",
   "sectors": [""], "format": "", "team": "", "deadline": "YYYY-MM-DD or empty", "when": "what the deadline means",
   "what": "", "fit": "", "link": "https://..."}
]}
```

Optional `"image"`: a URL to a picture for the card cover (for example the event's og:image). Without it the card shows a typographic cover.

## Reserve list for "Look for more options"

`data/pool.json` is an array of extra picks in the same format plus `"added": "YYYY-MM-DD"`. The page's "Look for more options" button reveals them four at a time, newest first, skipping closed deadlines and anything already in today's picks. Each nightly run should add 6 to 10 more and drop ones whose deadline has passed.

Favorites and progress notes are saved in the browser (localStorage).

Commit to `main` and GitHub Pages republishes the page in about a minute.
