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

## Development status
- Framework scaffold and default welcome route are present.
- Project requirements, domain model and application features remain to be defined.

Do not commit local environment credentials.
