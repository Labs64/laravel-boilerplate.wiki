Membership plans use [Labs64 NetLicensing](https://netlicensing.io). You can work on the member area without an account first, then connect your own product.

## Start without an account

A new installation uses the offline driver: `.env.example` sets `NETLICENSING_DRIVER=fake`. It answers every licence check from `config/protection.php`, with no network, and lets everybody in. To see how the pages look for users without a licence, set the answer:

```dotenv
NETLICENSING_FAKE_STATE=invalid   # valid, invalid, expired or error
```

Under `fake.users` in `config/protection.php` you can give single users their own answer, by email address, and under `fake.plans` the plans the membership page lists.

The offline driver refuses to run in production, and `php artisan app:doctor` fails there while it is set.

## Try the demo product

`.env.example` also holds the credentials of a demo product. Set `NETLICENSING_DRIVER=netlicensing` to ask NetLicensing with them, and open `/membership` as a user who isn't an administrator.

## Connect your own product

You need a NetLicensing account. Sign up and manage products in the [NetLicensing console](https://ui.netlicensing.io).

### 1. Create a product

* Note its **number**. It goes into `NETLICENSING_PRODUCT_NUMBER`.
* Switch on **licensee auto-create** (`licenseeAutoCreate`), so that a customer is created the first time a user is checked.

The application identifies a user to NetLicensing by email address (licensee number) and name. You can change this under `defaults.licensee` in `config/protection.php`. New addresses are stored in lower case; addresses stored before that are left as they are, so existing licensees keep their number.

### 2. Create a product module

* Add it to your product.
* Choose the **Subscription** licensing model.
* Note its **number**. It goes into `NETLICENSING_PRODUCT_MODULE_NUMBER`.

### 3. Create license templates

Add one [TIMEVOLUME license template](https://netlicensing.io/wiki/license-template-services) per plan, with a period and a price. For example 1 week, 1 month and 1 year.

* **Automatic**: every new customer gets a license from this template. With price 0 it works as a free trial, for example 1 day.
* **Hidden**: the template is not offered for purchase in the NetLicensing Shop.

### 4. Configure the application

```dotenv
NETLICENSING_DRIVER=netlicensing
NETLICENSING_SECURITY_MODE=APIKEY
NETLICENSING_APIKEY=your-api-key

# only for NETLICENSING_SECURITY_MODE=BASIC_AUTH
NETLICENSING_USERNAME=
NETLICENSING_PASSWORD=

NETLICENSING_PRODUCT_NUMBER=your-product-number
NETLICENSING_PRODUCT_MODULE_NUMBER=your-module-number
```

You get an API key in the [console](https://ui.netlicensing.io/#/settings). See [NetLicensing security](https://netlicensing.io/wiki/security).

Then run `php artisan app:doctor --licensing`: it asks NetLicensing whether it knows the key, the product and the module, and says in plain words what is wrong.

The optional `NETLICENSING_SHOP_SUCCESS_URL`, `NETLICENSING_SHOP_CANCEL_URL` and matching `..._TITLE` settings control the return links of the shop.

## Protect a route

```text
protection:{product-module-number},{failed-route-name}
```

Don't put a space after the comma.

```php
Route::get('reports', [ReportController::class, 'index'])
    ->middleware('protection:MY-MODULE,reports.denied');

Route::get('reports/access-denied', [ReportController::class, 'denied'])
    ->middleware('auth')
    ->name('reports.denied');
```

Guests are sent to the login page. Users without a license are sent to the failed route, with `dest` and `product_module_number` in the query string.

## Protect part of a page

```blade
@protection('MODULE-A')
    Content for module A
@elseprotection('MODULE-B')
    Content for module B
@else
    Access denied
@endprotection
```

Nothing is licensed for guests.

## Good to know

* **Administrators always have access.** Test your plans with a normal user. The exempt roles are `except_roles` in `config/protection.php`.
* **Results are cached** per user for the time NetLicensing returns. The shop's return link clears the cache. To clear it yourself, send the signed-in user to the `protection.membership.clear_validation_cache` route.
* **A failed check blocks access.** If NetLicensing returns an error or can't be reached, the request ends in an error page. Cached results keep working until they expire. Earlier versions of `app/Http/Middleware/Protection.php` let such requests through, so update that file if yours does.
* **On `localhost` the shop links back through `localtest.me`.** NetLicensing refuses return addresses on `localhost` or `127.0.0.1`, so a local installation sends `localtest.me` instead, with the same port and path. That name points to `127.0.0.1` in public DNS, and the application sends the browser on to `APP_URL`, where you are signed in. Some routers block such names (DNS rebinding protection), and `php artisan app:doctor` then warns. If your browser can't open `http://localtest.me`, add `127.0.0.1 localtest.me` to `/etc/hosts`, or use a name of your own with `NETLICENSING_SHOP_LOCAL_RETURN_HOST`.
* If no shop link can be created, the membership page says that the shop is unavailable, and the error is logged. Access stays closed.
* Administrators, and roles with `membership.manage`, see the cached result of every user under **Membership** (`/admin/membership`), and can check it again there.
* `/member/example` is a working example of a page behind a licence (`LicensedExampleController`). Copy it, or delete it with the files listed above its route in `routes/web.php`.

If something fails, see [NetLicensing connection error](NetLicensing-Connection-Error).
