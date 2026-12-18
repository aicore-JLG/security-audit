# For students

Read this once. Your agent reads `SKILL.md`, not this page.

## What you are handing the agent

A spec, then a build, then a proof. The agent does not get to decide who owns a record, who can change a role, or what a paid user gets. Those lines live in `spec/DECISIONS.md` in your app. You accept that file in a later message. Until you do, the agent is not allowed to write code.

Before the agent writes a new feature, start with: "Do not build yet. Run spec mode."

## When to run the audit

Any point in the build. A new repo, a half-built app, or the day you ship. Say: "Run a security audit. Do not change code."

A missing decision file does not stop the audit. The report lists those unset decisions. A feature you have not built yet is N/A, which is not a pass.

## What this spec covers

1. Identity. Signup, email confirmation, sessions, email changes, social login, redirect URLs.
2. Access. Owner of each record, who can change a role, which fields each role sees.
3. Database. Row policies, grants, views, storage, realtime. Tested with a second account and the public key.
4. Browser. No secret keys in the page, no tokens in local storage, security headers.
5. Payments, when the app takes money. The server sets the price. A verified webhook changes the plan.
6. Files. Private by default, size and type limits, links that expire.
7. AI, when the app calls a model. Spend caps, read-only tools, tenant filter before the model sees data.
8. Jobs and webhooks. A bad or missing signature does no work.
9. Doppler, or whichever secret store you named. Separate dev, preview, and production. Preview does not inherit production. Read-only tokens.
10. Packages and the coding agent. Real packages, a lockfile, no production secrets in the agent.
11. Logs and kill switches. No secrets in logs. A way to turn off signup, email, uploads, and AI.
12. Harmful notes you named. Encryption or not storing the field, an export canary, and the backup lag. Data about minors, health records, identity documents, or precise location stops the build until a specialist reviews it.

The audit walks the 19-section checklist: injection, XSS, CSRF, uploads, broken object access, rate limits, secrets, sessions, server authorization, the database, SSRF, CORS, headers, webhooks, deploy settings, sensitive data, dependencies, AI output, and the smaller items in section 19.

## What it does not cover

Clerk, Auth.js, and Kinde. If you use one of those, stop and say so. Do not let the agent pretend the Supabase rules apply.

It also does not cover a professional pentest, a VPN, or a second company of reviewers. One person is enough. You paste the results. The agent does not tick its own boxes, and a clean scan does not mean the app is safe.

## How you know a check happened

The report says `RUN` and shows what came back, or it says `NOT RUN` or `NOT VERIFIED`. Anything else is unfinished.
