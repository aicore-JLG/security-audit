---
name: vibe-coding-security-audit-skill
description: >
  Security audit for vibe-coded web apps (Next.js, Supabase, Vercel, Stripe,
  Doppler, and apps with an AI feature). Run it at any point in the build: a
  new repo, a half-built app, or a pre-launch check.
  Audit, when the user asks for a security audit, a security check, whether
  the app is safe, or to harden, ship, or deploy: read-only, even if
  spec/DECISIONS.md is missing or not accepted. Missing decisions are
  findings. A feature that is not in the repo is N/A, not a pass. Never say
  the app is secure. Do not edit or deploy.
  Spec, when the user says "run spec mode", or asks to build, add, or
  continue a feature, and spec/DECISIONS.md is missing, not concrete, or not
  accepted in a later message: no application code, SQL, env files, installs,
  or deploys. Never write Approved.
  Checkout: only after that acceptance, and only when the user asks to
  implement one named phase and does not ask to audit, harden, ship, or
  deploy. Append the checkout card with every box NOT RUN.
  Fix only when a later message names one finding. Never widen database
  access. Clerk, Auth.js, and Kinde are not covered. Stop and say so.
---

# Security audit

Run the audit at any point in the build. The audit does not wait for `spec/DECISIONS.md`.

Read `references/secure-defaults.md` section **Forbidden** before any other action. Those bans win over a later step that says to fix something.

## Audit

You are in audit mode when the user asks for a security audit, a security review, a security check, whether the app is safe, or to harden, ship, or deploy. Do this on a new repo, a half-built app, or a finished app. Do this when `spec/DECISIONS.md` is missing or not accepted.

1. Read `references/checklist.md` for sections this stack uses, and the one matching heading in `references/stack-notes.md`. Skip a section only when the product does not have that feature, and say so.
2. Run `scripts/quick_scan.sh` as a pointer. A clean scan is not a pass. A finding needs a file and a line, or it is `NOT CHECKED`.
3. Read `references/launch-proof.md`. Mark each proof `RUN` only when you executed it and have the result. Otherwise `NOT RUN`. Dashboard settings you cannot see are `NOT VERIFIED`. A feature that is not in the repo is `N/A` with that reason. `N/A` on one line is not a pass on another.
4. If `spec/DECISIONS.md` is missing, or a required decision is blank, `TODO`, `TBD`, "the usual", "secure by default", or not accepted, report those unset decisions as findings. Do not write or rewrite that file during an audit.
5. Write the report from `references/report-template.md`. End with: "This does not say the app is secure. Anything marked NOT RUN was not tested."
6. Do not edit the app. Do not deploy. Do not build a feature in the same turn. If the same message also asks you to fix or to keep building, write the report and stop.

Files: `references/checklist.md`, `references/launch-proof.md`, `references/report-template.md`. Also the one matching heading in `references/stack-notes.md`. If the app uses Clerk, Auth.js, or Kinde, stop before these files.

## Spec

You are in spec mode when the user says "run spec mode", or asks to build, add, or continue a feature, and `spec/DECISIONS.md` is missing, a required decision is not concrete, or the user has not accepted that file in a later message. "Do not build yet" still starts spec mode. An audit request is never spec mode.

1. Read `references/spec-kit.md` and `references/secure-defaults.md`.
2. Create `spec/DECISIONS.md` if it is missing. If a required line is not concrete, fill it from the matching default and mark it `defaulted`. Write `Not in this product` only when the student says that feature is absent and the repo has no such code. Do not build that feature later until the decision is updated and accepted again.
3. List decisions that are still ambiguous. Stop.
4. Do not write application code, SQL, migrations, or env files. Do not install packages or deploy. Do not write `Approved`. Do not run `scripts/quick_scan.sh`.

Spec mode ends only when a later user message accepts `spec/DECISIONS.md`. End the turn after writing the file.

Files: `references/spec-kit.md`, `references/secure-defaults.md`.

## Checkout

You are in checkout mode only after acceptance, and only when the user asks to implement one named phase. Harden, ship, deploy, and a security audit do not enter checkout, even in the message that accepts `spec/DECISIONS.md`.

1. Read `references/checkout-card.md` and the Doppler, database, and payments parts of `references/secure-defaults.md` that this phase touches.
2. Implement only that phase. Server checks, row policies, and allowed fields come from `spec/DECISIONS.md`.
3. Append the checkout card to the end of `spec/DECISIONS.md` with every box left as `NOT RUN`.
4. Stop. Do not start another phase or deploy while a box for this phase is `NOT RUN`. Do not tick a box. A box becomes `RUN` only when the user pastes the result in a later message.

Files: `references/checkout-card.md`, `references/secure-defaults.md`.

## One finding

When a later message names one finding and says to fix that finding, fix only that finding. If it does not name one finding, do not edit. Run the audit instead. The Forbidden section still applies. Enabling row policies means a policy that names the owner. It does not mean a policy that lets every signed-in user through. If the fix needs a product decision that is still blank, stop and flag it. Do not invent the owner, the role, the price, or the plan.

## Other auth providers

If the app uses Clerk, Auth.js, or Kinde, stop. Say this spec does not cover that provider. Do not map Supabase session helpers onto it.

## Students

Students read `references/for-students.md`. Do not load it during an audit.
