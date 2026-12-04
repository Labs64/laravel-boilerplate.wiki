After signing in, users land on **Home**; administrators land on the dashboard.

## Home

Home shows a user:

* **Their areas**: the parts of the application their role opens
* **Account setup**: confirmed address, two-factor authentication and passkeys, with a button for each step left; once all are done, a short security summary
* **Their plan**, when licensing is on
* **The latest announcements**
* For anyone who may enter the admin area: what needs attention (unconfirmed or inactive users, administrators without two-factor) and quick links

## Areas

Each item under **Workspace** in the sidebar is an area. A user sees an area, in the sidebar and on Home, only when their role has its permission. Its route asks for the same permission, so hiding the link is never the only protection.

**Announcements** is the example: the default role reads them, and roles with `announcements.manage` write them with the **Manage announcements** button on that page.

## Add an area

Say you add reports.

1. Give the route a permission:

   ```php
   Route::get('/reports', ReportController::class)->middleware('can:reports.view')->name('reports');
   ```

2. In `config/permissions.php`, add the permission to `list` (with its text in `lang/en.json`) and to `areas`. Optionally put it in a group under `groups`; otherwise the role page lists it under "Other".
3. Add the item to the `workspace` group in `config/menu.php`, with the same permission.
4. Tick the permission for the roles that should see it, on each role's page under **Roles**.

`AnnouncementsController` and `resources/views/announcements.blade.php` are the example to copy. To make an area also need a paid plan, see [NetLicensing Setup](NetLicensing-Setup).
