---
product: nemtly-jobs
section: getting-started
audience: user
plugin_version: 1.6.0
---

# Setup Wizard

_What this covers: what the first-run wizard does, each step, and how to skip it._

The wizard opens when you first activate Nemtly Jobs. It takes about two minutes. Everything it sets can be changed later in **Nemtly Jobs → Settings**.

<!-- screenshot: Setup wizard welcome screen -->

## Step 1: Create your pages

The wizard offers four pages, all checked by default. It creates each one with the right shortcode.

| Page | Shortcode | What it shows |
|---|---|---|
| Job Board | `[nemtly_jobs]` | Searchable list of jobs |
| Dashboard | `[nemtly_jobs_dashboard]` | Employer or candidate dashboard, depending on who is logged in |
| Post a Job | `[nemtly_jobs_submit_job]` | Job submission form for employers |
| Login / Register | `[nemtly_jobs_auth]` | Login and registration form |

Uncheck any page you don't want. You can create missing pages later from **Settings → Pages → Create Missing Pages**.

## Step 2: Basic settings

| Setting | What it does |
|---|---|
| **Brand Color** | The accent color across your job board. A preview updates as you pick. |
| **Default Currency** | Currency used for salaries and job packages. |
| **Default Country** | Needed for jobs to appear in Google Jobs. See [Google Jobs](../job-board/google-jobs.md). |
| **Default Job Duration (days)** | Jobs expire after this many days. Default 30. |
| **Require admin approval for new jobs?** | New jobs wait for your approval before going live. |
| **Protect my forms from spam?** | Turns on CAPTCHA for your forms once you add a provider key. A hidden spam trap is always on. See [Spam Protection](../privacy-and-security/spam-protection.md). |
| **Ask for privacy consent?** | Adds consent checkboxes to applications and alert sign-ups, and a privacy notice on registration. See [Privacy and GDPR](../privacy-and-security/privacy-and-gdpr.md). |
| **Don't add sample jobs to my site** | The wizard adds a few example jobs so you can see the board. Check this to start empty. |

Click **Finish**. The last screen links to **Post a Job**, **View Job Board** and **Settings**.

## Skipping the wizard

Click **Skip setup** at the top to go straight to Settings. Use **Skip this step** to skip a single step.

## Related

- [Quick Start](quick-start.md)
- [Settings Reference](settings-reference.md)
