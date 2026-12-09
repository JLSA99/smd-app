# smd-app

   Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it 

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

Copy `.env.example` to `.env` and choose a password for PostgreSQL. Then start the API, the database and the page:

    cp .env.example .env
    docker compose up --build

The page is at http://localhost:8080 and the API at http://localhost:8000.

Load the CSV file into PostgreSQL (use the password from `.env`; this command runs on your computer, so the host is localhost):

    DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

## Roadmap

  - Monthly report of income and spending
  - A database instead of a CSV file
  - A web API and a dashboard

## Author 
JSA
