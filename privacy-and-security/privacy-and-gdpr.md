---
product: nemtly-jobs
section: privacy-and-security
audience: user
plugin_version: 1.6.0
---

# Privacy and GDPR

_What this covers: consent checkboxes, exporting and erasing personal data, suggested privacy policy text, and what data the plugin keeps._

## Consent checkboxes

Go to **Nemtly Jobs → Settings → Privacy**.

| Setting | Default | What it does |
|---|---|---|
| Require consent on the job application form | On | A required checkbox on applications |
| Require consent on the job alert subscription | On | A required checkbox when creating an alert |
| Show a privacy notice on the registration form | On | A linked notice only. Creating an account is itself the act of agreeing, so there's no checkbox |
| Checkbox label | I agree to the {privacy_policy}. | The text next to the checkbox |

`{privacy_policy}` becomes a link to your privacy page. Set that page in WordPress under **Settings → Privacy**. Without one, the label shows as plain text.

<!-- screenshot: Privacy tab with the three consent options -->

## Exporting and erasing personal data

Nemtly Jobs works with the WordPress privacy tools.

- **Tools → Export Personal Data** includes the person's applications, candidate profile, job alerts, saved jobs and orders.
- **Tools → Erase Personal Data** removes their candidate profile, job alerts, saved jobs and résumé.

When a person's data is erased:

- Their **applications are anonymized**: their name, email, cover letter and résumé are removed, and employers see **Erased candidate**. The application record stays so employers' counts stay accurate.
- **Orders are kept** for accounting.

## Suggested privacy policy text

Nemtly Jobs adds suggested text to **Settings → Privacy → Policy Guide**. It explains what the job board collects when people apply, create alerts or pay for packages. Copy what fits into your privacy policy.

## What the plugin stores

| Data | Where it's kept |
|---|---|
| Applications | Until erased |
| Résumés | In a private folder, never the media library. See [Résumés](../applications/resumes.md) |
| Job alerts | Email address and search criteria, until unsubscribed or deleted |
| Job views | A single count per job. No cookies or user IDs are used. A hashed IP address is kept for one hour only, to limit repeated requests |

## Uninstalling

By default, deleting the plugin leaves your data in place. To remove everything, turn on **Settings → Advanced → Remove all plugin data on uninstall** before deleting the plugin. This can't be undone.

## Related

- [Spam Protection](spam-protection.md)
- [Résumés](../applications/resumes.md)
- [Usage Tracking](../getting-started/usage-tracking.md)
