---
product: nemtly-jobs
section: job-board
audience: user
plugin_version: 1.6.0
---

# Google Jobs

_What this covers: how Nemtly Jobs adds Google Jobs data to your job pages, what you must set, and how to check it._

Google can show job listings directly in its search results. To do that, it reads structured data (JobPosting JSON-LD) on each job page. Nemtly Jobs adds this data to every published job automatically. There is nothing to install.

## The one setting you need

Set **Settings → General → Default Country**. Google needs a country for every job, so **job pages have no Google Jobs data until this is set**. The setup wizard asks for it, and admin pages show a warning until it's filled in.

## What is included

The data is built from the job's own fields:

| Google field | Comes from |
|---|---|
| Title, description, date posted | The job |
| Valid through | The job's expiry date |
| Hiring organization | The company name, website and logo |
| Location | The job's location and your default country |
| Remote jobs | Marked as remote, limited to your default country |
| Employment type | The job type |
| Salary | The salary range, only when the employer chose to display it |

Only published jobs get the data. Closed jobs don't.

## Checking a job

1. Open a published job page.
2. Paste its URL into Google's **Rich Results Test**.
3. Look for a valid **Job posting** result.

Google decides whether and when to show a job. Valid data makes a job eligible, but doesn't guarantee it appears.

## Tips

- Fill in the salary and choose to display it, so Google can show the pay range. Some regions require pay in job ads. See [Salary and Pay Transparency](../jobs/salary-and-pay-transparency.md).
- Don't change the job slug in **Settings → Advanced** after jobs are indexed, or their URLs change.

## Related

- [Single Job Page](single-job-page.md)
- [Settings Reference](../getting-started/settings-reference.md)
