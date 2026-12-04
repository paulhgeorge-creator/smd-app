# smd-app

Personal finance ledger for the IE Software Management and Development course (IE Masters class).

You import transactions from a CSV file into a SQLite database, then read balances, spending, and monthly totals from a command line tool or a small web API. The Python package is `ledger`. [uv](https://docs.astral.sh/uv/) installs it and runs it.

A transaction is one movement of money in one account. A negative amount is money going out. The category `transfer` is money moved between your own accounts. The spending report skips those rows.

## 1. Overview and layout

```
src/ledger/          the package
tests/               pytest
data/                sample CSV files
pyproject.toml       package metadata, dependencies, the ledger script
uv.lock              locked dependency versions
.python-version      3.14
.github/workflows/ci.yml
```

Each module has one job:

| Module | File | Job |
| --- | --- | --- |
| models | `src/ledger/models.py` | The data the application works with: a `Transaction` (date, account, description, category, amount, and an id once it is stored). |
| storage | `src/ledger/storage.py` | Reading and writing transactions: the CSV file and the database. |
| reports | `src/ledger/reports.py` | Calculations on transactions. No files and no printing: data in, data out. |
| cli | `src/ledger/cli.py` | The command line: read the arguments, call storage and reports, print. |
| db | `src/ledger/db.py` | The database: its tables and the connection to it (SQLite through SQLAlchemy). |
| api | `src/ledger/api.py` | The web API: read HTTP requests, call storage and reports, return JSON. |

`src/ledger/__init__.py` is the package docstring. It does not export functions. `src/ledger/__main__.py` is documented under the command line section, because `python -m ledger` fails.

`data/transactions.csv` is the sample ledger (56 rows): a checking account and a savings account for January through March 2026. Columns are `date,account,description,category,amount`. Dates are `YYYY-MM-DD`. `data/checking.csv` is the 50 checking rows from that file, in the same order. The other 6 rows are savings: three incoming transfers and three interest payments.

## 2. Prerequisites

- Git
- [uv](https://docs.astral.sh/uv/)
- Python 3.14 or newer. `pyproject.toml` sets `requires-python = ">=3.14"`, and `.python-version` is `3.14`. You do not install that interpreter yourself. `uv sync` downloads it when it is missing.

## 3. Clone and install

```bash
git clone https://github.com/paulhgeorge-creator/smd-app.git
cd smd-app
uv sync
```

Run the commands in the rest of this guide from the repository root. `uv sync` creates `.venv`, installs the package (including the `ledger` command), and installs the dev tools pytest and ruff. `uv run` uses that environment.

## 4. Command line

`pyproject.toml` registers the command:

```toml
[project.scripts]
ledger = "ledger.cli:main"
```

```bash
uv run ledger --help
```

```text
usage: ledger [-h] {balance,spending,months,import,add} ...

Balances and spending of your accounts.

positional arguments:
  {balance,spending,months,import,add}
    balance             balance of each account
    spending            spending by category
    months              net change of each month
    import              add the transactions of a CSV file
    add                 record one transaction

options:
  -h, --help            show this help message and exit
```

There is no environment variable for configuration. The database file is always `ledger.db` in the current directory. `src/ledger/db.py` sets `DATABASE_URL = "sqlite:///ledger.db"`. The CLI and the API share that file. `.gitignore` ignores `*.db`, so the file stays on your machine.

`import` appends rows. It does not replace what is already stored. Running `uv run ledger import` a second time imports the same 56 transactions again and doubles the balances. To start over, stop the API if it is running, delete the file, and import again:

```bash
rm -f ledger.db
uv run ledger import
```

`add` writes into an account that already exists. Import creates accounts from the names in the CSV. There is no command that creates an empty account, so on a new database, import first.

The samples below are one import of `data/transactions.csv`, then one `add`. Follow that order and the printed totals match.

### Import a CSV

```bash
uv run ledger import
```

```text
Imported 56 transactions from data/transactions.csv
```

With no path, the file is `data/transactions.csv`. Leave the sample database like that. The balance, months, and spending numbers below depend on this single import.

`data/checking.csv` is a second sample. `uv run ledger import data/checking.csv` prints `Imported 50 transactions from data/checking.csv`. Run that only on a fresh `ledger.db`, when you want the checking rows and nothing else. Importing it after `data/transactions.csv` stores the checking rows twice.

### Add a transaction

```bash
uv run ledger add checking -12.50 restaurants "Lunch" --date 2026-03-31
```

```text
Added -12.50 to checking
```

Arguments, in order: account, amount, category, description. The amount is negative when money goes out. Quote a description that contains spaces. `--date` is `YYYY-MM-DD`. Omit `--date` and the command uses today's date (`datetime.date.today()` in `cli.py`).

These three inputs are rejected, and none of them writes a row. They are safe to run after the lunch `add`.

An account that was never imported:

```bash
uv run ledger add credit -12.50 restaurants "Lunch" --date 2026-03-31
```

```text
ledger: there is no account called 'credit'
```

Exit status 1. Before the first import, adding to `checking` prints `ledger: there is no account called 'checking'`.

An amount that is not a number:

```bash
uv run ledger add checking notanumber restaurants "Lunch"
```

```text
ledger add: error: argument amount: not an amount: 'notanumber'
```

Exit status 2.

More than two decimal places:

```bash
uv run ledger add checking -1.005 restaurants "Lunch" --date 2026-03-31
```

```text
ledger: -1.005 has more than two decimals
```

Exit status 1.

### Balance, months, and spending

After the import and the lunch `add` above:

```bash
uv run ledger balance
```

```text
checking      3336.60
savings        906.00
```

Names are sorted A to Z. Each number is the sum of that account's amounts.

```bash
uv run ledger months
```

```text
2026-01       1375.22
2026-02       1440.07
2026-03       1427.31
```

Each number is the net change for that month across every account: income plus outgoing amounts. A transfer out of checking and the matching transfer into savings cancel in this total. The March lunch (`-12.50`) is included in `2026-03`.

```bash
uv run ledger spending
```

```text
    Spending by category    
┏━━━━━━━━━━━━━━━┳━━━━━━━━━━┓
┃ Category      ┃      EUR ┃
┡━━━━━━━━━━━━━━━╇━━━━━━━━━━┩
│ housing       │ 2,850.00 │
│ groceries     │   797.60 │
│ restaurants   │   332.59 │
│ transport     │   135.57 │
│ health        │   119.70 │
│ subscriptions │    77.94 │
└───────────────┴──────────┘
```

Spending is money that left an account, shown as a positive amount, largest first. Rows whose category is `transfer` are left out, and income is left out because those amounts are positive. Restaurants include the 12.50 lunch.

### `python -m ledger` fails

Use `uv run ledger`. `python -m ledger` (and `uv run python -m ledger`) raises `ImportError`.

`src/ledger/__main__.py` is:

```python
from ledger import main

main()
```

`src/ledger/__init__.py` does not define `main`, so the import fails:

```text
ImportError: cannot import name 'main' from 'ledger'
```

The installed command calls `ledger.cli:main` directly, which is why `uv run ledger` works.

## 5. Web API

The API is a FastAPI app in `src/ledger/api.py`. It uses the same `ledger.db` as the CLI. The responses in this section match the database from section 4: one import of `data/transactions.csv` and the one lunch transaction (id 57). A second import, or another `add`, changes the totals and the next id.

### Start the server

```bash
uv run fastapi dev src/ledger/api.py
```

The development server listens on `http://127.0.0.1:8000` and reloads when code changes. Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) for the interactive API docs (Swagger UI). `--port` changes the port. The FastAPI CLI also reads the `PORT` environment variable. That variable does not affect `ledger.db`.

Leave the server running and run `curl` from another terminal, in the repository root.

`curl -i` also prints `date` and `server` headers. Those change every call, so the samples below keep the status line, `content-type`, and body.

### Amounts are strings

Send `amount` as a JSON string, minus sign included, for example `"-12.50"`. Balances, report totals, and stored amounts come back as strings too. Two decimal places are the limit.

On create, the body also needs:

- `date`: `YYYY-MM-DD`
- `account`: 1 to 50 characters, and an account that already exists (import creates them)
- `description`: 1 to 200 characters
- `category`: 1 to 50 characters

A value that fails those checks, or a date that is not a date, returns 422. An unknown account, or more than two decimal places, returns 400. The schema at `/docs` also accepts a JSON number for `amount`. A number is stored, and the response still returns a string. The examples send strings.

### The seven endpoints

| Method | Path | Success |
| --- | --- | --- |
| GET | `/api/accounts` | 200 |
| GET | `/api/transactions` | 200 |
| GET | `/api/transactions/{transaction_id}` | 200 |
| POST | `/api/transactions` | 201 |
| DELETE | `/api/transactions/{transaction_id}` | 204 |
| GET | `/api/reports/spending` | 200 |
| GET | `/api/reports/months` | 200 |

#### GET /api/accounts

One object per account that has transactions, sorted by name.

```bash
curl -i http://127.0.0.1:8000/api/accounts
```

```text
HTTP/1.1 200 OK
content-type: application/json

[{"name":"checking","balance":"3336.60"},{"name":"savings","balance":"906.00"}]
```

#### GET /api/transactions

Optional query parameters: `account` and `category`.

```bash
curl -i http://127.0.0.1:8000/api/transactions
```

```text
HTTP/1.1 200 OK
content-type: application/json
```

The body is a JSON array of 57 transactions, oldest first. The first object is the January rent row. The last is the lunch added in section 4.

```json
{"date":"2026-01-01","account":"checking","description":"Rent","category":"housing","amount":"-950.00","id":1}
```

```json
{"date":"2026-03-31","account":"checking","description":"Lunch","category":"restaurants","amount":"-12.50","id":57}
```

Filter by category:

```bash
curl -i "http://127.0.0.1:8000/api/transactions?category=interest"
```

```text
HTTP/1.1 200 OK
content-type: application/json

[{"date":"2026-01-28","account":"savings","description":"Interest","category":"interest","amount":"1.60","id":19},{"date":"2026-02-28","account":"savings","description":"Interest","category":"interest","amount":"2.00","id":37},{"date":"2026-03-28","account":"savings","description":"Interest","category":"interest","amount":"2.40","id":56}]
```

`account=savings` returns the six savings rows (HTTP 200).

#### GET /api/transactions/{transaction_id}

```bash
curl -i http://127.0.0.1:8000/api/transactions/1
```

```text
HTTP/1.1 200 OK
content-type: application/json

{"date":"2026-01-01","account":"checking","description":"Rent","category":"housing","amount":"-950.00","id":1}
```

```bash
curl -i http://127.0.0.1:8000/api/transactions/57
```

```text
HTTP/1.1 200 OK
content-type: application/json

{"date":"2026-03-31","account":"checking","description":"Lunch","category":"restaurants","amount":"-12.50","id":57}
```

```bash
curl -i http://127.0.0.1:8000/api/transactions/999
```

```text
HTTP/1.1 404 Not Found
content-type: application/json

{"detail":"there is no transaction 999"}
```

#### POST /api/transactions

```bash
curl -i -X POST http://127.0.0.1:8000/api/transactions \
  -H 'content-type: application/json' \
  -d '{"date":"2026-03-31","account":"checking","description":"Coffee","category":"restaurants","amount":"-3.50"}'
```

```text
HTTP/1.1 201 Created
content-type: application/json

{"date":"2026-03-31","account":"checking","description":"Coffee","category":"restaurants","amount":"-3.50","id":58}
```

Id 58 is the next id when 1 through 57 already exist. Another insert before this one takes 58, and this response uses the following id.

Unknown account, 400:

```bash
curl -i -X POST http://127.0.0.1:8000/api/transactions \
  -H 'content-type: application/json' \
  -d '{"date":"2026-03-31","account":"credit","description":"Lunch","category":"restaurants","amount":"-12.50"}'
```

```text
HTTP/1.1 400 Bad Request
content-type: application/json

{"detail":"there is no account called 'credit'"}
```

More than two decimal places is also 400, and nothing is stored:

```bash
curl -i -X POST http://127.0.0.1:8000/api/transactions \
  -H 'content-type: application/json' \
  -d '{"date":"2026-03-31","account":"checking","description":"Cents","category":"restaurants","amount":"-1.005"}'
```

```text
HTTP/1.1 400 Bad Request
content-type: application/json

{"detail":"-1.005 has more than two decimals"}
```

A date that is not `YYYY-MM-DD`, 422:

```bash
curl -i -X POST http://127.0.0.1:8000/api/transactions \
  -H 'content-type: application/json' \
  -d '{"date":"31/03/2026","account":"checking","description":"Lunch","category":"restaurants","amount":"-12.50"}'
```

```text
HTTP/1.1 422 Unprocessable Content
content-type: application/json

{"detail":[{"type":"date_from_datetime_parsing","loc":["body","date"],"msg":"Input should be a valid date or datetime, invalid character in year","input":"31/03/2026","ctx":{"error":"invalid character in year"}}]}
```

#### DELETE /api/transactions/{transaction_id}

This deletes the coffee transaction created above.

```bash
curl -i -X DELETE http://127.0.0.1:8000/api/transactions/58
```

```text
HTTP/1.1 204 No Content
content-type: application/json
```

The body is empty.

A missing id is 404:

```bash
curl -i -X DELETE http://127.0.0.1:8000/api/transactions/999
```

```text
HTTP/1.1 404 Not Found
content-type: application/json

{"detail":"there is no transaction 999"}
```

#### GET /api/reports/spending

Positive amounts, largest first. Transfers are excluded. This is the same set of numbers as `uv run ledger spending`, before the coffee insert (and after the coffee delete).

```bash
curl -i http://127.0.0.1:8000/api/reports/spending
```

```text
HTTP/1.1 200 OK
content-type: application/json

{"housing":"2850.00","groceries":"797.60","restaurants":"332.59","transport":"135.57","health":"119.70","subscriptions":"77.94"}
```

#### GET /api/reports/months

```bash
curl -i http://127.0.0.1:8000/api/reports/months
```

```text
HTTP/1.1 200 OK
content-type: application/json

{"2026-01":"1375.22","2026-02":"1440.07","2026-03":"1427.31"}
```

## 6. Tests, lint, and format

```bash
uv run pytest
```

The current suite is 17 tests, and a successful run ends with `17 passed`.

- `tests/test_reports.py` checks balances, spending by category, and net by month, including that a transfer is not spending.
- `tests/test_storage.py` checks CSV import, adding a row, a missing account, and an amount with more than two decimals.
- `tests/test_api.py` calls the API over HTTP and checks list, filter, get, create, and delete, including status codes 400, 404, and 422.
- `tests/conftest.py` gives those tests an empty SQLite database in memory. pytest does not read or write `ledger.db`.

Lint and format:

```bash
uv run ruff check
uv run ruff format
```

`uv run ruff check` applies the rule set in `pyproject.toml`: `E`, `F`, `I`, `B`, `UP`, and `SIM`. `uv run ruff format` rewrites files. To see whether formatting would change anything, which is what CI runs:

```bash
uv run ruff format --check
```

## 7. Continuous integration

`.github/workflows/ci.yml` is the workflow named `CI`. It runs on:

- a push to `main`
- every pull request

The job is `checks`, on `ubuntu-latest`:

1. `actions/checkout@v7`
2. `astral-sh/setup-uv@v10.3.3`
3. `uv sync --locked`
4. `uv run ruff check`
5. `uv run ruff format --check`
6. `uv run pytest`

`uv sync --locked` installs from `uv.lock` and fails if the lockfile does not match `pyproject.toml`.

`main` is protected by an active ruleset named `Protect main` on the default branch. Changes reach `main` through a pull request. The ruleset requires the status check `checks` (this job) to pass before the pull request can be merged. Merge, squash, and rebase are all allowed. The required number of approving reviews is 0, so the green `checks` run is the gate.

## 8. Contributing

```bash
git checkout main
git pull origin main
git checkout -b feature/short-description
```

Edit, then:

Stage the files this change touches, commit, and push the branch. The `git add` line below is only an example:

```bash
git add src/ledger/cli.py
git commit -m "Describe the change"
git push -u origin HEAD
```

Open a pull request into `main`. Wait until the `checks` job is green, then merge, squash, or rebase.

Branch names in this repository look like `feature/api` and `refactor/package`. Any name is fine. The ruleset does not require a prefix.

## Use of AI

Labs 6 and 7 (Checkpoint 2): I used Claude Code (Anthropic) to write the code at the `TODO` spots and to run the lab steps and checks. The prompt was "do Labs 6 and 7 of ie-smd in my smd-app repo". I reviewed every change, and I checked the results myself: the `diff` checks, the SQL query and the error cases are listed in pull requests #2 and #3.

Labs 8 and 9 (Checkpoint 3): I used Claude Code (Anthropic) to write the code at the `TODO` spots of the API and the tests, and to run the lab steps and checks. The prompt was "look into what needs to be done for software management class checkpoint 3", followed by asking it to build Labs 8 and 9 and then to upload them to GitHub. At my request it also pushed the branches, opened and merged the pull requests, created the ruleset, ran the red/green check and tagged `cp3`. I checked that the results matched the lab and submitted the link on Blackboard myself.

## Author

paulhgeorge-creator
