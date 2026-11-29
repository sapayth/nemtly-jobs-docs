---
product: nemtly-jobs
section: alerts-and-emails
audience: user
plugin_version: 1.6.0
---

# Job Alerts

_What this covers: how job seekers get emails about new jobs that match a search, and how admins control alert frequency._

## Creating an alert

Job seekers create alerts from **Job Alerts** in their candidate dashboard.

1. Click **+ New Alert**.
2. Fill in any of: **Keywords**, **Location**, **Category**, **Job type** and **Work model** (Remote, On-site or Hybrid). Leave them all empty to get every new job.
3. Pick a **Frequency**: Instant, Daily or Weekly.
4. Click **Create Alert**.

<!-- screenshot: New alert form in the candidate dashboard -->

If the site uses CAPTCHA or privacy consent for alerts, the form shows those too.

## Managing alerts

Each alert can be **paused**, **resumed** or **deleted**, and its frequency can be changed at any time.

## What the emails contain

Each alert email lists the new published jobs that match the search since the last email. If nothing new matches, no email is sent.

| Frequency | When it sends |
|---|---|
| Instant | Within about an hour of a matching job being published |
| Daily | Once a day |
| Weekly | Once a week |

Alerts are sent by WordPress background tasks, which run when your site gets visits.

## Unsubscribing

Every alert email has an **Unsubscribe** link. One click stops that alert, with no login needed. If the link has expired or the alert was already removed, the page says so and links to the alert settings.

## Admin settings

In **Settings → Email**:

| Setting | Default | What it does |
|---|---|---|
| Job alert digest | On | Turns all alert emails on or off |
| Alert Frequency | Instant, Daily, Weekly | Which frequencies job seekers can pick |
| Default frequency for new alerts | Daily | Preselected in the form |

## Related

- [Email Notifications](email-notifications.md)
- [Candidate Dashboard](../accounts/candidate-dashboard.md)
- [Jobs RSS Feed](../job-board/rss-feed.md)
