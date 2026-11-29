---
product: nemtly-jobs
section: getting-started
audience: user
plugin_version: 1.6.0
---

# Settings Reference

_What this covers: every tab under **Nemtly Jobs → Settings**, each setting, and its default._

Click **Save Changes** after editing any tab.

## General

| Setting | Default | What it does |
|---|---|---|
| Default Currency | USD | Currency for salaries and job packages |
| Default Country | (empty) | Required for Google Jobs data on every job. See [Google Jobs](../job-board/google-jobs.md) |
| Default Layout | List | List or Grid view for the job board |
| Default Job Duration (days) | 30 | Jobs expire after this period |
| Jobs Per Page | 10 | Jobs shown before the **Load More** button |
| Default Company Logo | none | Shown when an employer hasn't uploaded a logo |

## Submission

| Setting | Default | What it does |
|---|---|---|
| Allow employers to register themselves | On | When off, only you can create employer accounts and the sign-up form offers job seeker accounts only |
| Require admin approval for new jobs | On | New jobs go to **Pending Review** instead of publishing |
| Require approval for job edits | Off | Edited jobs go back to **Pending Review** when the employer saves |
| Require salary information | On | Employers must enter a salary range |
| Require location for non-remote jobs | On | Location is required unless the work model is **Remote** |
| Maximum file size (MB) | 5 | Largest résumé a candidate can upload (1–50) |
| Allowed file types | pdf, doc, docx | Résumé file types the server accepts. Type an extension and press Enter. The upload forms accept PDF, DOC and DOCX |

## Email

See [Email Notifications](../alerts-and-emails/email-notifications.md) for each email.

| Setting | Default | What it does |
|---|---|---|
| From Name | Your site title | Sender name on all emails |
| From Email Address | Your admin email | Sender address on all emails |
| Employer, candidate and subscriber emails | All on | Turn each email on or off |
| Remind employers about applications not reviewed after (days) | 5 | 1–30. Employers get one daily email listing applications still in **Submitted** status |
| Alert Frequency | Instant, Daily, Weekly | Which frequencies job seekers can choose for alerts |
| Default frequency for new alerts | Daily | Preselected frequency |

## Pages

Assign the Job Board, Login / Register, Dashboard and Submit Job pages. **Create Missing Pages** creates any that aren't assigned. Each page shows its shortcode with a **Copy** button.

## Appearance

Colors, presets, layout, fonts and job card fields, with a live preview. See [Appearance](../display/appearance.md).

## Spam Protection

CAPTCHA provider, keys and protected forms. See [Spam Protection](../privacy-and-security/spam-protection.md).

## Privacy

Consent checkboxes and label. See [Privacy and GDPR](../privacy-and-security/privacy-and-gdpr.md).

## Monetization

Paid job posting, payment methods and Stripe keys. See [Paid Job Posting](../monetization/paid-job-posting.md).

## Advanced

| Setting | Default | What it does |
|---|---|---|
| Job Post Slug | jobs | The URL part for jobs, e.g. `yoursite.com/jobs/senior-designer/` |
| Company Slug | companies | The URL part for companies, e.g. `yoursite.com/companies/acme-corp/` |
| Expiration check frequency | Twice Daily | How often expired jobs are closed: Hourly, Twice Daily or Daily |
| Days before expiry to notify | 7 | When employers get the "job expiring soon" email. 0 turns it off |
| Remove all plugin data on uninstall | Off | Deletes all plugin tables, options and posts when you delete the plugin. This can't be undone |

Changing a slug breaks existing job and company URLs and can affect Google Jobs. Set up 301 redirects after changing one.

## Related

- [Setup Wizard](setup-wizard.md)
