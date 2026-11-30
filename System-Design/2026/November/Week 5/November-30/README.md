# System Design Challenge: Refresh still shows an old edit

Date: November 30, 2026 (Australia/Perth)

An item update succeeds, but the next read reuses a still-fresh response from the old representation. Spend 10–15 minutes on a quick redesign.

## Reading

[MDN: HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)

Focus: Revalidation after mutation. Read the relevant section, not the whole article.

Original practice scenario informed by the linked resource; not a question quoted from its publisher.

## Your tasks

- [ ] Identify the exact failure in this flow.
- [ ] Choose a small invalidation or revalidation strategy after the mutation.
- [ ] Describe one retry or failure test that checks your redesign.

## Notes and solution

Write your explanation, examples, and decisions here.
