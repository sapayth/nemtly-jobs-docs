---
product: nemtly-jobs
section: privacy-and-security
audience: user
plugin_version: 1.6.0
---

# Spam Protection

_What this covers: the built-in spam trap, adding a CAPTCHA, and choosing which forms it protects._

## Always on: the honeypot

Every public Nemtly Jobs form has a hidden field that people never see but spam bots fill in. Submissions that fill it are blocked. This needs no setup and can't be turned off.

## Adding a CAPTCHA

For stronger protection, add Cloudflare Turnstile or Google reCAPTCHA v2.

1. Create a site in your provider's dashboard and copy its **site key** and **secret key**.
2. Go to **Nemtly Jobs → Settings → Spam Protection**.
3. Choose a **Provider**: **Cloudflare Turnstile** or **Google reCAPTCHA v2**.
4. Paste the **Site key** and **Secret key**.
5. Click **Save Changes**.

The secret key is only used on your server to check answers. It's never sent to visitors, and it's masked in the settings after saving.

<!-- screenshot: Spam Protection tab with provider and keys -->

## Protected forms

Under **Protected Forms**, choose where the CAPTCHA appears. All four are on by default:

- Registration
- Job application
- Job submission (employer)
- Job alert subscription

To turn the CAPTCHA off completely, set **Provider** to **None (disabled)**. The honeypot keeps working.

## Troubleshooting

- **The challenge doesn't appear:** check the provider and both keys, and that your site's domain is added in the provider's dashboard.
- **Every submission fails the check:** the secret key probably doesn't match the site key. Copy both again from the same site in your provider's dashboard.

## Related

- [Privacy and GDPR](privacy-and-gdpr.md)
- [Settings Reference](../getting-started/settings-reference.md)
