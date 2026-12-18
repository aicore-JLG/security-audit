# Checkout card

Append this under a heading `## Checkout: {phase name}` at the end of `spec/DECISIONS.md`. Leave every box as `NOT RUN`. Do not tick a box. A later user message that pastes the result is what changes a box to `RUN`.

```markdown
## Checkout: {phase name}

- [ ] NOT RUN. Logged out, the page, the action, and the file download fail.
- [ ] NOT RUN. As User B, read, update, delete, export, and download User A's record by changing the id. A's data is unchanged.
- [ ] NOT RUN. A member cannot do an owner action. A removed member fails on the next request.
- [ ] NOT RUN. Adding role, plan, credits, price, or owner_id to the body does not change those values.
- [ ] NOT RUN. The same request with the public anon key against the database API obeys the same rule.
- [ ] NOT RUN. If this phase sends, pays, uploads, or calls a model, the limit triggers, and a repeat does not double the effect.
- [ ] NOT RUN. The error body has no stack trace, SQL, secret, or another user's fields.
- [ ] NOT RUN. Webhook or cron in this phase rejects a missing secret and a bad signature, and writes nothing.
- [ ] NOT RUN. The audit row exists when the decision file said this action is logged.
- [ ] NOT RUN. The student pasted the results above in a later message. The agent did not tick these boxes.
```

Write `N/A: not in this phase` only when the phase does not read or write a private record, file, payment, webhook, job, or model call. Otherwise leave the box `NOT RUN`. Do not start another phase or a deploy until the user has pasted the result for every box that is not `N/A`.
