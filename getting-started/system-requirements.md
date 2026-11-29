---
product: nemtly-jobs
section: getting-started
audience: user
plugin_version: 1.6.0
---

# System Requirements

_What this covers: the WordPress and PHP versions Nemtly Jobs needs, and server notes for résumé security and email._

## Minimum versions

| Component | Minimum |
|---|---|
| WordPress | 6.6 |
| PHP | 8.0 |

Check your versions at **Tools → Site Health → Info**, under **WordPress** and **Server**. If PHP is too old, ask your host to upgrade it.

On WordPress 6.4 and 6.5 the plugin activates, but the job board, dashboards, job form and admin screens load blank. Update WordPress to 6.6 or later.

## Résumé protection on nginx

Résumés are saved in a private folder, `wp-content/uploads/nemtly-resumes/`. On Apache servers the plugin blocks direct access to that folder automatically.

On **nginx**, that automatic protection doesn't apply. Ask your host to add a rule that denies direct access to `/wp-content/uploads/nemtly-resumes/`. Downloads through the plugin always check permissions either way. See [Résumés and Privacy](../applications/resumes.md).

## Email delivery

Nemtly Jobs sends email through WordPress's built-in mail function. On many hosts that mail is unreliable. For a live job board, install an SMTP plugin so application and alert emails arrive.

## Permalinks

The job board works with any permalink setting, including plain permalinks. Pretty permalinks give cleaner job URLs such as `yoursite.com/jobs/senior-designer/`.

## Related

- [Installation](installation.md)
- [Common Issues](../troubleshooting/common-issues.md)
