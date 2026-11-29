---
product: nemtly-jobs
section: jobs
audience: user
plugin_version: 1.6.0
---

# Salary and Pay Transparency

_What this covers: how salary ranges work, how to require them, and how they appear on job pages._

Many regions now require job ads to show a pay range. Nemtly Jobs can require one on every job.

## Requiring a salary

**Settings → Submission → Require salary information** is on by default. Employers must then enter a minimum and maximum salary.

When it's off, employers can tick **Prefer not to disclose** and leave the salary out.

## Salary fields

| Field | Notes |
|---|---|
| Currency | Defaults to the site's **Default Currency** |
| Min Salary | |
| Max Salary | Must be equal to or greater than the minimum |
| Period | Yearly, Monthly, Weekly or Hourly |

The job form checks these rules before the job can be previewed.

## Where the salary appears

- On the job page, under job details
- On job cards, when **Salary** is turned on in **Settings → Appearance → Visible fields**
- In Google Jobs data, when the salary is set to display. See [Google Jobs](../job-board/google-jobs.md)

Admins editing a job in wp-admin can turn off **Display salary publicly** to hide a salary that's on record.

## Sorting by salary

The job board can sort by salary with the shortcode `[nemtly_jobs sort="salary"]` or the Job Board block's sort setting.

## For developers

The `nemtly_job_salary_display` filter changes how a salary range is shown on job cards and job pages. See [Hooks](../developers/hooks.md).

## Related

- [Posting a Job](post-a-job.md)
- [Settings Reference](../getting-started/settings-reference.md)
