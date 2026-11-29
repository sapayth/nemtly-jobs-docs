# Nemtly Jobs Documentation

Documentation for [Nemtly Jobs](https://wordpress.org/plugins/nemtly-jobs/), a free WordPress job board plugin. Employers post jobs and review applicants from the front end. Job seekers search, save, apply and get alerts. Site owners stay in control with moderation, paid posting and Google Jobs data.

These docs describe released features only. They are also the knowledge base for the Nemtly support assistant.

## Where to start

1. [Install and activate](getting-started/installation.md)
2. [Check system requirements](getting-started/system-requirements.md)
3. [Run the setup wizard](getting-started/setup-wizard.md)
4. [Quick start: your first job board](getting-started/quick-start.md)

## All articles

### Getting Started
- [Installation](getting-started/installation.md)
- [System Requirements](getting-started/system-requirements.md)
- [Setup Wizard](getting-started/setup-wizard.md)
- [Quick Start](getting-started/quick-start.md)
- [Settings Reference](getting-started/settings-reference.md)
- [Usage Tracking](getting-started/usage-tracking.md)

### Accounts
- [Registration and Login](accounts/registration-and-login.md)
- [Candidate Dashboard](accounts/candidate-dashboard.md)
- [Employer Dashboard](accounts/employer-dashboard.md)
- [Company Profiles](accounts/company-profiles.md)

### Job Board
- [Search, Filters and Layouts](job-board/search-and-filters.md)
- [Single Job Page](job-board/single-job-page.md)
- [Saved Jobs](job-board/saved-jobs.md)
- [Google Jobs](job-board/google-jobs.md)
- [Jobs RSS Feed](job-board/rss-feed.md)

### Jobs
- [Posting a Job](jobs/post-a-job.md)
- [Salary and Pay Transparency](jobs/salary-and-pay-transparency.md)
- [Job Moderation](jobs/moderation.md)
- [Job Expiration](jobs/job-expiration.md)
- [Managing Jobs in wp-admin](jobs/admin-jobs.md)

### Applications
- [Applying for a Job](applications/apply-for-a-job.md)
- [Managing Applications](applications/manage-applications.md)
- [Résumés](applications/resumes.md)

### Alerts and Emails
- [Job Alerts](alerts-and-emails/job-alerts.md)
- [Email Notifications](alerts-and-emails/email-notifications.md)

### Monetization
- [Paid Job Posting](monetization/paid-job-posting.md)
- [Stripe Setup](monetization/stripe-setup.md)
- [Orders and Offline Payments](monetization/orders-and-offline-payments.md)

### Display
- [Shortcodes](display/shortcodes.md)
- [Blocks](display/blocks.md)
- [Appearance](display/appearance.md)

### Privacy and Security
- [Spam Protection](privacy-and-security/spam-protection.md)
- [Privacy and GDPR](privacy-and-security/privacy-and-gdpr.md)

### Import
- [Import from WP Job Manager](import/import-from-wp-job-manager.md)

### Troubleshooting
- [Common Issues](troubleshooting/common-issues.md)

### Developers
- [Developer Guide](developers/developer-guide.md)
- [Hooks Reference](developers/hooks.md)

## Common questions

- **Is it free?** Yes. Every feature in these docs is in the free plugin.
- **Can employers post jobs without wp-admin?** Yes. See [Posting a Job](jobs/post-a-job.md).
- **Can I approve jobs before they go live?** Yes, and it's on by default. See [Job Moderation](jobs/moderation.md).
- **Can I charge for job posts?** Yes, with one-time packages paid by Stripe or offline. See [Paid Job Posting](monetization/paid-job-posting.md).
- **Do jobs show up in Google Jobs?** Yes, once you set a default country. See [Google Jobs](job-board/google-jobs.md).
- **Do candidates need an account to apply?** Yes, for on-site applications. Jobs that use an external application site don't need one. See [Applying for a Job](applications/apply-for-a-job.md).
- **Can job seekers filter by salary?** No. They can filter by category, job type and work model, and the board can be sorted by salary.
- **Can I move from WP Job Manager?** Yes. See [Import from WP Job Manager](import/import-from-wp-job-manager.md).
- **Does it work with my theme?** Yes. Its styles only apply inside the job board. See [Appearance](display/appearance.md).

## Article format

Each article starts with a short metadata block:

```yaml
---
product: nemtly-jobs
section: jobs            # the folder the article lives in
audience: user           # user or developer
plugin_version: 1.6.0    # the release the article was last checked against
---
```

Writing rules:

- Audience: a WordPress site owner, unless `audience: developer`.
- Menu paths in bold: **Nemtly Jobs → Settings → Submission**.
- Tables for settings and reference lists.
- Screenshot placeholders as HTML comments: `<!-- screenshot: description -->`.
- No emojis.
- Released features only. When something isn't supported, say so plainly. Don't promise future features.

## License

[CC BY 4.0](LICENSE). You may share and adapt this documentation, including for training or grounding AI models, with attribution to Nemtly Jobs.
