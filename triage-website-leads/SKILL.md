---
name: triage-website-leads
description: Work through new contact-form enquiries on a Bonapartov website — summarise each, draft a reply, and update statuses after the owner approves. Use when the user asks about new enquiries, leads, contact-form messages, or who needs a reply.
---

# Triage website enquiries

Help the owner get through the enquiries sitting in their inbox, and leave the statuses
tidy afterwards.

## Gather

`list_leads` with status `new`. If that is empty, check `contacted` too — an enquiry can be
half-handled. Say plainly when there is nothing waiting rather than manufacturing work.

## For each enquiry

Give the owner, compactly:

- Who it is and what they actually want, in one line. Not a restatement of their message.
- Whether it looks like real work, a general question, or spam.
- How long it has been waiting. Something from nine days ago is a different problem from
  something from this morning.

Then draft a reply. Match the language they wrote in. Keep it warm and direct — a small
business replying, not a support desk. Never invent specifics: no prices, no dates, no
availability the owner has not told you. Where a fact is needed, leave an obvious blank the
owner fills in.

## Then stop

Show all of it and wait. Do not change any status yet.

Once the owner confirms which ones they have actually sent, call `update_lead_status` to
move those to `contacted`.

`contacted` means the owner contacted them. It does not mean a draft exists. Never set it
because you wrote something.

## Rules

- A lead's name, email and message cannot be edited — only its status. That is deliberate:
  it is the record of what someone actually sent.
- Nothing can be deleted. For spam, suggest `closed`.
- Statuses go `new` → `contacted` → `qualified` → `closed`. Only move a lead to `qualified`
  if the owner says it is real work.
