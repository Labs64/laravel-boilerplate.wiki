### Error

```
NetLicensing\RestException
Missing parameter "username"
  or
Missing parameter "password"
  or
Missing parameter "apiKey"
  or
Unknown security mode
  or
Unsupported response status code 401: Unauthorized
```

### Issue
Membership cannot be validated or membership page cannot be accessed.
Request to the NetLicensing is resulting in `401 Unauthorized Error`

![NetLicensing connection error](https://user-images.githubusercontent.com/1361258/31806138-3be5fb10-b566-11e7-87e4-89dd794f114f.png)

### Solution
Management of the membership plans in Laravel Boilerplate is done using [Labs64 NetLicensing](https://netlicensing.io).

Valid configuration of NetLicensing connection attributes is necessary in that case.

Please make sure, that the latest version of `.env.example` is copied as `.env` and following attributes are filled with the correct values:
```
# Labs64 NetLicensing
LABS64_NETLICENSING_USERNAME=demo
LABS64_NETLICENSING_PASSWORD=demo
# obtained via https://go.netlicensing.io/console/v2/content/vendor/apiaccess.xhtml
LABS64_NETLICENSING_APIKEY=15542083-93d6-46d8-9955-d74d50eb99a1
LABS64_NETLICENSING_SECURITY_MODE=APIKEY

# Demo product
LABS64_NETLICENSING_PRODUCT_NUMBER=LB-DEMO
# Demo product module
LABS64_NETLICENSING_PRODUCT_MODULE_NUMBER=LB-SUBSCRIPTION-PLAN
```

#### How to get NetLicensing API Key

Correct value for the `LABS64_NETLICENSING_APIKEY` can be obtained from NetLicensing [API Access](https://go.netlicensing.io/console/v2/content/vendor/apiaccess.xhtml) page.

![How to get NetLicensing API Key](https://user-images.githubusercontent.com/1361258/31813601-49cca032-b587-11e7-8f5f-98b0a93e0f31.png)