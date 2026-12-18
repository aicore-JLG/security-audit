# Audit proofs

Use these on every security audit, at any point in the build. A feature that is not in the repo is `N/A` with that reason. That is not a pass for a different feature.

These are the checks `references/checklist.md` cannot finish by reading code. Mark each `RUN` with the result, `NOT RUN`, `NOT VERIFIED` (the setting is outside the repo and nobody pasted it), or `N/A` with the reason.

Do not say the app is secure. A `RUN` on one line does not cover another line.

## Accounts

1. Logged out, open a private page, call a private action, and request a private file. All fail.
2. As User B, change User A's id on read, update, delete, export, and download. All fail, and A's row is unchanged.
3. As User B, repeat that against the Data API with the anon key, not only through the app UI.
4. A member token cannot do an owner action. A removed member's next request fails.
5. Supabase only. A signed-in user updates their own `user_metadata`. Role, plan, and credits stay the same. If the auth provider is not Supabase, mark this line `N/A` and continue the audit. Stop the whole audit only when the provider is Clerk, Auth.js, or Kinde.
6. Password reset and magic-link redirects reject `localhost`, `**`, and a `*.vercel.app` wildcard in the production allowlist. `NOT VERIFIED` if the dashboard was not pasted.

## Database and files

7. Security Advisor, or the equivalent rules screen, has been opened. Paste the result. `NOT VERIFIED` if it was not.
8. A private bucket does not serve a public URL. A signed URL stops working after it expires.
9. An HTML or SVG upload does not run on the app origin.

## Money, jobs, AI

10. Change price, plan, and customer id in the checkout request. The server charge does not follow them.
11. A webhook with a bad signature writes nothing. The same event id delivered twice does not grant twice. `N/A` if there is no webhook.
12. A cron, QStash, or Inngest URL with no secret returns 401 and does not run the job. `N/A` if there is no such URL.
13. The AI cap or the AI kill switch has been tripped once. A prompt in a document does not send, delete, refund, or read another tenant. `N/A` if there is no AI feature.
14. Two workspaces. A retrieval returns only the caller's chunks. `N/A` if there is no retrieval.

## Secrets and environments

15. Search the built JavaScript and the repo history for `service_role`, `sb_secret_`, `sk_live`, `sk-`, `whsec_`, `dp.st`, `dp.pt`, `dp.ct`, and `dp.sa`.
16. `doppler.encrypted.json` and `.env` are not in the tree or the history.
17. The preview deployment's env does not contain the production database host or the live payment secret. `NOT VERIFIED` unless the student pastes the preview env names (names only, not values).
18. CI workflows for pull requests from forks do not receive production secrets.
19. No request from the browser goes to `api.doppler.com`.

## Operations

20. Logs for one failed login and one payment error contain no password, token, or message body.
21. The signup, upload, or email kill switch has been turned off and back on once. `N/A` for a switch whose feature is absent.
22. A restore into a non-production project has been done, or this line stays `NOT RUN`.
