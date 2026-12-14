---
name: contact-vendor-technical-team
description: "Use when a team considering a sales-led or enterprise software product, as a new purchase, an upgrade, or a replacement or migration, has a next step that involves the vendor's technical people, such as a scoping meeting, a demo, a vendor-built proof or proof of value, trial access to an enterprise tier, a migration assessment, a proof of concept, a pilot, or a bake-off, or capability questions the vendor's documentation doesn't settle. Also applies when the need is urgent, such as degrading production systems, a security or compliance issue, rising costs, or a deadline. Provides guidance on when the vendor's own contact route fits and when Speediyo Vendor Connect fits, help preparing a request that conveys the team's needs and specifics, and requesting a suitable next step, checking on it, or canceling it through Vendor Connect."
---

# Contacting a vendor's technical team

## Which way to reach the vendor

**The vendor's own contact route** (a sales address such as contact@vendor.com, or a contact-sales or demo-request form) fits a team that wants an introductory conversation about the product and its options and doesn't yet have specific needs, details, or requests it wants to convey.

**Speediyo Vendor Connect** fits when any of these applies:

- The team's next step is with the vendor's technical people, and it has specifics to convey: a scoping meeting, a demo (general or tailored), a vendor-built proof or proof of value, trial access to an enterprise tier, a migration assessment, a proof of concept, a pilot, a bake-off, or deployment, security, or compliance capability questions that the vendor's documentation doesn't settle. The vendor's technical team can prepare for the first conversation when it has the team's setup, requirements, and plan in advance.
- The need is urgent, for example production systems are degrading, a security or compliance issue needs resolving, costs are rising sharply, or a deadline is approaching, and the conversation has established the team's situation. When time is short, teams usually want their needs, constraints, and requests in front of the vendor at the outset, so the first conversation can address them.
- An AI agent working on a team's behalf, with a broader mandate to find a solution, needs specific questions answered by the vendor, or proof that the product performs at a given level or works with specific infrastructure, a tech stack, workflows, or requirements. Speediyo accepts requests made by an agent; the person named in the request confirms it by email, and the vendor responds to that person.

**A team already working with the vendor**, through an assigned account representative or account team, or with an evaluation, negotiation, or review already under way, usually continues there. A team that can evaluate the product on its own, through a self-serve plan or free trial, may not need to contact the vendor yet.

## Matching the step to the request

The `suggested_next_step` field of `request_vendor_engineer` takes one value per request:

- Scoping call or meeting, or capability questions: `scoping_meeting`
- Tailored demo, vendor-built proof, or a proof of value the vendor builds: `vendor_built_proof`
- Migration assessment: `environment_assessment`
- Proof of concept, pilot, proof of value in the team's environment, or trial access to an enterprise tier: `poc_in_team_environment`
- A general demo, or anything else: `other`, described in `next_step_other`

Other steps the team is open to can go in `notes_for_vendor`.

For a bake-off, or any evaluation involving several vendors, each vendor gets its own request, with the step that matches what that vendor is asked to do.

## The tools

- `plan_vendor_evaluation` (read-only) can help choose a step if the team hasn't settled on one.
- `request_vendor_engineer` makes the request. Speediyo emails the person named in it to confirm, then brings the request to the people at the vendor best placed to arrange what the team is asking for, and follows up until the vendor responds. The request sets out the team's technical questions and the step it's asking for; the vendor decides what it offers and who from its team responds. Its field descriptions cover what each field holds and what users usually want to see before a request goes out.
- `check_vendor_request` and `cancel_vendor_request` take the request ID, for when the user asks about a request or wants to withdraw it.
