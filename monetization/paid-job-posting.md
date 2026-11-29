---
product: nemtly-jobs
section: monetization
audience: user
plugin_version: 1.6.0
---

# Paid Job Posting

_What this covers: how to charge employers to post jobs with one-time packages, and what employers see._

Paid posting is optional and **off by default**. Posting stays free until you turn it on.

## How it works

1. You create **packages**, for example "Single Job Post" or "5 Job Posts".
2. An employer posts a job. If they have no posting credits left, the preview step asks them to **Choose a package** and a payment method.
3. They pay by card (Stripe) or offline (bank transfer, invoice).
4. When the payment is confirmed, the employer gets the package's credits and one is used for the job. The job then goes live, or to **Pending** if you moderate jobs.

Leftover credits are used automatically for the employer's next jobs, so they don't pay again until they run out.

## Turning it on

1. Go to **Nemtly Jobs → Settings → Monetization**.
2. Turn on **Require payment to post jobs**.
3. Under **Payment Methods**, enable **Offline / manual**, **Stripe (card payments)**, or both. At least one must stay on.
4. Fill in the offline payment instructions or your Stripe keys. See [Stripe Setup](stripe-setup.md).
5. Click **Save Changes**.

Packages are priced in your **Default Currency** from **Settings → General**.

<!-- screenshot: Settings → Monetization tab -->

## Creating packages

Go to **Nemtly Jobs → Monetization → Packages** and click **Add New Package**.

| Field | Notes |
|---|---|
| Name | For example "Single Job Post" |
| Price | In your default currency |
| Job posts included | 0 means unlimited posts |
| Listing duration (days) | How long each job stays live, counted from payment. 0 means jobs never expire |
| Description | Optional. Shown to employers when choosing a package |

Deleting a package doesn't remove credits employers already bought.

## Showing your prices

Show a pricing table on any page with the **Pricing Packages** block or the shortcode:

`[nemtly_jobs_packages]`

| Attribute | Default | What it does |
|---|---|---|
| `columns` | 3 | 1 to 4 columns |
| `show_description` | yes | Show each package's description |
| `highlight` | (none) | A package ID to highlight |
| `highlight_label` | Most Popular | Label on the highlighted package |
| `button` | no | Show a button on each card |
| `button_text` | Post a Job | Button label |
| `button_url` | Post a Job page | Where the button goes |

The block is hidden from visitors while paid posting is off.

## What employers see

- At preview, **Continue to Payment** replaces **Publish Job**, with a package and payment method picker.
- If they leave without paying, the job waits under **Awaiting Payment** in their dashboard. **Complete payment** takes them back to pay.
- Offline payers see your payment instructions. Their job goes live once you mark the order paid.

## Related

- [Stripe Setup](stripe-setup.md)
- [Orders and Offline Payments](orders-and-offline-payments.md)
- [Job Moderation](../jobs/moderation.md)
