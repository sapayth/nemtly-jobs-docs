---
product: nemtly-jobs
section: jobs
audience: user
plugin_version: 1.6.0
---

# Job Moderation

_What this covers: how to review employer jobs before they go live, approve or reject them, and what employers see._

## Turning moderation on or off

| Setting (Settings → Submission) | Default | What it does |
|---|---|---|
| Require admin approval for new jobs | On | New jobs wait in **Pending** instead of going live |
| Require approval for job edits | Off | Edited jobs go back to **Pending** when the employer saves |

When moderation is off, employer jobs publish as soon as they're submitted (and paid for, if posting is paid).

## Reviewing pending jobs

1. Go to **Nemtly Jobs → Jobs** and open the **Pending** tab.
2. Use **Preview** to read a job as candidates will see it.
3. Click **Approve** to publish it, or **Reject** to send it back.

<!-- screenshot: Jobs screen, Pending tab, with Approve and Reject actions -->

When you reject a job, you can add a **Rejection note**. It's emailed to the employer.

## What employers see

- Submitting a job shows "Your job has been submitted for review." The employer gets a "job under review" email.
- An approved job goes live, and the employer gets a "job approved" email.
- A rejected job is marked **Needs Attention** in the employer dashboard, with your note. The employer can edit it and save to send it back for review. They also get a "job rejected" email with the note.

## Paid jobs

If posting is paid, the employer pays first. The job then goes to **Pending** if moderation is on, or live if it's off. Employers can't move a job out of **Awaiting Payment** or **Pending Review** themselves.

## Related

- [Managing Jobs in wp-admin](admin-jobs.md)
- [Email Notifications](../alerts-and-emails/email-notifications.md)
