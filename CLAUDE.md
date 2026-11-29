# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

An ETL demo that scrapes smartphone listings from x-kom.pl, stores them in MongoDB, and exposes the pipeline through a Flask REST API and a Tkinter desktop GUI. There are no tests and no linter configured. `README.md` is just the title.

## Commands

- Start the stack: `docker-compose up` from the repo root. This runs MongoDB and the API, and the API is published on host port **7676** (container port 5000).
- Run the GUI (not containerised): `python ui/main.py`. It needs `tkinter`, `requests` and `json2table`, and it calls `http://127.0.0.1:7676`.
- Trigger the pipeline by hand: `curl http://127.0.0.1:7676/api/{extract,transform,load,data}` (`DELETE /api/data` clears the collection).

## Architecture

The pipeline is three chained GET endpoints in `api/resources/` that **hand off through files in `cache/`**, so they must run in order: `extract` → `transform` → `load`.

- `extract.py` downloads the listing pages (30 by default) to `cache/page_N.txt` and writes the page count to `cache/index.txt`.
- `transform.py` parses those pages with BeautifulSoup and writes `cache/data.json`. It then deletes the page files and `index.txt`.
- `load.py` reads `cache/data.json`, inserts into MongoDB only documents whose `"Tytuł"` (title) is not already present, then deletes `data.json`. Running it before the earlier steps returns a 400.
- `database_data.py` serves the stored documents (`GET`) and clears them (`DELETE`).
- `db_connection.py` holds the single Mongo client and the `xkom.Smartphones` collection.

Things that are easy to miss:

- The API container mounts `./api` as `/app` and `./cache` as `/app/cache`. The image is `cledar/michal-tests:latest`, not built from `api/Dockerfile`. `Dockerfile` copies the code in and idles with `sleep`, while `Dockerfile_dev` runs `python app.py`.
- `transform.py` selects HTML elements by **generated CSS class names** (e.g. `sc-1yu46qn-7 cRrTHy`). These break whenever x-kom redeploys, and the git history shows past "fix after xkom latest deployment" commits. Parsing failures usually mean the selectors need updating, not that the logic is wrong. Old selectors remain as comments in the file.
- `api/old.py` is a standalone earlier script version of the whole pipeline. It is not imported by the app.
- Mongo credentials (a root user in `docker-compose.yml`, an app user in `mongodb/init-mongo.js` and `db_connection.py`) are committed in plain text. They are demo values. `mongodb/data/` holds the live database files and is committed to git.
- `ui/env/` and `ui/venv/` are committed virtualenvs, and there is no `.gitignore`.
