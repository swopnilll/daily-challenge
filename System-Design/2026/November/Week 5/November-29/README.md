# System Design Challenge: An old signed request is replayed

Date: November 29, 2026 (Australia/Perth)

A captured valid webhook request is resent much later and your endpoint accepts it again. Spend 10–15 minutes on a quick redesign.

## Reading

[Stripe: Webhooks](https://docs.stripe.com/webhooks)

Focus: Webhook replay protection. Read the relevant section, not the whole article.

Original practice scenario informed by the linked resource; not a question quoted from its publisher.

## Your tasks

- [ ] Identify the exact failure in this flow.
- [ ] Combine signature timestamp checks with durable event deduplication.
- [ ] Describe one retry or failure test that checks your redesign.

## Notes and solution

Write your explanation, examples, and decisions here.
