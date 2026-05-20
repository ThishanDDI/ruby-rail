# Blog

A Ruby on Rails blog application built with Rails 8.1, Hotwire (Turbo + Stimulus), SQLite, and Solid adapters for cache, queue, and cable.

## Requirements

- Ruby 3.x
- Bundler
- SQLite3

## Getting Started

### 1. Install dependencies

```bash
bundle install
```

### 2. Setup the database

```bash
bin/rails db:create db:migrate db:seed
```

### 3. Start the development server

```bash
bin/dev
```

The app will be available at `http://localhost:3000`.

## Project Structure

```
app/
  assets/         # Stylesheets and images
  controllers/    # Action controllers
  helpers/        # View helpers
  javascript/     # Stimulus controllers and JS entry point
  jobs/           # Active Job classes
  mailers/        # Action Mailer classes
  models/         # Active Record models
  views/          # ERB templates and layouts
config/
  routes.rb       # Application routes
  database.yml    # Database configuration
  importmap.rb    # JS import map
db/
  seeds.rb        # Seed data
test/             # Minitest test suite
```

## Running Tests

```bash
bin/rails test
```

## Technology Stack

| Layer        | Technology                        |
|--------------|-----------------------------------|
| Framework    | Rails 8.1                         |
| Database     | SQLite3                           |
| Asset Pipeline | Propshaft                       |
| JS Framework | Importmap + Stimulus + Turbo      |
| Cache        | Solid Cache                       |
| Queue        | Solid Queue                       |
| Web Server   | Puma                              |

## Deployment

This project includes a `Dockerfile` and `config/deploy.yml` for containerised deployment via [Kamal](https://kamal-deploy.org/).

```bash
bin/kamal deploy
```

## Security Checks

```bash
bin/brakeman        # Static analysis for security vulnerabilities
bin/bundler-audit   # Checks gems for known CVEs
```
