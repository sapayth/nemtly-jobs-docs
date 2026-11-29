---
product: nemtly-jobs
section: troubleshooting
audience: user
plugin_version: 1.6.0
---

# Common Issues

_What this covers: the problems site owners run into most often, and how to fix them._

## Job board and pages

| Problem | Likely cause | Fix |
|---|---|---|
| A page shows nothing, or raw shortcode text | The page isn't assigned, or the shortcode is mistyped | Check **Settings → Pages**, and use **Create Missing Pages** if needed. Compare the shortcode with [Shortcodes](../display/shortcodes.md) |
| New jobs don't appear | The job is pending review or awaiting payment, or a page cache is serving an old copy | Check **Nemtly Jobs → Jobs → Pending**. Clear your caching plugin's cache |
| Job or company pages show "page not found" | Permalinks need refreshing after a slug change | Go to **Settings → Permalinks** and click **Save Changes** |
| The job board, dashboards or admin screens are blank | WordPress is older than 6.6 | Update WordPress. See [System Requirements](../getting-started/system-requirements.md) |
| The board looks unstyled or buttons do nothing | An optimization plugin is combining or delaying scripts | Clear caches, then exclude Nemtly Jobs scripts from optimization |
| Appearance changes don't show | Cached CSS or pages | Save the Appearance tab again and clear your page cache |

## Accounts

| Problem | Likely cause | Fix |
|---|---|---|
| Visitors can't register as employers | Employer self-registration is off | Turn on **Settings → Submission → Allow employers to register themselves**, or create employer accounts yourself |
| An employer sees "Switch to a candidate account to apply" | Employers can't apply for jobs | Apply with a separate job seeker account |
| The Post a Job page shows an access message | The user isn't an employer | Log in with an employer account |

## Emails

| Problem | Likely cause | Fix |
|---|---|---|
| No emails arrive | The host's mail function is unreliable | Install an SMTP plugin and connect a mail service |
| One type of email never arrives | It's turned off | Check its toggle in **Settings → Email** |
| Alerts or reminders arrive late | WordPress background tasks only run when the site gets visits | Ask your host to set up a real cron job for WordPress |

## Google Jobs

| Problem | Likely cause | Fix |
|---|---|---|
| Jobs have no Google Jobs data | **Default Country** isn't set | Set it in **Settings → General**. See [Google Jobs](../job-board/google-jobs.md) |

## Résumés

| Problem | Likely cause | Fix |
|---|---|---|
| Uploads fail | The file is too large for the setting or for PHP | Check **Settings → Submission → Maximum file size**, and ask your host about PHP's `upload_max_filesize` |
| Résumés are reachable by direct URL | The server is nginx or IIS | Add the deny rule from [System Requirements](../getting-started/system-requirements.md) |

## Payments

| Problem | Likely cause | Fix |
|---|---|---|
| A card payment went through but the job is still awaiting payment | The Stripe webhook is missing or misconfigured | See [Stripe Setup](../monetization/stripe-setup.md) |
| An offline payer's job isn't live | The order isn't marked paid | Open **Monetization → Orders** and click **Mark as paid** |

## Related

- [Settings Reference](../getting-started/settings-reference.md)
