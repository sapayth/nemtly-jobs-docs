---
product: nemtly-jobs
section: display
audience: user
plugin_version: 1.6.0
---

# Blocks

_What this covers: the Nemtly Jobs blocks for the block editor and Site Editor, and what each one does._

All blocks work in the post editor and in the Site Editor, so you can put them in pages, templates and template parts. Search for them by name in the block inserter.

<!-- screenshot: Block inserter showing the Nemtly Jobs blocks -->

## Page blocks

These match the main shortcodes.

| Block | What it shows | Settings |
|---|---|---|
| **Job Board** | Searchable, filterable job board | Layout, category, jobs per page, sort |
| **Submit Job** | The job submission form | None |
| **Login / Register** | Login and registration with role selection | Default tab, redirect after login |
| **Pricing Packages** | Job package pricing cards. Hidden from visitors while paid posting is off | Columns, show description, highlighted package and label, button text and URL |

The dashboard has no block. Use the `[nemtly_jobs_dashboard]` shortcode.

## Content blocks

Use these to build home pages, landing pages and templates.

| Block | What it shows | Settings |
|---|---|---|
| **Job List** | A fixed list of jobs: featured, latest, or one category | Number of jobs, category, job type, featured only, order, layout, density, heading level, and **inherit query** to show the jobs of the category or job type page it's on |
| **Job Categories** | Job categories or job types with open job counts, each linking to its archive | Categories or job types, number to show, order, show counts, hide empty |
| **Companies** | Companies with their open positions: featured employers or a full directory | Number, order, only companies that are hiring, show open jobs, heading level |
| **Job Search Form** | Keyword and location search that opens the job board with results. Works without JavaScript | Show location field, button text |

The Job List, Job Categories and Companies blocks are rendered on the server, so search engines see their content.

## Category and job type pages

On block themes, category and job type archive pages (such as `yoursite.com/job-category/engineering/`) get a default template built from these blocks. Customize it in **Appearance → Editor → Templates**.

## Related

- [Shortcodes](shortcodes.md)
- [Appearance](appearance.md)
