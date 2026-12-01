Membership plans use [Labs64 NetLicensing](https://netlicensing.io). `.env.example` points to a demo product, so you can try the membership page at `/membership` straight away. For your own application, set up your own product as described here.

You need a NetLicensing account. Sign up and manage products in the [NetLicensing console](https://ui.netlicensing.io).

## 1. Create a product

* Note its **number**. It goes into `NETLICENSING_PRODUCT_NUMBER`.
* Switch on **licensee auto-create** (`licenseeAutoCreate`), so that a customer is created the first time a user is checked.

The application identifies a user to NetLicensing by email address (licensee number) and name. You can change this under `defaults.licensee` in `config/protection.php`.

## 2. Create a product module

* Add it to your product.
* Choose the **Subscription** licensing model.
* Note its **number**. It goes into `NETLICENSING_PRODUCT_MODULE_NUMBER`.

## 3. Create license templates

Add one [TIMEVOLUME license template](https://netlicensing.io/wiki/license-template-services) per plan, with a period and a price. For example 1 week, 1 month and 1 year.

* **Automatic**: every new customer gets a license from this template. With price 0 it works as a free trial, for example 1 day.
* **Hidden**: the template is not offered for purchase in the NetLicensing Shop.

## 4. Configure the application

```dotenv
NETLICENSING_SECURITY_MODE=APIKEY
NETLICENSING_APIKEY=your-api-key

# only for NETLICENSING_SECURITY_MODE=BASIC_AUTH
NETLICENSING_USERNAME=
NETLICENSING_PASSWORD=

NETLICENSING_PRODUCT_NUMBER=your-product-number
NETLICENSING_PRODUCT_MODULE_NUMBER=your-module-number
```

You get an API key in the [console](https://ui.netlicensing.io/#/settings). See [NetLicensing security](https://netlicensing.io/wiki/security).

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
* **On `localhost` the shop has no link back.** NetLicensing refuses return addresses on your own machine, so the application leaves them out. After a test purchase, the old result stays cached until it expires. To check again sooner, sign in and open `/membership/clear-cache`. On a public address the return link works.
* If no shop link can be created, the membership page says that the shop is unavailable, and the error is logged. Access stays closed.
* Administrators can see the cached results under **Permissions** (`/admin/permissions`).

If something fails, see [NetLicensing connection error](NetLicensing-Connection-Error).
