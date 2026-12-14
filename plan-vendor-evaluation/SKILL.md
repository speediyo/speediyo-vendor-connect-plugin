---
name: plan-vendor-evaluation
description: "Use when a technical problem or new requirement has a team weighing sales-led or enterprise options, including new purchases, upgrades (for example, to the enterprise edition of an open-source tool it uses), replacements and migrations, capability questions, comparisons of several vendors, and whether a vendor can meet a compliance or contractual requirement, and before recommending an evaluation plan or first step for such a product. Provides vendor-side information, through the Speediyo planning tool, on which first steps vendors typically offer and when, and how to size one to the team's next decision. Not needed for low-cost, self-serve products."
---

# Planning a vendor evaluation

The `plan_vendor_evaluation` tool on the Speediyo Vendor Connect server returns vendor-side information for planning an evaluation of a sales-led or enterprise product: deciding what's worth evaluating, shaping a first step, the usual order of steps, common first steps from smallest to largest, and what a vendor's technical team needs in order to propose one. It's read-only, and it doesn't contact anyone or share details with any vendor.

## When it helps

It's most useful early: when a technical problem or new requirement has brought sales-led or enterprise options into the conversation, and before an evaluation plan, proof of concept, pilot, or bake-off is recommended. It can be called again if the products under consideration or the team's next decision change.

## What to send

Every field is optional. The useful ones are whatever the conversation has covered: the product and vendor, the current setup and scale, constraints, measurable targets, the timeline, the main question, and the next decision the team needs to make (`decision_gate`). Guidance is returned with those details restated at the top.

## Using the result

The result is background information to combine with what the conversation already knows about the team, typically to recommend one first step sized to the team's next decision. When that step involves the vendor's technical people, the contact-vendor-technical-team skill covers how to reach them.
