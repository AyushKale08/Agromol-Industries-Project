# Agromol

Agromol is a Flask-based inventory + order management app for tracking items (per unit/category), stock across multiple locations, deliveries, and invoices. It also supports role-based access (`admin` and `viewer`) and login via an email OTP flow (with a console fallback for development).

## Features

- Items with tax rate, unit price, and base quantity
- Stock ledger (`StockEntry`) per item and per location
- Orders with line items (supports “packets” metadata for kg items)
- Deliveries with accepted/rejected quantities and mismatch reasons
- Invoice (HTML + PDF export)
- Stock and orders reports (PDF/CSV exports)
- Role-based access control:
  - `admin`: manage items, orders, deliveries, locations, packaging materials, users
  - `viewer`: view dashboards and (depending on routes) access read-only reports

## Tech Stack

- Python 3
- Flask + Jinja2
- Flask-Login
- Flask-SQLAlchemy + SQLAlchemy
- SQLite by default (configurable)

## Quickstart (Local)

1. Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Run the app:

```bash
python app.py
```

By default, the app uses:
- `sqlite:///agromol.db` as `DATABASE_URL` (when `DATABASE_URL` is not set)
- `SECRET_KEY` = `dev-secret-change-me` (override for production)

3. Create/seed data (optional, depending on your workflow):

- Default admin is created automatically on first request using these environment variables (or defaults):
  - `ADMIN_USERNAME` (default: `admin`)
  - `ADMIN_PASSWORD` (default: `admin123`)
  - `ADMIN_EMAIL` (default: `admin@agromol.com`)

For convenience scripts:

```bash
python create_admin_user.py
python create_viewer_user.py
python seed_locations.py
```

## Configuration

Common environment variables used by the app:

- `DATABASE_URL`
  - Example (SQLite): `sqlite:///agromol.db`
  - Example (Postgres): `postgresql+psycopg2://user:pass@host:5432/dbname`
- `SECRET_KEY` (required for production)
- `DISABLE_CSRF`
  - Set to `true`/`1` to disable CSRF protection if your hosting setup makes form CSRF tokens difficult.
- OTP email settings (used to send the login OTP):
  - `SMTP_SERVER` (default: `smtp.gmail.com`)
  - `SMTP_PORT` (default: `587`)
  - `SMTP_USERNAME`
  - `SMTP_PASSWORD`
  - If SMTP credentials are missing, OTPs fall back to the server console for development.
- Branding (optional):
  - `BRAND_NAME`
  - `BRAND_LOGO_URL`
- Invoice seller details (optional):
  - `COMPANY_NAME`
  - `COMPANY_ADDRESS`
  - `COMPANY_GSTIN`
  - `COMPANY_STATE`
- Optional default locations:
  - `SEED_DEFAULT_LOCATIONS` (set to `true` to seed default locations at startup)

## Running with Gunicorn (Production)

This project includes a `Procfile`:

- `web: gunicorn app:app`

Example:

```bash
gunicorn app:app
```

## Vercel Note

The included `vercel.json` routes to `api/index.py`, but this repository does not contain an `api/` folder. If you deploy to Vercel, you may need to adjust `vercel.json` (or add an `api/index.py` entrypoint) to match your deployment setup.

## License

Add your license here.

