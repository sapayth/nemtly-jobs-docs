---
product: nemtly-jobs
section: accounts
audience: user
plugin_version: 1.6.0
---

# Company Profiles

_What this covers: how employers build a public company page, what candidates see on it, and how admins manage companies._

Every employer account is linked to a company. The company is created when the employer registers, using the company name they entered.

## Editing the profile

Employers open **Company profile** from their dashboard header. They can set:

| Field | Notes |
|---|---|
| Company name | Required |
| Tagline | A short line under the name |
| Website | Linked from the company page |
| Logo | Shown on the company page and on job cards |
| Cover Image | A wide banner at the top of the company page |
| About Us | Formatted text about the company |
| Social Links | LinkedIn, Twitter / X, Facebook, Instagram and YouTube. Use **Add Link** for each |

Click **Save Changes**. If an employer hasn't uploaded a logo, the site's **Default Company Logo** is used (set in **Settings → General**).

<!-- screenshot: Company profile editor in the employer dashboard -->

## The public company page

Each company gets its own page, for example `yoursite.com/companies/acme-corp/`. It shows the cover image, logo, website and social links, the **About Us** text, and **Open Positions**, a list of the company's live jobs.

Every job page links to its company page.

## Company directory

All companies are listed at `yoursite.com/companies/`. To show companies on any other page, use the **Companies** block. See [Blocks](../display/blocks.md).

## Managing companies as an admin

**Nemtly Jobs → Companies** lists every company with its owner, number of jobs, status and creation date. Tabs filter by **Pending**, **Published**, **Draft** and **Trash**.

- **Approve** publishes a pending company.
- **Reject** sets it back to draft, with an optional note.
- **Add New Company** creates a company yourself, for example for an employer account you set up by hand.

The company URL slug can be changed in **Settings → Advanced**.

## Related

- [Employer Dashboard](employer-dashboard.md)
- [Registration and Login](registration-and-login.md)
