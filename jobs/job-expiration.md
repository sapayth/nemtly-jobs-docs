---
product: nemtly-jobs
section: jobs
audience: user
plugin_version: 1.6.0
---

# Job Expiration

_What this covers: when jobs expire, the warning email, and what happens to an expired job._

## When a job expires

A job expires on its expiry date. The date is set like this:

- **Paid jobs:** the package's listing duration, counted from when payment is confirmed.
- **Other jobs:** the **Application Deadline** the employer entered, or, if they left it blank, the site's **Default Job Duration** (30 days unless changed in **Settings → General**).

A package duration of 0 means the job never expires. Admins can set or change any job's **Expiration Date** in the wp-admin job editor.

## How expiry runs

WordPress checks for expired jobs in the background, **Twice Daily** by default. Change this in **Settings → Advanced → Expiration check frequency** (Hourly, Twice Daily or Daily). WordPress background tasks run when your site gets visits, so a quiet site may close jobs a little late.

## Warning email

Employers get a "job expiring soon" email **7 days** before a job expires. Change the number in **Settings → Advanced → Days before expiry to notify**, or set it to 0 to turn the warning off. If the job is extended, the warning is sent again before the new date.

When a job expires, the employer gets a "job expired" email.

## What happens to an expired job

- It moves to the **Expired** tab in the employer dashboard and in **Nemtly Jobs → Jobs**.
- It's removed from the job board, the jobs feed and search engines.
- Its page stays online with **This job has expired** and no apply form.

## Running an expired job again

Employers can't reopen an expired job themselves. To run it again, post it as a new job. Admins can copy it with **Duplicate** in **Nemtly Jobs → Jobs**, which creates a new draft with the same details.

## Related

- [Single Job Page](../job-board/single-job-page.md)
- [Email Notifications](../alerts-and-emails/email-notifications.md)
