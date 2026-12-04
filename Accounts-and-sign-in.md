What users can do with their account, and the settings in `.env` that change it.

## Registration and confirmation

* `ENABLE_REGISTRATION=true` lets visitors create an account. Off, only administrators add users (with an invitation mail).
* New accounts confirm their email address before signing in (`confirm_email` in `config/auth.php`).
* Password reset is always on. It, and the confirmation mail, answer the same whether or not an address has an account.
* `REGISTRATION_CAPTCHA_STATUS=true` adds Google's invisible reCAPTCHA: [Invisible reCAPTCHA](Invisible-reCAPTCHA-configuration).
* `LEGAL_PAGES=true` publishes `/terms` and `/privacy` from `resources/markdown/legal` (replace the sample texts first). `LEGAL_ACCEPT_AT_REGISTRATION=true` adds a box to tick, and stores the time in `users.terms_accepted_at`.

## Social login

A provider's button appears once it has an ID and a secret in `.env`: `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`, and the same for `GOOGLE`, `FACEBOOK`, `LINKEDIN`, `BITBUCKET` and `TWITTER`. Register this callback address at the provider:

```
${APP_URL}/social/login/{provider}
```

* A social login joins an existing account by email address only for providers that verify addresses (`verified_email_providers` in `config/auth.php`). Add one there only if it guarantees that, or anyone could take over an account.
* A provider that sends no address gives the account a made-up one. No mail goes to it; the user confirms at the provider instead.
* Administrators can't sign in socially (`except_roles`).

## Two-factor authentication and passkeys

On their account page, users turn on two-factor authentication (an authenticator app, with recovery codes) and add passkeys (fingerprint, face or a security key).

* A user with two-factor authentication gives the code after every way of signing in, social login and confirmation links included.
* `REQUIRE_TWO_FACTOR_FOR_ADMINISTRATORS=true` lets only sessions with a second factor (or a passkey sign-in) into the admin area.
* Passkeys belong to the host of `APP_URL` and need HTTPS (or `localhost`). Set `PASSKEYS_RELYING_PARTY_ID` to share them across subdomains, and `PASSKEYS_USER_HANDLE_SECRET` before you ever rotate `APP_KEY`.

## The account page

Users change their name and password, link and unlink providers, manage two-factor authentication and passkeys, see and sign out their other devices, and delete their account (administrators can restore it under **Users › Deleted**).

* Changing the password signs out every other session.
* The device list needs `SESSION_DRIVER=database`.
* With `API_ENABLED=true`, users also create API tokens there: [API](API).
