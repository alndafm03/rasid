# Rasid — راصد

An early-stage Laravel application. The repository currently contains the framework starter structure and default welcome page; domain-specific features have not yet been implemented in the inspected routes.

## Technology stack
PHP 8.2+, Laravel 12, Composer, Vite and PHPUnit.

## Local setup
```bash
git clone https://github.com/alndafm03/rasid.git
cd rasid
composer install
cp .env.example .env
php artisan key:generate
```

Configure the local database in `.env` (create the SQLite file first if using SQLite), then run:

```bash
php artisan migrate
npm install
npm run build
php artisan serve
```

Run starter tests with `php artisan test`.

## Verify the starter app

```mermaid
flowchart LR
    Request[GET /] --> Route[Web route]
    Route --> View[Welcome view]
    View --> Result[200 OK]
```

After setup, keep the development server running and use a second terminal:

```bash
curl -sS -o /dev/null -w '%{http_code}\\n' http://127.0.0.1:8000/
php artisan test --filter=ExampleTest
```

The [feature test](tests/Feature/ExampleTest.php) expects HTTP 200 from the [welcome route](routes/web.php). This check establishes a baseline for framework startup. Domain behavior still needs its own acceptance tests.

## Development status
- Framework scaffold and default welcome route are present.
- Project requirements, domain model and application features remain to be defined.

Do not commit local environment credentials.
