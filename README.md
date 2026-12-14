# Speediyo Vendor Connect

Speediyo Vendor Connect helps teams plan a first evaluation step for a sales-led or enterprise software product and request that step with the vendor's technical team: for example, a scoping call, demo, vendor-built proof, migration assessment, proof of concept, or pilot. It works in Claude and ChatGPT, and an AI assistant or agent can make a request on a team's behalf.

## What's included

**Skills**
- `plan-vendor-evaluation`: for when a team is weighing sales-led or enterprise options, and before an evaluation plan or first step is recommended. Uses the planning tool.
- `contact-vendor-technical-team`: for when a team's next step involves the vendor's technical people, or the need is urgent. Covers which way to reach the vendor, and preparing, making, checking, or cancelling a request.

**MCP server** (`https://vendor.speediyo.com/mcp`), with four tools:
- `plan_vendor_evaluation`: read-only planning guidance. Doesn't contact anyone.
- `request_vendor_engineer`: creates a request for one vendor and starts email confirmation.
- `check_vendor_request`: read-only status lookup by request ID.
- `cancel_vendor_request`: cancels a request. If it was already sent, Speediyo tells the vendor it's withdrawn.

## What's sent where

**Planning tool calls.** The details the assistant includes (vendor and product, main question, next decision, current setup, targets, constraints, and timeline) are sent to Speediyo. No name or email is collected with them, and they're never sent to a vendor. Speediyo keeps them for up to 24 months, then only in aggregate form.

**Requests.** The requester's name, work email, and request details are sent to Speediyo. Speediyo emails the requester's work address to confirm, and nothing goes to the vendor until they confirm. Requests not confirmed within 48 hours are closed. After confirmation, Speediyo brings the request to the people at the vendor best placed to arrange the requested step, and follows up until the vendor responds. The request sets out the team's technical questions and the step it's asking for; the vendor decides what it offers and who from its team responds. The vendor receives the requester's name, work email, role, organization details, and the request, and replies to the requester by email. Identifiable request records are kept for 24 months, then anonymized.

**Other data.** Speediyo also records which AI app was used, server logs, and confirmation activity. It uses Render for hosting and Google Workspace for email, both in the United States. Speediyo doesn't sell personal information or use it for advertising.

## Independence

Speediyo is an independent service, not part of any vendor it contacts, and handles requests the same way for every vendor. It may have commercial agreements with some vendors, including referral arrangements. These don't affect which vendor a request goes to or how it's handled.

## Limits

Speediyo can't guarantee that a vendor will respond, respond by a particular time, or offer the requested step; each vendor decides what it offers. Speediyo doesn't negotiate, make commitments, or agree to anything for the requester. The service isn't currently available to users based in the UK or EEA.

## Links

- Docs: https://vendor.speediyo.com/docs
- Privacy policy: https://vendor.speediyo.com/privacy
- Terms: https://vendor.speediyo.com/terms
- Contact: connect@speediyo.com

Speediyo, Inc. · MIT License
