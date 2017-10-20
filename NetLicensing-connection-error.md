### Issue
Membership cannot be validated or membership page cannot be accessed.
Request to the NetLicensing is resulting in `401 Unauthorized Error`

![NetLicensing connection error](https://user-images.githubusercontent.com/1361258/31806138-3be5fb10-b566-11e7-87e4-89dd794f114f.png)

### Solution
Management of the membership plans in Laravel Boilerplate is done using Labs64 NetLicensing.

Valid configuration of NetLicensing connection attributes is necessary in that case.

Please make sure, that latest version of `.env.example` is copied as `.env` and following attributes are filled with the correct values:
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