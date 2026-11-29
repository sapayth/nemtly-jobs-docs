---
product: nemtly-jobs
section: accounts
audience: user
plugin_version: 1.6.0
---

# Registration and Login

_What this covers: how employers and job seekers create accounts and log in on the front end, without seeing wp-admin._

The Login / Register page uses the `[nemtly_jobs_auth]` shortcode or the **Login / Register** block. It has a login tab and a register tab.

<!-- screenshot: Register tab with the Job Seeker / Employer toggle -->

## Registering

At the top of the form, visitors pick **Job Seeker** or **Employer**.

| Field | Job Seeker | Employer |
|---|---|---|
| First Name, Last Name | Required | Required |
| Username | Required | Required |
| Email Address | Required | Required |
| Password | Required, at least 8 characters | Required, at least 8 characters |
| Company Name | — | Required |

A strength meter (Weak, Medium, Strong) updates as the password is typed. After **Create Account**, the new user is logged in and sent to their dashboard.

- Job seekers get the **Job Candidate** role.
- Employers get the **Job Employer** role, and a company profile is created with the company name they entered. See [Company Profiles](company-profiles.md).

## Turning off employer sign-up

To vet employers yourself, turn off **Settings → Submission → Allow employers to register themselves**. The register form then offers job seeker accounts only. Create employer accounts yourself in **Users → Add New** with the **Job Employer** role.

## Logging in

The login tab asks for **Email Address** and **Password**, with a **Forgot your password?** link. After logging in, employers and candidates go to the Dashboard page. Admins go to wp-admin as usual.

## Linking straight to a tab

Add `?tab=register` to the Login / Register page URL to open the register tab, for example from a "Create account" button in your header. `?tab=login` opens the login tab.

## Spam and privacy

If you turned on CAPTCHA for registration, the form shows the challenge. If privacy consent is on, the form shows a privacy notice linking to your privacy policy. See [Spam Protection](../privacy-and-security/spam-protection.md) and [Privacy and GDPR](../privacy-and-security/privacy-and-gdpr.md).

## Related

- [Candidate Dashboard](candidate-dashboard.md)
- [Employer Dashboard](employer-dashboard.md)
