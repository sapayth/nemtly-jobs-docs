---
product: nemtly-jobs
section: alerts-and-emails
audience: user
plugin_version: 1.6.0
---

# Email Notifications

_What this covers: every email Nemtly Jobs sends, who gets it, and how to turn each one on or off._

All emails are on by default. Turn each one off in **Settings → Email**.

## Sender

| Setting | Default |
|---|---|
| From Name | Your site title |
| From Email Address | Your site's admin email |

## Employer emails

| Email | When it's sent |
|---|---|
| Application received | A candidate applies to one of their jobs |
| Job submission under review | They submit a job that needs approval |
| Job approved | You approve their job |
| Job rejected | You reject their job. Includes your note |
| Job expiring soon | 7 days before a job expires. Change the days in **Settings → Advanced** |
| Job expired | A job expires |
| Applications waiting for review (daily digest) | Once a day, listing applications still **Submitted** after 5 days. Change the days (1–30) in **Settings → Email** |

Employer emails go to the email address on the employer's account.

## Candidate emails

| Email | When it's sent |
|---|---|
| Application confirmation | They apply for a job |
| Application shortlisted | The employer shortlists them |
| Application rejected | The employer rejects their application |

## Subscriber emails

| Email | When it's sent |
|---|---|
| Job alert digest | New jobs match one of their alerts. See [Job Alerts](job-alerts.md) |

## Making sure emails arrive

Nemtly Jobs sends email through WordPress's built-in mail function. On many hosts that mail lands in spam or never arrives. For a live job board, install an SMTP plugin and connect it to a mail service.

## Changing the email design

Emails use a branded HTML layout. Developers can override each email's template from a theme. See the [Developer Guide](../developers/developer-guide.md).

## Related

- [Settings Reference](../getting-started/settings-reference.md)
- [Job Moderation](../jobs/moderation.md)
