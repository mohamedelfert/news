# News

A small **Laravel 5.5** news management application: authenticated users manage news items through a resource controller, with file records attached to the data model.

## What's included

- **Authentication** — Laravel's built-in auth scaffolding (login, registration, password reset) with a `/home` dashboard after login.
- **News CRUD** — resource routes for news items, protected by the `auth` middleware.
- **Files** — a `files` table/model alongside the `news` table.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.0+, Laravel 5.5 |
| Frontend | Blade, Bootstrap 3 (Sass), Vue 2, Laravel Mix 1 |
| Database | MySQL (via Eloquent migrations) |

## Getting started

### Requirements

- PHP 7.0 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/news.git
cd news

composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`, then run:

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

Open `http://127.0.0.1:8000`, register or log in, and manage news items from the dashboard.

## Testing

```bash
vendor/bin/phpunit
```
