## Error

A page that needs a license shows an error such as:

```text
NetLicensing\RestException
Missing parameter "apiKey"
  or
Missing parameter "username" / "password"
  or
Unsupported response status code 401: Unauthorized
```

With `APP_DEBUG=false`, visitors see the "500" error page and the message is in `storage/logs`.

## Cause

NetLicensing rejected the credentials, or they are missing.

## Solution

`php artisan app:doctor --licensing` checks the settings and asks NetLicensing about them, and names what is wrong.

1. Check these settings in `.env`. For `APIKEY` (recommended):

   ```dotenv
   NETLICENSING_SECURITY_MODE=APIKEY
   NETLICENSING_APIKEY=your-api-key
   ```

   For `BASIC_AUTH`:

   ```dotenv
   NETLICENSING_SECURITY_MODE=BASIC_AUTH
   NETLICENSING_USERNAME=your-username
   NETLICENSING_PASSWORD=your-password
   ```

2. Get or check your API key in the [NetLicensing console](https://ui.netlicensing.io/#/settings).
3. If you cached the configuration, run `php artisan config:cache` again.

To try the application with the demo product, copy the `NETLICENSING_*` values from the current [`.env.example`](https://github.com/Labs64/laravel-boilerplate/blob/master/.env.example).

To work without NetLicensing for now, set `NETLICENSING_DRIVER=fake`: the offline driver answers from `config/protection.php` with no network. It refuses to run in production. See [Membership plans](Membership-Plans-setup).

Older installations may use names starting with `LABS64_NETLICENSING_`. Rename them to `NETLICENSING_`.

## Other errors

Access stays blocked whenever the license check fails.

| Message | Check |
| --- | --- |
| `Missing parameter "username"` although you use an API key | The spelling of `NETLICENSING_SECURITY_MODE`. Allowed values are `APIKEY` and `BASIC_AUTH` |
| `Unsupported response status code 0` | The server can't reach NetLicensing: network, DNS, proxy or firewall |
| `Unsupported response status code 403` | Whether your API key may perform the action. When creating a shop link, a return address that contains `localhost` or an IP address is also refused. Current versions send a local address through `localtest.me`, so [update](https://github.com/Labs64/laravel-boilerplate) if you see this on your own machine |
| The shop's return link opens an error page on your machine | Your router blocks `localtest.me`. Add `127.0.0.1 localtest.me` to `/etc/hosts` |
| `Unsupported response status code` with another number | The text after the number, and your product settings |

## No error, but everyone gets in

Administrators are never checked, so test with a normal user.

If other users get in while NetLicensing is failing, your copy of `app/Http/Middleware/Protection.php` is an earlier version that let such requests through. Update it from the [repository](https://github.com/Labs64/laravel-boilerplate/blob/master/app/Http/Middleware/Protection.php).
