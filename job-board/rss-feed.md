---
product: nemtly-jobs
section: job-board
audience: user
plugin_version: 1.6.0
---

# Jobs RSS Feed

_What this covers: the RSS feed of your published jobs and how to filter it by category._

Nemtly Jobs publishes an RSS feed of your latest jobs at:

`yoursite.com/feed/jobs/`

It lists up to 50 of the newest published jobs. Use it with feed readers, job aggregators, or tools that post new jobs to social media or email newsletters.

## One category only

Add `?cat=` and the category slug:

`yoursite.com/feed/jobs/?cat=engineering`

## Notes

- Only published jobs are included. Closed and pending jobs are left out.
- On sites using plain permalinks, the feed is at `yoursite.com/?feed=jobs`.
- Developers can change the number of jobs and the feed query with filters. See [Hooks](../developers/hooks.md).

## Related

- [Job Alerts](../alerts-and-emails/job-alerts.md)
