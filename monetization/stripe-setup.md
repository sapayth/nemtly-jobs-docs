---
product: nemtly-jobs
section: monetization
audience: user
plugin_version: 1.6.0
---

# Stripe Setup

_What this covers: connecting Stripe so employers can pay for job packages by card, including the webhook._

Employers pay through Stripe Checkout. The job publishes automatically once Stripe confirms the payment.

## 1. Choose a mode

In **Nemtly Jobs → Settings → Monetization → Stripe**, set **Mode** to **Test** while you set up, and **Live** when you're ready for real payments. Test and Live each keep their own keys and webhook secret, so switching modes never mixes them up.

## 2. Add your API keys

From your Stripe Dashboard (**Developers → API keys**), copy the **Publishable key** and **Secret key** for the mode you picked, and paste them in. The settings warn you if a key belongs to the other mode.

## 3. Add the webhook

The webhook is how Stripe tells your site a payment went through. Without it, paid jobs don't publish.

1. Copy the **Webhook endpoint URL** shown in the Stripe settings.
2. In your Stripe Dashboard, in the same mode, go to **Developers → Webhooks** and add an endpoint with that URL.
3. Select these two events:
   - `checkout.session.completed`
   - `checkout.session.async_payment_succeeded`
4. Save it, then copy the endpoint's **Signing secret**.
5. Paste it into **Webhook signing secret** and click **Save Changes**.

The second event is needed for bank debits and other delayed payments. Without it, those payments never publish the job.

<!-- screenshot: Stripe section of the Monetization settings with the webhook URL -->

## 4. Test it

With test keys, post a job as an employer and pay with Stripe's test card `4242 4242 4242 4242`, any future expiry date and any CVC. The job should publish, or go to **Pending** if you moderate jobs.

## Going live

1. Switch **Mode** to **Live**.
2. Add your live keys.
3. Create a live-mode webhook with the same two events and paste its signing secret.
4. Make one small real purchase to confirm it works.

## Troubleshooting

- **Paid but the job didn't publish:** check that the webhook exists in the right mode, has both events, and that the signing secret matches. Your site must be publicly reachable. A local or password-protected site can't receive webhooks.
- **Delayed payments:** bank debits can take a few days. The job stays under **Awaiting Payment** until Stripe confirms.

## Related

- [Paid Job Posting](paid-job-posting.md)
- [Orders and Offline Payments](orders-and-offline-payments.md)
