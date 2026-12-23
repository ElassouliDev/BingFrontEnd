# Bing

Laravel backend, mobile API and dashboards for merchant offers, orders and loyalty points.

## Features

- Merchants, branches and opening hours
- Offers and meals
- Orders with status timelines and ratings
- Loyalty points and rewards per merchant
- Packages and wallet
- Notifications

## Tech stack

- Laravel 7.0
- PHP `^7.2.5`
- MySQL or another Laravel-supported database
- Firebase
- Laravel Passport
- Pusher
- Spatie Permission

## Getting started

You need:

- PHP matching `^7.2.5`
- Composer
- A database such as MySQL
- Node.js and npm

```bash
git clone https://github.com/ElassouliDev/BingFrontEnd.git
cd BingFrontEnd
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan passport:install
npm install
npm run dev
php artisan serve
```

Set the `DB_*` values in `.env` before running the migrations.

## Project structure

| Path | Contents |
|---|---|
| `routes/api.php` | API routes |
| `routes/web.php` | Web routes |
| `app/Http/Controllers` | Controllers |
| `app/Models` | Models |
| `database/migrations` | Database structure |
| `resources/views` | Blade templates |

## Notes

- This project uses an older Laravel version that no longer receives security updates. Upgrade it before using it in production.
- Older project, not under active development. Last updated in 2022.
