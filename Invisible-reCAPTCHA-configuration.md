The registration form can use Google's invisible reCAPTCHA. It is off by default.

## Get the keys

Register a key for your domain in the [reCAPTCHA admin console](https://www.google.com/recaptcha/admin). Choose reCAPTCHA **v2**, type **Invisible**. For local development, add `localhost` to the allowed domains.

Google is moving reCAPTCHA key management to Google Cloud. See [Migrate from reCAPTCHA Classic](https://docs.cloud.google.com/recaptcha/docs/migrate-recaptcha).

## Configure

Set these in `.env`:

```dotenv
REGISTRATION_CAPTCHA_STATUS=true
INVISIBLE_RECAPTCHA_SITEKEY=your-site-key
INVISIBLE_RECAPTCHA_SECRETKEY=your-secret-key
INVISIBLE_RECAPTCHA_BADGEHIDE=false
```

If you cached the configuration, run `php artisan config:cache` again.

`INVISIBLE_RECAPTCHA_BADGEHIDE=true` hides the badge. Google then requires you to show its [reCAPTCHA notice](https://developers.google.com/recaptcha/docs/faq) on the form instead.

## How it works

* The register button comes from the `x-recaptcha` Blade component (`resources/views/components/recaptcha.blade.php`).
* The server checks the response with the `App\Rules\Recaptcha` rule. If Google can't be reached, the check fails.

To protect another form, use the component as its submit button and pass the form's `id`. The view must use a layout that includes `@stack('head')`, such as `layouts.app`:

```blade
<form id="contact-form" method="POST" action="...">
    @csrf
    {{-- fields --}}
    <x-recaptcha form="contact-form" class="btn btn-primary">Send</x-recaptcha>
</form>
```

Then add the rule where you validate that form:

```php
'g-recaptcha-response' => ['required', new \App\Rules\Recaptcha],
```
