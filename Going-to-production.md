A checklist for a live installation. `.env.example` explains every setting.

## Settings

* `APP_ENV=production`, `APP_DEBUG=false`, and a generated `APP_KEY`.
* `APP_URL` with `https://`: links, mails and passkeys use it.
* Behind a reverse proxy or load balancer (one that ends HTTPS, for example), `TRUSTED_PROXIES` set to its addresses, or `*` when the application can only be reached through it. Otherwise links use `http` and every visitor shares the proxy's rate limits.
* Real mail: `MAIL_MAILER`, `MAIL_HOST`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM_ADDRESS`.
* With licensing on: `NETLICENSING_DRIVER=netlicensing` and your own product. Test mode refuses to run in production. See [NetLicensing Setup](NetLicensing-Setup).
* Recommended: `REQUIRE_TWO_FACTOR_FOR_ADMINISTRATORS=true`.

## Install

```bash
composer install --no-dev --optimize-autoloader
php artisan app:setup
npm ci && npm run build
php artisan config:cache && php artisan route:cache && php artisan view:cache
```

`app:setup` migrates, and seeds only an empty database. It creates no sample accounts in production. **Never run `db:seed`**: it empties the users and roles tables.

## Your administrator account

Register, then:

```bash
php artisan app:make-admin you@example.com
```

## Background processes

* **Scheduler**: a cron job running `php artisan schedule:run` every minute. It removes activity log entries older than `ACTIVITYLOG_RETENTION_DAYS`.
* **Queue worker**: only with `QUEUE_CONNECTION=database` or `redis`, run `php artisan queue:work` under a process manager. With the default `sync`, mail is sent while the page waits.

## Check

```bash
php artisan app:doctor
```

It fails on settings that are unsafe in production. With licensing on, add `--licensing`.
