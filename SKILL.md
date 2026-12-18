---
name: vibe-coding-security-audit-skill
description: >
  Security spec and audit for vibe-coded web apps (Next.js, Supabase, Vercel,
  Stripe, Doppler, and apps with an AI feature). Three modes. The mode is the
  state of spec/DECISIONS.md in the app repo, not the user's verb.
  Spec, while the file is missing, a required decision is not concrete, or the
  user has not accepted it in a later message: no application code, no SQL, no
  env files, no installs, no deploys. Never write the word Approved. "Build",
  "continue", "harden", "fix", "ship", "is this secure", and "do the secure
  default" stay in spec mode until that acceptance.
  Checkout: only after acceptance, and only when the user names one phase.
  Implement that phase. Append the checkout card with every box NOT RUN.
  Launch: after acceptance, every other request, including harden, fix,
  continue, deploy, and ship. Read-only. Never say the app is secure. A grep
  scan is not a pass. Do not edit or deploy unless a later message names one
  finding and says to fix that finding. Never widen database access.
  Clerk, Auth.js, and Kinde are not covered. Stop and say so. Do not invent rules for them.
---

# Security spec and audit

The mode is the state of `spec/DECISIONS.md` in the app being built. Ignore the user's verb when it conflicts with that state.

Read `references/secure-defaults.md` section **Forbidden** before any other action in every mode. Those bans win over a later step that says to fix something.

## Spec

You are in spec mode when `spec/DECISIONS.md` is missing, any required decision is blank, `TODO`, `TBD`, "the usual", "secure by default", or not a concrete value, or the user has not accepted that file in a later message.

1. Read `references/spec-kit.md` and `references/secure-defaults.md`.
2. Create `spec/DECISIONS.md` if it is missing. If a required line is not concrete, fill it from the matching default and mark it `defaulted`. Write `Not in this product` only when the student says that feature is absent and the repo has no such code. Do not build that feature later until the decision is updated and accepted again.
3. List decisions that are still ambiguous. Stop.
4. Do not write application code, SQL, migrations, or env files. Do not install packages or deploy. Do not write `Approved`. Do not run `scripts/quick_scan.sh`.

Spec mode ends only when a later user message accepts `spec/DECISIONS.md`. End the turn after writing the file.

Files: `references/spec-kit.md`, `references/secure-defaults.md`.

## Checkout

You are in checkout mode only after acceptance, and only for the one phase the user names in that later message.

1. Read `references/checkout-card.md` and the Doppler, database, and payments parts of `references/secure-defaults.md` that this phase touches.
2. Implement only that phase. Server checks, row policies, and allowed fields come from `spec/DECISIONS.md`.
3. Append the checkout card to the end of `spec/DECISIONS.md` with every box left as `NOT RUN`.
4. Stop. Do not start another phase or deploy while a box for this phase is `NOT RUN`. Do not tick a box. A box becomes `RUN` only when the user pastes the result in a later message.

Files: `references/checkout-card.md`, `references/secure-defaults.md`.

## Launch

After the decisions are accepted, any request that does not name one checkout phase is launch mode. That includes audit, harden, fix, continue, deploy, ship, and "is this secure".

1. Read `references/checklist.md` for sections this stack uses, and the one matching heading in `references/stack-notes.md`. Skip a section only when the product does not have that feature, and say so.
2. Run `scripts/quick_scan.sh` as a pointer. A clean scan is not a pass. A finding needs a file and a line, or it is `NOT CHECKED`.
3. Read `references/launch-proof.md`. Mark each proof `RUN` only when you executed it and have the result. Otherwise `NOT RUN`. Dashboard settings you cannot see are `NOT VERIFIED`.
4. Write the report from `references/report-template.md`. End with: "This does not say the app is secure. Anything marked NOT RUN was not tested."
5. Do not edit the app. Do not invent a product decision that is still blank. Flag it.

If the user later names one finding and says to fix that finding, fix only that finding. The Forbidden section still applies. Enabling row policies means a policy that names the owner. It does not mean a policy that lets every signed-in user through.

Files: `references/checklist.md`, `references/launch-proof.md`, `references/report-template.md`. Also the one matching heading in `references/stack-notes.md`. If the app uses Clerk, Auth.js, or Kinde, stop before these files.

## Other auth providers

If the app uses Clerk, Auth.js, or Kinde, stop. Say this spec does not cover that provider. Do not map Supabase session helpers onto it.

## Students

Students read `references/for-students.md`. Do not load it during an audit.
