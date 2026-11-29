---
product: nemtly-jobs
section: import
audience: user
plugin_version: 1.6.0
---

# Import from WP Job Manager

_What this covers: moving jobs, companies, job types and categories from WP Job Manager into Nemtly Jobs._

The importer copies your WP Job Manager data into Nemtly Jobs. It only reads your WP Job Manager data and never changes it. It works even if WP Job Manager is deactivated.

## Before you start

- Back up your site.
- Install and activate Nemtly Jobs. You can skip the setup wizard's sample jobs.

## Running the import

1. Go to **Tools → Import** and click **WP Job Manager (Nemtly Jobs)**.
2. The importer scans your site and shows **What will be imported**: jobs, companies to create, job types, job categories, jobs already imported, and employers who will get the **Job Employer** role.
3. Click **Start import**.

<!-- screenshot: Import scan summary with the Start import button -->

You can **Stop** at any time. Nothing is left half-written. **Resume** carries on, or close the page and run the import again later.

## What gets imported

| WP Job Manager | Becomes in Nemtly Jobs |
|---|---|
| Published jobs | Published jobs |
| Expired jobs | Expired jobs |
| Pending review jobs | Pending jobs |
| Preview and awaiting-payment jobs | Drafts |
| Company details on each job | Companies, shared by jobs with the same company |
| Job types and job categories | Job types and categories |
| Job authors | Employers, with the **Job Employer** role added |

No emails are sent to employers or job alert subscribers during the import.

## The summary

When it finishes, the summary shows jobs imported, jobs skipped because they were already imported, failures with the reason for each, companies created or reused, job types and categories created, and any salaries that couldn't be read. **View last summary** reopens it later.

Salary notes:

- Salaries that couldn't be read are left empty. Add them by hand.
- Daily salaries are given your default pay period, because Nemtly Jobs has no daily period. Check those jobs.

## Running it again

The import can be run any number of times. Jobs that were already imported are skipped, so only new ones are added.

## From the command line

With WP-CLI:

| Command | What it does |
|---|---|
| `wp nemtly-jobs import wpjm` | Runs the import |
| `wp nemtly-jobs import wpjm --dry-run` | Shows what would be imported, without writing anything |
| `wp nemtly-jobs import wpjm --batch=100` | Sets how many items are processed per batch |

## Related

- [Managing Jobs in wp-admin](../jobs/admin-jobs.md)
- [Company Profiles](../accounts/company-profiles.md)
