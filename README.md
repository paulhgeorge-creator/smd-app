# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

For IE Masters Class Fifth Lab in Software Management and Development

## Run it

    uv run ledger import
    uv run ledger balance
    uv run ledger spending
    uv run ledger months
    uv run ledger add checking -12.50 restaurants "Lunch" --date 2026-03-31

## Run it with Docker

The API, a PostgreSQL database and the web page, each in its own container:

    cp .env.example .env    # then choose your own password in .env
    docker compose up --build

- the page: http://localhost:8080 (nginx serving `frontend/`)
- the API: http://localhost:8000/api, for example http://localhost:8000/api/accounts, and its documentation at http://localhost:8000/docs

The database starts empty. To load the CSV file into it, run the command line of your laptop against the published port 5432, with the password of your `.env` instead of `<password>`:

    DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

The other commands also work inside the container of the API, with the same database (the CSV file isn't in the image, so import it with the command above):

    docker compose exec api ledger balance

Stop it with `docker compose down`. The data stays in the volume `pgdata` for the next `docker compose up`; `docker compose down -v` deletes it.

The settings come from environment variables (see `src/ledger/settings.py`): `DATABASE_URL` (by default the SQLite file `ledger.db`) and `CORS_ORIGINS`, the origins of the page separated by commas (by default `http://localhost:5500,http://127.0.0.1:5500`). Without Docker, the page runs with `uv run fastapi dev src/ledger/api.py` and `uv run python -m http.server 5500 --directory frontend`, at http://localhost:5500.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

paulhgeorge-creator

## Setup

Install [uv](https://docs.astral.sh/uv/), clone the repository, then run `uv run ledger balance`. uv creates the `.venv` for you.

## Use of AI

Labs 6 and 7 (Checkpoint 2): I used Claude Code (Anthropic) to write the code at the `TODO` spots and to run the lab steps and checks. The prompt was "do Labs 6 and 7 of ie-smd in my smd-app repo". I reviewed every change, and I checked the results myself: the `diff` checks, the SQL query and the error cases are listed in pull requests #2 and #3.

Labs 8 and 9 (Checkpoint 3): I used Claude Code (Anthropic) to write the code at the `TODO` spots of the API and the tests, and to run the lab steps and checks. The prompt was "look into what needs to be done for software management class checkpoint 3", followed by asking it to build Labs 8 and 9 and then to upload them to GitHub. At my request it also pushed the branches, opened and merged the pull requests, created the ruleset, ran the red/green check and tagged `cp3`. I checked that the results matched the lab and submitted the link on Blackboard myself.

Labs 10 and 11 (Checkpoint 4): I used Grok Bot (an AI assistant) to write the code at the `TODO` spots of the web page (`frontend/app.js`), the settings, the Dockerfile and `compose.yaml`, following the labs of ie-smd, and to run the lab steps and checks: the page in a browser (balances, adding and deleting a transaction, the 400, 404 and 422 messages), the tests and Ruff, and the containers (build for linux/amd64, the three services, the data surviving `down` and `up`). The prompt was "can you upload all the assignments to blackboard", followed by asking it to prepare Checkpoint 4 on its own computer for me to review before anything was pushed. I reviewed the changes on its computer. After I approved them, at my request it pushed the branches, opened and merged the pull requests and tagged `cp4`, and it submitted the commit link on Blackboard.
