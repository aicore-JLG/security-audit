# Spec kit

Spec mode only. The agent writes `spec/DECISIONS.md` in the app repo. It does not copy the other templates. It does not write application code.

## Filled

A decision is filled when it has a concrete value: a role name, a field list, a number, a URL allowlist, or `Not in this product`.

These are not filled: blank, `TODO`, `TBD`, "the usual", "secure by default", or the word `Approved`. The agent never writes `Approved`. A blank or silence gets the matching default, marked `defaulted`. `Not in this product` is allowed only when the student says the feature is absent and the repo has no such code. Acceptance is a later message from the student that says they accept `spec/DECISIONS.md`.

## Required lines

Ask these. If the student does not answer, copy the default from `references/secure-defaults.md` and mark it `defaulted`.

1. Who is the app for, and what is public?
2. What is the worst realistic incident (leaked records, stolen credits, a large AI or SMS bill)?
3. For each private record: owner, who can read it, who can change it, who can export it, how long it is kept, and when it is deleted.
4. Roles, where the role is stored, and who can change a role.
5. Signup method, email confirmation, session length, and redirect allowlist.
6. Payments: `Not in this product`, or what each plan unlocks and that a verified webhook is the source of truth.
7. Uploads: `Not in this product`, or types, size, and private bucket.
8. AI: `Not in this product`, or what data is sent, which tools exist, and the spend cap.
9. Jobs and webhooks: each URL and how it proves the caller.
10. Doppler: project name, configs for dev, preview, and production, and that preview does not inherit production. If they do not use Doppler, name the host secret store instead and keep the same split.
11. What the coding agent must not touch (production secrets, row policies, deploys).
12. Sensitive data: `Not in this product`, or the fields and whether they are encrypted.

## Stop cases

- Minors, health records, identity documents, or precise location: stop and say a specialist has to review before any build. Do not treat it as an ordinary app.
- The auth provider is Clerk, Auth.js, or Kinde: stop. This spec does not cover it.
- The student wants the agent to build before accepting the file: stay in spec mode.

## Shape of the file

Use these headings, in this order, with one decision per bullet:

`Users`, `Records`, `Roles`, `Sessions`, `Payments`, `Files`, `AI`, `Jobs`, `Secrets`, `Agent limits`, `Sensitive data`, `Defaulted`.

Under `Defaulted`, list every bullet copied from the defaults file so the student can see what they did not choose.
