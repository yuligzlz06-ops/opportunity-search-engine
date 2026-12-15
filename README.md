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

Other sections read `data/jobs.json`, `data/ideas.json` and `data/clubs.json`. The `type` field can be any label; the board makes a filter chip for each one.

Commit to `main` and GitHub Pages republishes the page in about a minute.
