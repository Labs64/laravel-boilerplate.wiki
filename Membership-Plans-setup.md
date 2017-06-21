To access the NetLicensing Management Console you will need a NetLicensing vendor account. If you do not have one already, [signup here](https://go.netlicensing.io/console/v2/content/register.xhtml) or use `demo:demo` account for testing purposes.

After you've logged in to NetLicensing Management Console you'll need to create a _Product_, _Product Module_ and _License Template(-s)_.

## Create product

Consider following product attributes:
- _Number_ will be used to identify product at `LABS64_NETLICENSING_PRODUCT_NUMBER` (see below)
- _Auto-create Licensee_ set to `true`

<img width="576" alt="laravel-boilerplate-nlic-01-product" src="https://user-images.githubusercontent.com/1361258/27259270-fd09d640-540e-11e7-8990-5a18aaa5e923.png">

## Create product module

Consider following product module attributes:
- _Number_ will be used to identify product module at `LABS64_NETLICENSING_PRODUCT_MODULE_NUMBER ` (see below)
- _Product Number_ set to defined above product number
- _Licensing Model_ set to `Subscription`

<img width="473" alt="laravel-boilerplate-nlic-02-productmodule" src="https://user-images.githubusercontent.com/1361258/27259269-fd0957e2-540e-11e7-86de-7d8f7941d42b.png">

## Create license template(-s)

Consider following license template attributes:
- _Product Module Number_ set to defined above product module number
- _License Type_ set to `TimeVolume`
- Set _Automatic_ and _Hidden Template_ to `true` is you want to define default (auto-assigned licenses; e.g. 1 day)

<img width="495" alt="laravel-boilerplate-nlic-03-license-template" src="https://user-images.githubusercontent.com/1361258/27259268-fd094b94-540e-11e7-868e-6cb60fd5a918.png">

## Verify license templates

A defined set of available _License Templates_ might be looking as follows:
- 1 day (this will be assigned as a default license after _Licensee_ creation)
- 1 week
- 1 month
- 1 year

<img width="996" alt="laravel-boilerplate-nlic-04-license-templates" src="https://user-images.githubusercontent.com/1361258/27260148-b511ace4-5424-11e7-9b3a-37cd708e79fb.png">

## Configure NetLicensing properties

Open and edit `.env` file. Provide NetLicensing connection parameters (e.g. `Username`, `Password`, `APIKey`, `SecurityMode`) as well as created _Product_ and _Product Module_ identifiers.

```
# Labs64 NetLicensing
LABS64_NETLICENSING_USERNAME=demo
LABS64_NETLICENSING_PASSWORD=demo
LABS64_NETLICENSING_APIKEY=
LABS64_NETLICENSING_SECURITY_MODE=BASIC_AUTH
LABS64_NETLICENSING_PRODUCT_NUMBER=LB-DEMO
LABS64_NETLICENSING_PRODUCT_MODULE_NUMBER=LB-SUBSCRIPTION-PLAN
```

## Source code examples

To protect the pages, use middleware `"protection: {product-module-number}, {failed-route-name}"`
where:
- `{product-module-number}` - the product module number created at NetLicensing
- `{failed-route-name}` - the name of the route to handle non-authorized access.

```php
// Example
Route::get('foo-path', 'FooController@index')->middleware('protection:foo-product-module-number, boo.path.access_denied');
Route::get('boo-path/access-denied','FooController@accessDenied')->name('boo.path.access_denied');
```

To protect content of the page, use blade directive `"protection"`.

```blade
// Example
@protection(foo-product-module-number-1)
    Access granted to foo-product-module-number-1
@elseifprotection(foo-product-module-number-2)
    Access granted to foo-product-module-number-2
@elseprotection
    Access denied
@endprotection
```