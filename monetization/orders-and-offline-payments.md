---
product: nemtly-jobs
section: monetization
audience: user
plugin_version: 1.6.0
---

# Orders and Offline Payments

_What this covers: tracking package purchases, and confirming payments made by bank transfer or invoice._

## The Orders screen

**Nemtly Jobs → Monetization → Orders** lists every package purchase with the employer, package, job, amount, payment method and status.

<!-- screenshot: Orders screen with a Mark as paid button -->

## Offline payments

Offline payment lets employers pay you directly, for example by bank transfer or invoice.

1. In **Settings → Monetization**, enable **Offline / manual**.
2. Write your **Payment instructions**: bank details, invoice contact, or whatever the employer needs to pay you.
3. Save.

When an employer chooses offline payment, they see your instructions, and their job waits under **Awaiting Payment**.

When the money arrives:

1. Open **Monetization → Orders**.
2. Find the order and click **Mark as paid**.

The employer gets their credits and the job publishes, or goes to **Pending** if you moderate jobs.

Nemtly Jobs doesn't check that the money arrived. Only mark an order paid once you've received the payment.

## Stripe orders

Stripe orders are confirmed automatically by Stripe's webhook. You don't need to mark them paid. See [Stripe Setup](stripe-setup.md).

## Order records and privacy

Order records are kept for accounting, even when an employer's personal data is erased.

## Related

- [Paid Job Posting](paid-job-posting.md)
- [Privacy and GDPR](../privacy-and-security/privacy-and-gdpr.md)
