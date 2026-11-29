---
product: nemtly-jobs
section: jobs
audience: user
plugin_version: 1.6.0
---

# Posting a Job

_What this covers: how employers post and edit jobs from the front end, step by step._

Employers post jobs on the Post a Job page (`[nemtly_jobs_submit_job]` or the **Submit Job** block). Only users who can post jobs, such as employers and admins, see the form. Others see an access message.

<!-- screenshot: Job submission form, Details step -->

The form has three steps: **Details**, **Preview** and **Done**.

## Step 1: Details

| Field | Required | Notes |
|---|---|---|
| Job Title | Yes | |
| Job Description | Yes | Formatted text |
| Category | Yes | |
| Job Type | Yes | For example Full-time or Contract |
| Work Model | Yes | On-site, Remote or Hybrid |
| Location | Unless Remote | Required for on-site and hybrid jobs when the site requires it |
| Salary Information | When the site requires it | Currency, Min Salary, Max Salary and Period (Yearly, Monthly, Weekly or Hourly). See [Salary and Pay Transparency](salary-and-pay-transparency.md) |
| Application Method | Yes | **Via Email** with an application email address, or **External Website** with a URL, such as your applicant tracking system |
| Application Deadline | No | Leave it blank to use the site's default job duration |

Click **Next: Preview**. Any problems are listed so you can fix them first.

## Step 2: Preview

The preview shows the job exactly as candidates will see it. Click **Back to Edit** to change anything.

The button at the bottom depends on how the site is set up:

| Button | When it appears | What happens |
|---|---|---|
| **Publish Job** | No approval needed | The job goes live right away |
| **Submit for Review** | The site requires approval | The job waits for the site admin |
| **Continue to Payment** | The site charges for posting and you have no credits left | Choose a package and payment method. See [Paid Job Posting](../monetization/paid-job-posting.md) |

## Step 3: Done

A confirmation tells you what happened: published, submitted for review, or awaiting payment. You can then view your listings or post another job.

Jobs waiting for review get an email when they're approved or rejected.

## Editing a job

From the employer dashboard, open the job's **⋮** menu and choose **Edit Job**, or click the job title. The same form opens with the job's details. If the site has **Require approval for job edits** on, the job goes back to review after you save.

## How long a job stays live

A job expires on its application deadline, or after the site's default duration (30 days unless changed). Paid jobs use their package's duration. See [Job Expiration](job-expiration.md).

## Related

- [Employer Dashboard](../accounts/employer-dashboard.md)
- [Job Moderation](moderation.md)
- [Managing Jobs in wp-admin](admin-jobs.md)
