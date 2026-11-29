---
product: nemtly-jobs
section: applications
audience: user
plugin_version: 1.6.0
---

# Résumés

_What this covers: how résumés are uploaded, stored and protected, and the settings that control them._

## Uploading

Candidates upload a résumé from **Resume** in their dashboard, or while applying. One résumé is stored per candidate and reused on every application.

## Where résumés are stored

Résumés are **not** put in the WordPress media library. They're saved in a private folder, `wp-content/uploads/nemtly-resumes/`, that is blocked from direct web access.

They can only be downloaded through the plugin, which checks who is asking. These people can download a résumé:

- the candidate who uploaded it
- the employer whose company posted the job it was sent to
- site administrators

Everyone else is refused.

## Servers running nginx

The private folder is protected automatically on Apache servers. On nginx, ask your host to add a rule that denies direct access to `/wp-content/uploads/nemtly-resumes/`. Downloads through the plugin are checked either way.

## Settings

| Setting (Settings → Submission) | Default |
|---|---|
| Maximum file size (MB) | 5 |
| Allowed file types | pdf, doc, docx |

Executable file types can never be allowed. The upload forms accept PDF, DOC and DOCX.

## Deleting a résumé

Candidates delete their résumé from **Resume → Delete**. Résumés are also removed when the candidate's personal data is erased. See [Privacy and GDPR](../privacy-and-security/privacy-and-gdpr.md).

## Related

- [Applying for a Job](apply-for-a-job.md)
- [System Requirements](../getting-started/system-requirements.md)
