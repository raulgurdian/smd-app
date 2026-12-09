# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Run it with Docker

1. Copy the example settings and choose a password (letters and numbers only):

       cp .env.example .env

2. Start the API, PostgreSQL and the web page:

       docker compose up --build

3. Open the page at http://localhost:8080. The API is at http://localhost:8000/api.

4. Load the CSV file into PostgreSQL (with the password from `.env`):

       DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

The data is kept in the volume `pgdata`: it survives `docker compose down`
(but not `docker compose down -v`).

## Author

raulgurdian
