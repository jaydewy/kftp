# KFTP

KFTP is an event-based trailer park reservation management application built in Ruby on Rails.
It manages active events, campers, lots and site types, reservations, fees,
discounts, extras, payments, check-ins, and operational reports.

## Technology

- Ruby 3.3.11
- Rails 7.2
- MySQL/MariaDB
- Puma
- Hotwire (Turbo and Stimulus)
- Importmap
- Capistrano 3

## Prerequisites

- Ruby 3.3.11 with Bundler
- MySQL 5.7 or newer
- A MySQL account with permission to create and manage the development and test databases
- RVM is used by the production deployment configuration

## Local setup

1. Install Ruby dependencies:

   ```sh
   bin/setup
   ```

   `bin/setup` installs gems and runs `bin/rails db:prepare`.

2. Configure MySQL for the development environment. The default
   `config/database.yml` uses:

   - Username: `kftp`
   - Password: `password`
   - Socket: `/var/run/mysqld/mysqld.sock`
   - Development database: `kftp_development`
   - Test database: `kftp_test`

   Create the MySQL account and databases, or edit
   `config/database.yml` for your local environment.

3. Create and seed the database:

   ```sh
   bin/rails db:prepare
   bin/rails db:seed
   ```

   The seed file creates sample event, fee, lot, camper, and user records.
   The sample user is `admin@example.com` with password `admin`. Change or
   remove these credentials before using the application in any shared or
   production environment.

4. Start the development server:

   ```sh
   bin/rails server
   ```

   Visit `http://localhost:3000`.All emails 

Development email previews are handled with Letter Opener. Local email and
other development behavior can be configured in `config/environments/development.rb`.

## Database configuration

Production uses `KFTP_DATABASE_PASSWORD` for the database password. Set it in
the production environment or in the server's linked database configuration:

```sh
export KFTP_DATABASE_PASSWORD='your-production-password'
```

Keep `config/master.key` and production credentials outside source control.
The application also expects MySQL database names and credentials to be
available to Rails in the environment where it runs.

## Running the tests

Run the Rails test suite:

```sh
bin/rails test
```

Run system tests:

```sh
bin/rails test:system
```

System tests use Capybara and Selenium. A compatible browser and driver must
be installed and available on your local `PATH`.

## Application areas

- Reservations and camper search
- Active and historical events
- Lots and site types
- Fees, discounts, and extras
- Payment methods and payments
- Check-in and check-out status
- Confirmation and password-reset mail
- Totals, vacancy, email, discount, invoice, and event reports
- User authentication and active session management

The root route is the reservation index.

## Deployment

The project uses Capistrano. The main branch and RVM Ruby `ruby-3.3.11` are
configured in `config/deploy.rb`.All emails 

Before deploying, ensure SSH access and RVM are configured on the target
server, and provide the linked files listed in `config/deploy.rb`:

- `config/database.yml`
- `config/master.key`
- `config/environments/production.rb`

Deploy to production:

```sh
bundle exec cap production deploy
```

The production stage is configured in `config/deploy/production.rb`. Run the
same workflow for another stage if it has been configured:

```sh
bundle exec cap staging deploy
```

Production forces SSL and serves assets from precompiled static files. Database
migrations are run as part of the Capistrano Rails migration tasks.
