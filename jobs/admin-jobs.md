---
product: nemtly-jobs
section: jobs
audience: user
plugin_version: 1.6.0
---

# Managing Jobs in wp-admin

_What this covers: the admin Jobs screen, the job editor, featured jobs, and categories, job types and skills._

## The Jobs screen

**Nemtly Jobs → Jobs** lists every job. Tabs filter by **All**, **Pending**, **Active**, **Expired**, **Filled**, **Draft** and **Trash**. Use **Search jobs…** to find one.

Each row shows the status, expiry date, posted date and views, with these actions:

| Action | What it does |
|---|---|
| Edit | Opens the job editor |
| Preview | Shows the job as candidates will see it |
| Duplicate | Copies the job into a new draft |
| Approve / Reject | For pending jobs. See [Job Moderation](moderation.md) |
| Trash, Restore, Delete Permanently | Move to trash, bring back as a draft, or delete for good |

<!-- screenshot: Nemtly Jobs → Jobs screen with status tabs -->

## The job editor

Click **Add New Job**, or **Edit** on any job.

| Section | Fields |
|---|---|
| Job title | At the top |
| Job Description | Formatted text |
| Details | Job Type, Category, Work Model, Location, Vacancies, Education, Experience |
| Salary | Currency, Pay Period, Min Salary, Max Salary, and **Display salary publicly** |
| Application Method | **Via Email** with an email address, or **External URL** |
| Company | Assign an existing company, or **Create company** |
| Required Skills | Type a skill and press Enter or a comma |
| Benefits | For example health insurance or paid time off |
| Expiration | The date the job expires |

Use **Save Draft**, **Publish** or **Update** in the header.

Education choices: Not required, High School, Associate's Degree, Bachelor's Degree, Master's Degree, Doctorate. Experience choices: Not specified, Entry Level, 1–2 years, 3–5 years, 5–10 years, 10+ years.

## Featured jobs

Click **Mark as featured** in the editor header to feature a job. Only admins can feature jobs. Show featured jobs anywhere with the **Job List** block set to featured only. See [Blocks](../display/blocks.md).

## Categories, job types and skills

- **Categories** and **job types** are created right in the job editor with **Create category** and **Create job type**.
- **Skills** have their own screen at **Nemtly Jobs → Skills**, and can also be typed in the editor.

Each category and job type has its own archive page, for example `yoursite.com/job-category/engineering/`. Block themes get a ready-made template for these pages.

## Related

- [Job Moderation](moderation.md)
- [Job Expiration](job-expiration.md)
- [Posting a Job](post-a-job.md)
