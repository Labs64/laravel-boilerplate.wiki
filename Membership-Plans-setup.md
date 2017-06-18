To access the NetLicensing Management Console you will need a NetLicensing vendor account. If you do not have one already, [signup here](https://go.netlicensing.io/console/v2/content/register.xhtml).

After you've logged in to NetLicensing Management Console you'll need to create a _Product_, _Product Module_ and _License Template(-s)_.

## Create product

<img width="576" alt="laravel-boilerplate-nlic-01-product" src="https://user-images.githubusercontent.com/1361258/27259270-fd09d640-540e-11e7-8990-5a18aaa5e923.png">

## Create product module

<img width="473" alt="laravel-boilerplate-nlic-02-productmodule" src="https://user-images.githubusercontent.com/1361258/27259269-fd0957e2-540e-11e7-86de-7d8f7941d42b.png">

## Create license templates

<img width="495" alt="laravel-boilerplate-nlic-03-license-template" src="https://user-images.githubusercontent.com/1361258/27259268-fd094b94-540e-11e7-868e-6cb60fd5a918.png">

## Verify license templates

<img width="996" alt="laravel-boilerplate-nlic-04-license-templates" src="https://user-images.githubusercontent.com/1361258/27260148-b511ace4-5424-11e7-9b3a-37cd708e79fb.png">

## Configure NetLicensing properties

Open and edit `.env` file. Provide NetLicensing connection parameters (e.g. `Username`, `Password`, `APIKey`, `SecurityMode`) and created Product and Product Module identifiers.

```
# Labs64 NetLicensing
LABS64_NETLICENSING_USERNAME=demo
LABS64_NETLICENSING_PASSWORD=demo
LABS64_NETLICENSING_APIKEY=
LABS64_NETLICENSING_SECURITY_MODE=BASIC_AUTH
LABS64_NETLICENSING_PRODUCT_NUMBER=LB-DEMO
LABS64_NETLICENSING_PRODUCT_MODULE_NUMBER=LB-SUBSCRIPTION-PLAN
```