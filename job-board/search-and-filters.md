---
product: nemtly-jobs
section: job-board
audience: user
plugin_version: 1.6.0
---

# Job Board: Search, Filters and Layouts

_What this covers: what job seekers see on the job board, how search and filters work, and how to set the layout._

The job board is the page with the `[nemtly_jobs]` shortcode or the **Job Board** block. It shows published jobs, newest first.

<!-- screenshot: Job board with search bar, filter sidebar and job cards -->

## Search

The search bar has two fields:

- **Keywords**: matches job titles and descriptions.
- **Location**: matches the job's location.

Results update without reloading the page.

## Filters

The filter sidebar narrows results by:

- **Category**
- **Job Type** (for example Full-time or Contract)
- **Work Model**: On-site, Remote or Hybrid

On phones, the filters open in a drawer from the **Filters** button. **Clear all filters** resets everything when no jobs match.

There is no salary filter in the sidebar.

## Results

Each card shows the job title and, by default, the company logo and name, location, salary, posted date, tags and a save heart. You choose which of these appear in **Settings → Appearance → Visible fields**.

The board shows 10 jobs at a time, then a **Load More Jobs** button. Change the number in **Settings → General → Jobs Per Page**.

## List and grid layouts

Job seekers can switch between **List view** and **Grid view** with the toggle above the results. The starting layout comes from **Settings → General → Default Layout** (List by default).

## Linking to a search

The board reads search terms from the page URL, for example `yoursite.com/jobs-page/?keyword=designer&location=London`. The **Job Search Form** block uses this to send visitors from any page into filtered results.

## Shortcode options

| Attribute | Example | What it does |
|---|---|---|
| `layout` | `layout="grid"` | Start in `list` or `grid` |
| `category` | `category="engineering"` | Show only one category (use the category slug) |
| `per_page` | `per_page="20"` | Jobs before **Load More** |
| `sort` | `sort="salary"` | `date` (default) or `salary` |

For appearance attributes, see [Appearance](../display/appearance.md).

## Expired and filled jobs

Jobs that have expired or been filled drop off the board. Their pages stay online with a closed notice. See [Job Expiration](../jobs/job-expiration.md).

## Related

- [Single Job Page](single-job-page.md)
- [Saved Jobs](saved-jobs.md)
- [Shortcodes](../display/shortcodes.md)
