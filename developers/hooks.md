---
product: nemtly-jobs
section: developers
audience: developer
plugin_version: 1.6.0
---

# Hooks Reference

Every action and filter Nemtly Jobs 1.6.0 fires, with its arguments and when it runs.

## Naming Conventions

- All hooks are prefixed `nemtly_job_` (jobs/applications/users/email) or `nemtly_company_` (companies).
- **Actions:** `nemtly_{noun}_{event}` — e.g. `nemtly_job_submitted`, `nemtly_company_approved`.
- **Filters:** `nemtly_job_{noun}_{descriptor}` — e.g. `nemtly_job_query_args`, `nemtly_job_salary_display`.
- Dynamic hooks use `{type}` suffix — e.g. `nemtly_job_email_subject_{type}`, `nemtly_job_rate_limit_{action}`.

Hooks are contracts. Once shipped in 1.0 they cannot be renamed or have their signatures changed without a deprecation cycle.

---

## Actions

### Job Lifecycle

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_created` | `( int $job_id, WP_Post $job )` | Any path inserts a `nemtly_job` post via `Jobs\Repository::create()` (frontend submission, admin authoring, programmatic). Generic lifecycle event — does not imply employer intent |
| `nemtly_job_submitted` | `( int $job_id, int $employer_id )` | Employer submits a job via the REST API. Not fired for admin/duplicate/programmatic creates |
| `nemtly_job_approved` | `( int $job_id )` | Admin approves a pending job, OR an employer submission auto-publishes because moderation is disabled |
| `nemtly_job_rejected` | `( int $job_id, string $note )` | Admin rejects a job; `$note` may be empty when rejected from the moderation column |
| `nemtly_job_filled` | `( int $job_id, int $employer_id )` | Employer marks a job as filled via REST status change |
| `nemtly_job_expired` | `( int $job_id )` | Cron transitions a job past its `_nemtly_date_expires` |
| `nemtly_job_status_changed` | `( int $job_id, string $new_status, string $old_status )` | Any status transition: new submission, REST update, or expiration |
| `nemtly_job_duplicated` | `( int $new_id, int $source_id )` | Admin duplicates a job from the jobs list/editor |
| `nemtly_job_view_recorded` | `( int $job_id )` | The view beacon (`POST /jobs/{id}/view`) counted a view, after the built-in exclusions and `nemtly_job_should_count_view`. Use it to write the same view to a history table without a second beacon |
| `nemtly_job_employer_analytics_panel` | `( int $employer_id )` | Render slot below the employer dashboard (`[nemtly_jobs_dashboard]`, employer view). Echo markup, for example charts. Nothing is output when no callback prints anything |

### Application Lifecycle

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_application_submitted` | `( int $app_id, array $data, int $job_id )` | Application row inserted by the REST endpoint |
| `nemtly_job_application_status_changed` | `( int $app_id, string $new_status, string $old_status )` | Employer changes an application's status (new → reviewed → shortlisted → rejected) |
| `nemtly_job_application_anonymized` | `( int $application_id, string $reason )` | An application's candidate details were wiped (name, email, cover letter, résumé). `$reason` is `'erasure'` when wiped through Tools → Erase Personal Data. Use it to remove copies your add-on holds |

### User & Company Lifecycle

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_user_registered` | `( int $user_id, string $role )` | New user completes registration via the REST endpoint |
| `nemtly_job_company_created` | `( int $company_id, int $owner_id )` | A `nemtly_company` post is auto-created during employer registration or first job submission |
| `nemtly_company_approved` | `( int $company_id )` | Admin approves a pending company |
| `nemtly_company_rejected` | `( int $company_id, string $note )` | Admin rejects a pending company |

### Resume Lifecycle

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_resume_uploaded` | `( int $user_id, string $relative_path )` | Candidate successfully uploads a resume; `$relative_path` is relative to `wp-content/uploads/nemtly-resumes/` |
| `nemtly_job_resume_deleted` | `( int $user_id )` | Candidate removes their stored resume |

### Candidate Profile Slot

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_candidate_profile_actions` | `( int $user_id )` | Render slot below the résumé field in the candidate dashboard. Echo markup; it is captured and shown on the Résumé tab. Prints nothing by default, so layout is unchanged. Runs only when the candidate dashboard renders, including on shortcode and legacy block pages, never on other pages or the employer dashboard. Escape your own output as usual; markup reaches the tab unchanged. |

### Email Lifecycle

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_before_send_email` | `( string $type, string $recipient, array $args )` | Just before `wp_mail()` is called for any plugin email |
| `nemtly_job_after_send_email` | `( string $type, string $recipient, bool $success )` | Just after `wp_mail()` returns |

Theme overrides of `emails/job-alert.php` should keep the unsubscribe link: `\NemtlyJobs\Email\Alert_Unsubscribe::page_url( $alert )`.

### Consent

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_consent_recorded` | `( string $form, int $object_id, bool $given )` | An application or alert stored its consent state (`$form` is `'application'` or `'alert'`), or an alert was unsubscribed by email (`'alert'`, the alert ID, `false`). Use it to keep a consent log. |

### Reminders

| Filter | Signature | Purpose |
|--------|-----------|---------|
| `nemtly_job_unreviewed_reminder_recipients` | `( string[] $emails, int $employer_id, int[] $job_ids )` | Change who receives an employer's daily digest of unreviewed applications (default: the job author). Add an HR inbox, or replace the list |

### Monetization

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_package_purchased` | `( int $user_id, int $package_id, object $order )` | An order is confirmed paid (offline Mark-as-paid or Stripe webhook) |
| `nemtly_job_credits_changed` | `( int $user_id, int $new_balance, int $delta )` | An employer's post-credit balance changes |
| `nemtly_jobs_before_packages` | `( array[] $packages )` | Just before the `[nemtly_jobs_packages]` pricing grid renders |
| `nemtly_jobs_after_packages` | `( array[] $packages )` | Just after the `[nemtly_jobs_packages]` pricing grid renders |

### WP Job Manager Import

| Hook | Signature | Fires When |
|------|-----------|------------|
| `nemtly_job_wpjm_imported` | `( int $job_id, int $wpjm_post_id )` | A WP Job Manager job has been imported as a Nemtly job. Imported jobs never fire `nemtly_job_submitted` or `nemtly_job_approved`. Use it to copy add-on data (e.g. WPJM Applications). |

---

## Filters

### Data & Query

| Filter | Signature | Purpose |
|--------|-----------|---------|
| `nemtly_job_query_args` | `( array $args, string $context )` | Modify `WP_Query`/`get_posts` args before listing/alerts queries run. `$context` is `'api'` (REST search), `'alert'` (alert digest) or `'block'` (Job List block) |
| `nemtly_job_search_results` | `( array $response_data, array $args )` | Filter the REST search response payload (the full envelope including `jobs`, `total`, etc.) before it's cached and returned |
| `nemtly_job_schema` | `( array $schema, int $job_id )` | Modify the JobPosting JSON-LD schema before it is emitted in the page head |
| `nemtly_job_application_access` | `( bool $allowed, int $job_id, int $user_id, string $context )` | Grant or deny access to a job's applications. Default is admins (`manage_nemtly_jobs`) and the job's author. `$context` is `'list'` (applicant list), `'manage'` (status change) or `'resume'` (résumé access; the applying candidate's own access is checked before this filter and can't be revoked by it). Use `nemj_user_can_access_job_applications( $job_id, $user_id, $context )` to run the check yourself |
| `nemtly_job_personal_data_export` | `( array $items, string $email, int $page )` | Filter the items in the Applications personal-data export (Tools → Export Personal Data) so an add-on can include its own per-application data. `$page` is core's 1-based exporter page (100 rows each) |

### WP Job Manager Import

| Filter | Signature | Purpose |
|--------|-----------|---------|
| `nemtly_job_wpjm_import_job` | `( array\|false $job_data, object $wpjm_post, array $wpjm_meta )` | Adjust the mapped job before it is written, e.g. to map custom fields added through `job_manager_job_listing_data_fields`. `$job_data` has `post` (`wp_insert_post` args) and `meta` (meta key => value). Return `false` to skip the job. |

### Display

| Filter | Signature | Purpose |
|--------|-----------|---------|
| `nemtly_job_salary_display` | `( string $formatted, mixed $min, mixed $max, string $currency, string $period )` | Override how a salary range is rendered (currency placement, locale, etc.). Called from job cards and the single job meta block |
| `nemtly_job_locate_template` | `( string $template_path, string $template_name, string $base_path )` | Override the resolved path for a template lookup, fired both when the theme override and the plugin default are returned. Lets companion plugins inject templates |

### Configuration & Limits

| Filter | Signature | Purpose |
|--------|-----------|---------|
| `nemtly_job_resume_max_size` | `( int $megabytes )` | Override the resume upload size limit (default from `resume_max_size_mb` setting) |
| `nemtly_job_resume_allowed_types` | `( string[] $extensions )` | Add or remove accepted resume file types. Types a server or browser could run (`php`, `exe`, `html`, `svg` and similar) are removed after this filter and can't be allowed. |
| `nemtly_job_rate_limit_register` | `( int $attempts_per_hour )` | Override the rate limit on registration attempts per IP |
| `nemtly_job_registration_allowed` | `( bool $allowed, string $role )` | Global gate on the plugin's own signup flow. Defaults to `true` — WordPress core ships `users_can_register` as `0`, so deferring to it by default would close signup on nearly every site. Return `(bool) get_option( 'users_can_register' )` to hand the decision back to core. |
| `nemtly_job_rate_limit_apply` | `( int $attempts_per_hour )` | Override the rate limit on application submissions per IP |
| `nemtly_job_rate_limit_{action}` | `( int $attempts_per_hour )` | Generic per-action override used by `Jobs_Controller::check_rate_limit()`. Currently `$action` is `create_job` (10/hour) or `view` (120/hour per IP hash). |
| `nemtly_job_should_count_view` | `( bool $count, int $job_id, WP_REST_Request $request )` | Decide whether a job view is counted, after the built-in exclusions (author, editors, admins, bots). Exclude extra traffic (office IP range, QA user agent) or return `false` to turn counting off |
| `nemtly_job_view_bot_pattern` | `( string $pattern )` | Override the case-insensitive, pipe-separated user-agent keywords treated as bots (default `bot\|crawl\|spider\|slurp\|preview\|monitor\|headless`) |
| `nemtly_job_increment_frequency_options` | `( array $options )` | Modify the list of allowed values for a job's salary increment frequency (`hourly`, `monthly`, etc.) |

### RSS Feed

| Filter | Signature | Purpose |
|--------|-----------|---------|
| `nemtly_job_rss_item_limit` | `( int $limit )` | Number of jobs in `/feed/jobs/` (default 50) |
| `nemtly_job_rss_query_args` | `( array $query_args )` | Modify the `WP_Query` args for the jobs feed |

### Email

| Filter | Signature | Purpose |
|--------|-----------|---------|
| `nemtly_job_email_subject_{type}` | `( string $subject_pattern, array $args )` | Customize the subject line for a specific email type (e.g. `nemtly_job_email_subject_application-received`). `$subject_pattern` still contains `{job_title}` etc. tokens — interpolation runs after the filter |
| `nemtly_job_email_content_{type}` | `( string $body_html, array $args )` | Customize the fully-rendered email body (already wrapped in `base-wrapper.php`) for a specific type |

### Appearance

| Filter | Signature | Purpose |
|--------|-----------|---------|
| `nemtly_job_appearance_presets` | `( array $presets )` | Register or replace curated preset cards. Each preset has this shape: `[ 'id', 'name', 'primary_color', 'layout', 'density', 'radius', 'button_style', 'description' ]` |
| `nemtly_job_appearance_defaults` | `( array $defaults )` | Override the default values for every Appearance settings key (e.g. force a network-wide brand color on multisite). Fired on read when defaults are computed |
| `nemtly_job_dynamic_css` | `( string $css, array $settings )` | Modify the generated CSS string (the Appearance-settings layer targeting `.nemj-wrapper.nemj-wrapper`) before it is cached in the transient and emitted via `wp_add_inline_style()` |
| `nemtly_job_card_color_tokens` | `( array $tokens )` | Add or remove per-element job card color pickers (and their emitted `--nemj-color-card-*` variables). Each token is `[ 'key', 'var', 'default', 'group', 'label', 'hint' ]`. Read by both the PHP generator and the admin Live Preview |
| `nemtly_jobs_packages_shortcode` | `( string $output, array $atts, array $packages )` | Filter the rendered `[nemtly_jobs_packages]` pricing table |
| `nemtly_job_pricing_plans` | `( array $packages )` | Plans shown in the pricing grid (shortcode and Packages block). Items may add `price_suffix` (string) and `features` (string[]). Display-only: does not affect the submission package picker |
| `nemtly_job_checkout_session_args` | `( array $args, int $order_id, array $package )` | Adjust the Stripe Checkout Session create arguments before the session is minted |

### Dynamic Hook Value Reference

These hooks use a `{type}` or `{action}` suffix interpolated at fire-time. The canonical value lists:

- `nemtly_job_email_subject_{type}` / `nemtly_job_email_content_{type}` — `{type}` is one of: `application-received`, `application-confirmation`, `job-approved`, `job-rejected`, `job-expired`, `job-expiring`, `application-shortlisted`, `application-rejected`, `job-alert`, `application-unreviewed`, `job-under-review`.
- `nemtly_job_rate_limit_{action}` — `{action}` is currently `create_job` (10/hour) or `view` (120/hour). The list grows as new rate-limited actions are added.
- `nemtly_job_query_args` `$context` parameter — one of `'api'` (REST search), `'alert'` (alert digest) or `'block'` (Job List block).
