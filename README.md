# Wijha ✈️

Wijha is a Laravel flight reservation platform. Travelers can search and compare flights, choose seats, and manage bookings. Airline teams manage flight schedules and seat inventory, while platform administrators oversee airlines, users, bookings, and payments.

**[Open the live preview](https://nouralsuht.github.io/wijha/)** · [Browse the Wijha source code](https://github.com/nouralsuht/wijha/tree/nour)

The GitHub Pages preview shows the landing page, destination carousel, cabin selection, and a sample booking lookup. Run Laravel locally to try live search, accounts, booking, and payment.

## Features

- **Flight discovery** · Search by route and travel dates, browse destinations, and compare fares, baggage allowances, and available seats.
- **Booking flow** · Add passenger and contact details, select seats, review the itinerary, and complete Stripe Checkout. Selected seats are held for 15 minutes while checkout is pending.
- **Traveler account** · View booking history and tickets, look up a reservation, and manage profile details.
- **Wijha Copilot** · Ask travel questions and compare flight options with Google Gemini. Passport scanning can help fill passenger details when configured.
- **Airline and platform administration** · Manage flight inventory and reservations, with role-based access for airline staff and platform administrators.

## Tech stack

PHP 8.2+ · Laravel 12 · Blade · Tailwind CSS · Vite · MySQL or SQLite · Stripe Checkout · Google Gemini

## Run locally

Install PHP 8.2+, Composer, Node.js, and npm. The following PowerShell commands use SQLite with PHP’s `pdo_sqlite` extension. Run them from a fresh clone.

```powershell
git clone --branch nour https://github.com/nouralsuht/wijha.git
cd wijha
composer install
Copy-Item .env.example .env
php artisan key:generate
if (-not (Test-Path database/database.sqlite)) { New-Item database/database.sqlite -ItemType File }
php artisan migrate --seed
npm ci
npm run build
php artisan serve
```

Open [Wijha locally](http://127.0.0.1:8000/). For MySQL, create a database and set `DB_CONNECTION=mysql` and the corresponding `DB_*` values in `.env` before running migrations. Enable PHP’s `pdo_mysql` extension.

## Try the booking flow

1. Sign in as `traveler@demo.example.test` with the local demo password `FlyNow-Demo-2026!`.
2. Search for a one-way **Amman (AMM) → Dubai (DXB)** flight departing tomorrow. Choose flight `RJD000O` in Economy from the seeded results.
3. Enter the passenger details, choose an available seat, and review the itinerary. Configure Stripe test credentials to complete a test checkout.
4. To view a seeded confirmation, open `/my/bookings/DEMO0500` as the demo traveler.

For an existing local database, load the sample records with `php artisan db:seed --class=DemoSeeder`. The [demo data guide](https://github.com/nouralsuht/wijha/blob/nour/docs/demo-data.md) lists the sample accounts and flights.

| Area | Local route |
| --- | --- |
| Flight search | `/flights` |
| Destinations | `/destinations` |
| Customer bookings | `/my/bookings` |
| Wijha Copilot | `/my/assistant` |
| Airline staff sign-in | `/airline/login` |
| Platform admin sign-in | `/admin/login` |

## Integrations and testing

- **Stripe** · Set `STRIPE_KEY`, `STRIPE_SECRET`, and `STRIPE_WEBHOOK_SECRET` in `.env`. The webhook endpoint is `/stripe/webhook`.
- **Gemini** · Set `GEMINI_API_KEY` and `GEMINI_MODEL` in `.env`. See the [Gemini setup guide](https://github.com/nouralsuht/wijha/blob/nour/docs/gemini-assistant.md).
- **Tests** · Run `php artisan test`. To check the seeded booking data, run `php artisan test --filter=DemoSeederTest`.

[Database ER diagram](https://dbdiagram.io/d/6ace73bde308025ea5e4d931) · [ERD PDF](https://github.com/nouralsuht/wijha/blob/nour/assets/ERD.pdf)
