---
product: nemtly-jobs
section: display
audience: user
plugin_version: 1.6.0
---

# Shortcodes

_What this covers: every Nemtly Jobs shortcode, its options, and how to use them in any editor or page builder._

Shortcodes work in the block editor (in a **Shortcode** block), the Classic Editor, and page builders such as Elementor, Divi and Beaver Builder (in their shortcode or text module).

## All shortcodes

| Shortcode | What it shows |
|---|---|
| `[nemtly_jobs]` | The job board: search, filters and job list |
| `[nemtly_jobs_dashboard]` | The dashboard for the logged-in user: employer or candidate. Visitors see the login form |
| `[nemtly_jobs_submit_job]` | The job submission form, for employers |
| `[nemtly_jobs_auth]` | The login and registration form |
| `[nemtly_jobs_packages]` | The pricing table for job packages. See [Paid Job Posting](../monetization/paid-job-posting.md) |

Older dashboard shortcodes, `[nemtly_jobs_employer_dashboard]` and `[nemtly_jobs_candidate_dashboard]`, still work and show the same dashboard.

## Job board options

| Attribute | Values | Default |
|---|---|---|
| `layout` | `list`, `grid` | Your Appearance setting |
| `category` | A category slug | All categories |
| `per_page` | A number | 10 |
| `sort` | `date`, `salary` | `date` |
| `accent` | A hex color, e.g. `#2563EB` | Your brand color |
| `density` | `compact`, `comfortable`, `roomy` | Your Appearance setting |
| `width` | `narrow`, `default`, `wide` | Your Appearance setting |
| `radius` | `sharp`, `soft`, `rounded` | Your Appearance setting |
| `button` | `filled`, `outline` | Your Appearance setting |
| `fields` | Comma list of `logo`, `company`, `location`, `salary`, `posted_date`, `tags`, `bookmark` | Your Appearance setting |

Example: a grid of engineering jobs with no logos:

`[nemtly_jobs layout="grid" category="engineering" fields="company,location,salary"]`

## Login / register options

| Attribute | Values | Default |
|---|---|---|
| `default_tab` | `login`, `register` | `login` |
| `redirect` | A URL to send users to after logging in | Their dashboard |

A `?tab=register` or `?tab=login` in the page URL overrides `default_tab`.

## Related

- [Blocks](blocks.md)
- [Appearance](appearance.md)
- [Search, Filters and Layouts](../job-board/search-and-filters.md)
