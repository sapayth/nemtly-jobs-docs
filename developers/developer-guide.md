---
product: nemtly-jobs
section: developers
audience: developer
plugin_version: 1.6.0
---

# Developer Guide

_What this covers: the REST API, template overrides, server configuration, and common integration patterns for developers extending Nemtly Jobs._

For every action and filter, see the [Hooks Reference](hooks.md).

## REST API

All endpoints live under `/wp-json/nemtly-jobs/v1/`. Requests from the logged-in front end use the standard WordPress REST nonce (`X-WP-Nonce`). For server-to-server calls, use WordPress application passwords.

| Base | Purpose |
|---|---|
| `/jobs` | Search and read jobs; employers create, update and delete their own. Includes `/jobs/{id}/view` (view beacon) and `/jobs/{id}/checkout` (Stripe payment) |
| `/applications` | Submit applications; employers list a job's applications (`/applications/job/{job_id}`) and change status |
| `/resume` | Résumé upload (`/resume/upload`) and permissioned download (`/resume/{application_id}`) |
| `/auth` | Front-end login and registration |
| `/users` | The current user (`/users/me`), profile and saved jobs (`/users/me/bookmarks`) |
| `/companies` | Public company profiles, the owner's edits, and admin approve and reject |
| `/alerts` | Create, list, pause and delete job alerts; one-click unsubscribe |
| `/orders` | Package orders: the employer's own (`/orders/me`) and admin **Mark as paid** |
| `/stripe/webhook` | Stripe webhook receiver |
| `/settings` | Admin-only settings, page creation and setup wizard completion |
| `/import/wpjm` | WP Job Manager import scan, batches and summary (admin only) |

Every route checks permissions and sanitizes its arguments. Write routes are rate-limited per IP. Adjust the limits with the `nemtly_job_rate_limit_*` filters.

## Template overrides

Copy a template into a `nemtly-jobs/` folder in your theme to override it, the same pattern WooCommerce uses.

Lookup order:

1. `child-theme/nemtly-jobs/{template}.php`
2. `parent-theme/nemtly-jobs/{template}.php`
3. The plugin's own `templates/{template}.php`

The `nemtly_job_locate_template` filter lets a companion plugin supply its own paths.

Templates you can override:

```
single-job/
  content.php               Single job wrapper
  meta.php                  Location, work model, type, salary and deadline
  company.php               Company box
  description.php           Description, required skills and benefits
  application-form.php      Apply form mount point
  application-external.php  External apply button
  closed-notice.php         Notice on filled and expired jobs
  share-buttons.php         Share buttons

archive-job/
  content.php  filters.php  job-card-list.php  job-card-grid.php
  pagination.php  no-results.php

company/
  content.php  header.php  about.php  open-positions.php  company-card.php

categories/
  categories.php            Job Categories block output

packages/
  packages.php              Pricing table

emails/
  base-wrapper.php          Shared HTML layout
  application-received.php  application-confirmation.php
  application-shortlisted.php  application-rejected.php
  application-unreviewed.php  job-under-review.php
  job-approved.php  job-rejected.php  job-expiring.php
  job-expired.php  job-alert.php

rss-jobs.php                Jobs feed
```

An overridden `emails/job-alert.php` must keep the unsubscribe link: `\NemtlyJobs\Email\Alert_Unsubscribe::page_url( $alert )`.

Dashboards, the login and register form, the job submission form and the apply form are React apps. They mount from the shortcode or block container and have no PHP template.

## Server configuration

### nginx: protect the résumé folder

Résumés are stored in `wp-content/uploads/nemtly-resumes/`. The plugin's `.htaccess` protects it on Apache. On nginx, add:

```nginx
location ^~ /wp-content/uploads/nemtly-resumes/ {
    deny all;
    return 403;
}
```

The download endpoint always checks permissions. This rule also blocks direct file requests at the web server.

### IIS

IIS ignores `.htaccess`. Add a deny rule to `web.config`:

```xml
<rule name="Block Nemtly Resumes" stopProcessing="true">
  <match url="^wp-content/uploads/nemtly-resumes/.*$" />
  <action type="CustomResponse" statusCode="403" />
</rule>
```

### Upload limits

The résumé size limit is the smallest of PHP's `upload_max_filesize` and `post_max_size`, the **Maximum file size (MB)** setting (default 5), and the `nemtly_job_resume_max_size` filter. Shared hosts often default PHP to 2 MB.

## Integration patterns

### Send applications to a CRM

```php
add_action( 'nemtly_job_application_submitted', function ( $application_id, $data, $job_id ) {
    wp_remote_post( 'https://crm.example.com/webhook/applications', [
        'body'    => wp_json_encode( [
            'application_id' => $application_id,
            'job_id'         => $job_id,
            'candidate'      => $data,
        ] ),
        'headers' => [ 'Content-Type' => 'application/json' ],
        'timeout' => 5,
    ] );
}, 10, 3 );
```

### Replace one email's body

```php
add_filter( 'nemtly_job_email_content_application-received', function ( $body_html, $args ) {
    ob_start();
    include plugin_dir_path( __FILE__ ) . 'templates/branded-application-email.php';
    return ob_get_clean();
}, 10, 2 );
```

### Add data to Google Jobs markup

```php
add_filter( 'nemtly_job_schema', function ( $schema, $job_id ) {
    $schema['industry'] = 'Healthcare';
    return $schema;
}, 10, 2 );
```

### Skip internal traffic in view counts

```php
add_filter( 'nemtly_job_should_count_view', function ( $count, $job_id, $request ) {
    $ip = $_SERVER['REMOTE_ADDR'] ?? '';
    return str_starts_with( $ip, '203.0.113.' ) ? false : $count;
}, 10, 3 );
```

## Related

- [Hooks Reference](hooks.md)
- [Shortcodes](../display/shortcodes.md)
