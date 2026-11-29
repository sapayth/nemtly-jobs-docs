---
product: nemtly-jobs
section: accounts
audience: user
plugin_version: 1.6.0
---

# Employer Dashboard

_What this covers: how employers manage their jobs, applicants and company profile from the front end._

Employers see their dashboard on the Dashboard page (`[nemtly_jobs_dashboard]`). They never need wp-admin.

<!-- screenshot: Employer dashboard with the stats strip and job tabs -->

## Header

The header shows the company name, with **Company profile**, **Log out** and **Post a Job** buttons.

## Stats

| Card | What it counts |
|---|---|
| Active Jobs | Jobs that are live |
| Pending Review | Jobs waiting for the site admin's approval |
| Applications | Applications across all jobs |
| Views | Views across all jobs |
| Expiring in 7 Days | Live jobs that expire within a week |

## Job tabs

Jobs are grouped into **Active**, **Pending Review**, **Awaiting Payment**, **Filled**, **Expired** and **Drafts**. Each tab shows a count.

The table lists each job's **Posted** and **Expires** dates, **Applications**, **Views** and **Conversion**. The job title opens the edit form. Live jobs also have a **View** link.

## Actions

Open the **⋮** menu on a job:

- **Edit Job** opens the job form with the job's details filled in. If the site requires approval for edits, the job goes back to review when saved.
- **Mark Filled** closes the job to new applications and moves it to the **Filled** tab. Its page stays online with a "closed" notice.
- **Delete…** asks for confirmation, then deletes the job. This can't be undone.

## Jobs that need attention

If the site admin rejects a job, it's marked **Needs Attention** with the admin's reason. Edit the job and save it to send it back for review.

## Unpaid jobs

When posting requires payment, a job whose payment wasn't finished sits under **Awaiting Payment**. Click **Complete payment** to return to the payment page. See [Paid Job Posting](../monetization/paid-job-posting.md).

## Applicants

Click a job's application count to see its applicants. For each one, the employer can:

- change the status to **Submitted**, **Reviewed**, **Shortlisted** or **Rejected**
- **Download resume**
- **View cover letter**

Shortlisting or rejecting emails the candidate, if those emails are on. See [Managing Applications](../applications/manage-applications.md).

## Views and conversion

- A view is counted each time someone opens the published job page. Views by the employer, site admins and search engine bots don't count. No cookies or user IDs are stored for views.
- **Conversion** is applications ÷ views. For jobs that send candidates to an external site, it's apply clicks ÷ views. It shows a dash until the job has views.

## Company profile

Click **Company profile** to edit the company name, tagline, website, logo, cover image, "About Us" text and social links. See [Company Profiles](company-profiles.md).

## Related

- [Posting a Job](../jobs/post-a-job.md)
- [Job Expiration](../jobs/job-expiration.md)
