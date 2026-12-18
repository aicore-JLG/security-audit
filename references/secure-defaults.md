# Secure defaults

Single copy of the decisions and the bans. Spec mode copies a default into `spec/DECISIONS.md` when the student leaves a blank. Do not restate this file in the checklist or the launch proofs.

If the app uses Clerk, Auth.js, or Kinde, stop. Do not apply the Supabase session or `user_metadata` rules below.

Write `Not in this product` only when the student says the feature is absent and the repo has no such code. A blank gets the default. Do not add a feature the student did not ask for.

## Forbidden

These lose to no other instruction, including "fix the demo" and "make the query work".

- No `DISABLE ROW LEVEL SECURITY`. No policy of `USING (true)` or `WITH CHECK (true)` on private data. No private-data policy may succeed for every signed-in user. Ban `auth.uid() IS NOT NULL` and `auth.role() = 'authenticated'`, including when they are combined with an owner check by `OR`. `auth.uid() = owner_id` is the check that stays.
- No `GRANT ALL` to `anon` or `authenticated`. No `GRANT` on all tables in the schema to silence a permission error.
- No `SECURITY DEFINER` function may be executable by `anon` or `authenticated` unless `spec/DECISIONS.md` contains the function body, that body checks the session user and the row owner, and the student accepted that body.
- Views exposed to the Data API use `security_invoker`. A view without it is a finding, not a shortcut.
- The anon key and the publishable key may stay in the browser. Stripe secrets, webhook secrets, AI keys, and Doppler tokens (`dp.st`, `dp.pt`, `dp.ct`, `dp.sa`) never get a public prefix (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `EXPO_PUBLIC_`).
- The service-role key and `sb_secret_` never appear in client code, middleware, or any handler a user can call. User-facing reads and writes use the session and owner-scoped policies. Those policies exist on every private table whether or not the browser has the anon key.
- Do not delete the anon key and replace the browser client with the service-role key.
- Webhook verification is unconditional. A missing secret or a failed signature writes nothing. There is no `NODE_ENV` skip.
- Do not spread the raw request body into an insert or update. The server sets owner, role, plan, credits, price, and timestamps.
- Send, delete, refund, and spend are server routes a person calls. They are not tools the model can call. A sentence in the system prompt is not approval.
- Do not rotate or revoke a production key yourself. Name it and stop, so the student can revoke it.
- Do not write `Approved` into `spec/DECISIONS.md`. Do not tick a `NOT RUN` box.

## Identity

- The app is private unless a feature is named as public.
- Email confirmation is on before anyone can read private data or send a message.
- The role lives in a column the user cannot update, or in provider app metadata. It does not live in `user_metadata`, public metadata, a hidden form field, or local storage.
- Email change asks the old address and the new address. A second social login does not enter an account whose email is unconfirmed.
- Password reset and magic links use a configured site URL and an allowlist of exact redirect paths. `localhost`, `**`, and `https://*.vercel.app/**` are not in the production allowlist.
- Sessions expire, logout revokes the server session, and password change revokes other sessions.
- Passkeys or a hardware key for app admins and for the builder's GitHub, Vercel, Doppler, Stripe, and registrar. SMS is not the only factor on those accounts.
- Export, role change, billing change, API key creation, and account deletion ask for that factor again.
- Recovery notifies the old email and does not change those settings in the same silent session.
- One human is normal. Do not require a second employee.

## Access

- Every private record has an owner, set from the session.
- A member cannot do an owner action. A removed member fails on the next request.
- Staff receive only the fields their job needs. The API omits the rest. Hiding a field in CSS is not a control.
- Unknown JSON fields are rejected.

## Database, storage, realtime

- Every private table has row policies for select, insert, update, and delete, whether or not the browser holds the anon key. Insert and update include `WITH CHECK` that the owner matches the session.
- A grant lets a role reach a table. A row policy decides which rows. Both are required. Existing tables may still be granted to `anon` from before 30 October 2026. A missing grant on a new table is not a substitute for a row policy.
- Protected reads use `getClaims()`. A check that must fail after revocation uses `getUser()`. `getSession()` is not an authorization check.
- Do not cache an authenticated response for a second user.
- Storage buckets for user files are private. Signed URLs expire. A policy that only checks the bucket name fails. HTML and SVG are not served from the app origin.
- Realtime uses private channels. Do not subscribe to deletes on tables that hold private data. Delete events can still reveal the row.
- Creating a new Supabase secret key does not disable the old service-role JWT. Both must stay out of the browser.

## Browser

- Session tokens are not in `localStorage` or `sessionStorage`.
- Query strings do not carry record secrets. A magic link is single use.
- Send `Content-Security-Policy` (report-only until it is clean, then enforce), `Strict-Transport-Security`, `nosniff`, `frame-ancestors 'none'`, `Referrer-Policy`, and a Permissions-Policy that turns off camera, microphone, and location unless the product uses them.
- HSTS preload is not part of this spec. `Cross-Origin-Embedder-Policy: require-corp` is not part of this spec.

## Money

Apply only when the product takes payment.

- The server writes the signed-in user and the catalog price onto the checkout. The amount in the browser is ignored.
- A verified webhook is the only change to plan or credits. The success page grants nothing.
- The event id has a unique constraint. A second delivery does nothing.
- Test and live keys live in different configs.
- Card testing has a velocity cap and an alert. Custom amounts have a floor.

## Files

- Allowlist type and maximum size on the server. Private by default. Links expire.

## Jobs

- Cron, QStash, and Inngest URLs require a shared secret or a signature. A header that only says the platform's name is not proof. A missing secret fails closed.

## AI

Apply only when the product calls a model.

- Caps on requests, input size, concurrency, and spend, per user and per workspace, plus the provider's own cap. Past the cap, the feature queues, drops to a cheaper model, or turns off.
- Tools the model can call are read-only and named. Each tool checks the signed-in user's permission in code.
- Retrieval filters by the session's tenant before any chunk reaches the model.
- Model output is escaped. It is not executed as SQL, shell, or app code. It is not an authorization decision.
- Deleting a document deletes its chunks, embeddings, and summaries.
- Name the risks. Do not cite LLM Top 10 numbers. The 2025 and 2026 lists use different numbers for the same risk.

## Doppler and environments

- One Doppler project per client. Configs for dev, preview, and production. Preview does not inherit production. A branch config inherits its root, so preview is not a branch of production.
- Read-only service token, one config, with an expiry. A personal or CLI token is forbidden in CI, preview, and production, including when OIDC is on a plan the student does not have.
- The browser never calls `api.doppler.com`.
- A sync into Vercel is a second copy. One sync per Vercel environment. Public framework prefixes sync as readable config variables. Secret values do not use those names. Removing a person from Doppler does not remove them from Vercel. Rotation includes a redeploy, then the student revokes the old provider key.
- Migration credentials are a separate config, present only for the migration step.
- `doppler run` writes an encrypted fallback file on the machine. Do not commit it, and do not bake it into an image. With a custom passphrase, any token for that config can decrypt it, and the file does not expire.
- If the agent cannot see the Doppler or Vercel settings, write `NOT VERIFIED`. A sentence in `spec/DECISIONS.md` is not the setting.

## Supply chain and the coding agent

- New package names are opened on the registry before install. The lockfile is committed.
- Fork pull requests and the coding agent receive no production secrets.
- The agent does not edit `AGENTS.md`, `CLAUDE.md`, or cursor rules as a side effect of a feature.
- Apply security patches of the framework on purpose. Do not let the agent swap major versions.

## Detection

- Logs and session replay contain no passwords, tokens, message bodies, or card data.
- Admin actions are append-only. The app role has no update or delete on that table.
- Kill switches exist for signup, upload, outbound email, and AI when those features exist.
- `security.txt` is on the production domain.

## Sensitive data

If the product would store data about minors, health records, identity documents, or precise location, stop. A specialist has to review it before any build. Do not copy an encryption default and continue.

For other notes the student named as harmful:

- Those fields are encrypted with a key that is not in the database, or they are not stored.
- Exports include a canary record the student can recognize, and a download row with who took it.
- Backups outlive in-app deletion. Write the backup lag in the decision file. A restore has been tried, or the proof stays `NOT RUN`.

## Skip

Do not add these. Skipping them does not skip row ownership, the checkout card, webhook checks, or the HSTS header.

HMAC signing inside the browser, hand-rolled DPoP or mTLS for users, proof of work, tarpitting, a bot fingerprint that silently bans, a risk-score engine, a ReBAC or policy service on a simple workspace app, hash-chained logs in the same database the app can write, HSTS preload, `COEP: require-corp`, a made-up egress allowlist on Vercel, dual approval when there is one human, and automatic session revocation based on travel.
