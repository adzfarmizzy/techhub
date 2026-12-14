# OAF Tech Hub

Tech Hub repository for One Acre Fund.

The OAF Tech Hub puts Tech's products and the low-code and no-code (LCNC) solutions built in each country in one searchable place. Its home page is a guided journey ("What do you want to do today?") that leads to tools, use cases, courses, release notes and help.

The live hub is a Claude artifact, open to One Acre Fund staff: https://claude.ai/artifact/K7qYKfVJJvpeDjmuh2ts7Z

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The whole site in one file: markup, styles, icons and code |
| `data.json` | Tools (93), use cases (81), country builds (257), the leaderboard (120 people) and the Upskilling Strategy courses (38) |

These are the live hub's files as of 14 December 2026 (artifact version `1797254770-5eec`).

## What isn't here

On claude.ai the page keeps release notes, admin changes, visitor requests, uploaded logos and admin roles in the artifact's shared database. That content is not in this repository.

## Running it outside claude.ai

Serve the folder over HTTP, for example:

```
python3 -m http.server 8000
```

then open http://localhost:8000. Opening `index.html` straight from disk shows "The hub didn't load", because browsers block a page opened from disk from loading `data.json`.

Outside claude.ai the home page, tools, use cases, country builds, courses and resources all work. Release notes, admin and the request forms need the claude.ai database, so the release notes page asks you to sign in.

## Updating

After changing `index.html` or `data.json`, republish them to the artifact on claude.ai and commit them here, so the two stay the same.

`data.json` is rebuilt from the OAF – Product Catalogue and OAF LCNC Tool Usage Repository v3 sheets with `techhub-build_hub.py`, kept in the LCNC Repository project on claude.ai.
