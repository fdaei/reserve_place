# Reserve Place

![Laravel](https://img.shields.io/badge/Laravel_10-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP_8.1+-777BB4?style=flat-square&logo=php&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire_3-FB70A9?style=flat-square&logo=livewire&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

A Laravel application for managing accommodation listings, reservations, tours, support workflows, and administrative operations.

## Domain overview

The project models the main workflows of a reservation platform:

- Residences, galleries, options, cities, provinces, and countries
- Booking requests, bookings, discount codes, commissions, and settlements
- Tours, food stores, popular destinations, and configurable content
- Comments, support tickets, ticket conversations, and notifications
- Roles, permissions, activity logs, and security events
- Host wallet transactions and withdrawal requests
- Blog posts, pages, banners, and footer content

## Technology

- PHP 8.1+
- Laravel 10
- Livewire 3
- Laravel Sanctum
- MySQL-compatible database
- Vite
- PHPUnit
- Jalali date support

## Getting started

### Requirements

- PHP 8.1 or newer
- Composer
- Node.js and npm
- MySQL or a compatible database

### Installation

```bash
git clone https://github.com/fdaei/reserve_place.git
cd reserve_place

composer install
npm install

cp .env.example .env
php artisan key:generate
```

Configure the database connection in `.env`, then prepare the application:

```bash
php artisan migrate
npm run build
```

Run the development server:

```bash
php artisan serve
```

For frontend development with hot reload:

```bash
npm run dev
```

## Project structure

- `app/Models` - reservation, content, support, and administration domain models
- `app/Http/Controllers/Admin` - administrative HTTP controllers
- `database/migrations` - database schema history
- `resources` - frontend assets and views
- `routes` - web, API, console, and channel routes
- `config` - application and integration configuration

## Quality checks

Run the automated test suite:

```bash
php artisan test
```

Format PHP code with Laravel Pint:

```bash
./vendor/bin/pint
```

## Security

Never commit a real `.env` file, production credentials, database dumps, or user data. Use `.env.example` for documented configuration placeholders.

## Status

This repository is under active development. Interfaces and setup steps may evolve as reservation and administration workflows are completed.
