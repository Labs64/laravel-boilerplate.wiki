Who may do what in the admin area, how to hand part of it to other people, and the rules that keep that safe.

## Administrators and roles

The `administrator` role may do everything, and its permissions can't be changed. Every other role has the permissions ticked for it under **Permissions** in the admin area. A new user gets the role in `auth.users.default_role` (`authenticated`).

`administrator` and `authenticated` are protected: the code looks them up by name, so they can't be renamed or deleted. Add as many other roles as you like under **Roles**.

To make someone an administrator from the command line:

```bash
php artisan app:make-admin you@example.com
```

## Areas: what users see

Every signed-in user works in the same application: a sidebar with a *Workspace* of areas, and a home page with a card for each area, their plan and the security of their account. Administrators land on the dashboard instead. Every role with an administration permission sees the *Administration* groups too, with only the screens its permissions open.

An area is a page that asks for a permission. A user sees it, in the sidebar and on Home, only when one of their roles has that permission, so you decide who sees what under **Permissions**, where the areas come first.

**Announcements** is the example: administrators write them under *Administration › Announcements* (`announcements.manage`), and roles with `announcements.view` read them. A new installation gives `announcements.view` to the default role.

To add an area, such as reports:

1. Add `reports.view` to `list` and to `areas` in `config/permissions.php`, with its description in `lang/en.json`.
2. Give the route the permission: `Route::get('reports', ReportController::class)->middleware(['auth', 'can:reports.view'])->name('reports');`
3. Add it to the `workspace` group in `config/menu.php`, with a `description` for its card on Home: `['label' => '...', 'route' => 'reports', 'icon' => 'logs', 'can' => 'reports.view', 'description' => '...']`.
4. Tick it for the roles that may use it.

## The permissions

They are listed in `config/permissions.php`:

| Permission | Lets a role |
| --- | --- |
| `announcements.view` | read the announcements (an area) |
| `announcements.manage` | write announcements in the admin area |
| `admin.access` | see the admin dashboard |
| `users.manage` | list, invite, edit, delete and restore users |
| `roles.manage` | manage roles and tick their permissions |
| `membership.manage` | see the licence of each user and check it again |
| `logs.view` | open the log viewer |
| `activity.view` | read the activity log |

Any administration permission lets a role into the admin area, where it sees only the screens its permissions open; tick `admin.access` too if it should see the dashboard. For example, a role with only `announcements.manage` lets editors write announcements, and nothing else; a support team with `users.manage` can help users, but can't change roles or read the logs.

## Delegating safely

Handing out part of the admin area must not become a way to get all of it. So, for everyone but administrators:

* **Nobody grants what they don't have.** Under **Permissions**, a role manager can tick or untick only the permissions they hold themselves. The others are shown greyed out and keep their value, on every role, their own included.
* **Nobody touches a stronger account.** A user manager can't edit, delete or restore an account that has a permission they lack, and only administrators touch administrators.
* **Nobody promotes themselves.** A user manager can't change their own roles, and hands out only roles whose permissions they have. The `administrator` role is never among them.

Each of these rules has a test in `tests/Feature/PermissionsTest.php`.

## A second factor for the admin area

With `REQUIRE_TWO_FACTOR_FOR_ADMINISTRATORS=true`, everyone with an administration permission enters the admin area only with two-factor authentication turned on, or in a session they signed in to with a passkey. Without it, they are sent to their account page to set it up. API tokens with admin abilities follow the same rule.

## Add a permission of your own

`php artisan app:make-feature` adds one for every screen it generates. By hand:

1. Add it to `config/permissions.php`, and its description to `lang/en.json`.
2. Ask for it: `can:products.manage` on a route, `'can' => 'products.manage'` on a menu entry in `config/menu.php`, `@can('products.manage')` in Blade, or `$user->hasPermission('products.manage')` in code.

Admin routes go in the `admin` middleware group *and* ask for their permission. Without it, any role with any administration permission could open the screen; `tests/Unit/ConventionsTest.php` fails when a screen forgets it.

## Sign in as a user

Administrators can open the session of a user from the users list (the eye-and-check button), to see the application as they see it.

* It never works for another administrator, or for a user who may not sign in.
* The session is read-only: forms that change something are refused, and so is linking a social account, which would otherwise let the administrator sign in as the user later.
* A banner shows whose session it is, with **Return to my account**.
* Starting and stopping are recorded in the activity log, with the administrator as the one who did it.

## Activity log

Changes to users, roles and their permissions, API tokens, and licence checks by administrators are recorded with who made them: **Activity** in the admin area, for roles with `activity.view`. Entries are deleted after `ACTIVITYLOG_RETENTION_DAYS` days (365) by `activitylog:clean`, which the scheduler runs daily: run `php artisan schedule:work`, or a cron job with `schedule:run`.

Record your own events with:

```php
App\Support\Audit::log('products.priced', $product, ['old' => $old, 'new' => $new]);
```

and add a text for `products.priced` under `views.admin.activity.events` in `lang/en.json`. Never put a password or a token in the properties.
