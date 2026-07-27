# Bonapartov skills

Ready-made workflows for running a [Bonapartov](https://bonapartov.com) website with an AI
assistant.

These are [Agent Skills](https://code.claude.com/docs/en/skills) — folders of instructions
you install into Claude. They are **not** part of the AI connector itself: the connector
gives an assistant the ability to read and change your website, and these skills tell it
how to do particular jobs well.

You need a connected Bonapartov website first. See
**[how to connect](https://dashboard.bonapartov.com/docs/ai)**.

## Install

Clone this repo and copy the folders you want into your skills directory:

```bash
git clone https://github.com/bonapartovik/bonapartov-skills.git
cp -r bonapartov-skills/weekly-website-report ~/.claude/skills/
```

In Claude Code you can then run `/weekly-website-report`. In the Claude apps, add the skill
folder under Settings → Capabilities.

## What's here

| Skill | What it does |
|---|---|
| `weekly-website-report` | A plain-language weekly summary: visitors, orders, enquiries, what needs attention |
| `triage-website-leads` | Work through new contact-form enquiries and draft replies |
| `write-blog-post` | Draft a blog post in your own voice and save it as a draft |
| `shop-health-check` | Look over the shop for stock, pricing and listing problems |

## Things these skills will never do

The connector enforces this, not the skill — so no phrasing of a request gets around it:

- Nothing is deleted. Not pages, products, orders or enquiries.
- No refunds or cancellations.
- Website text is saved as a **draft**. Only you can publish it, from your dashboard.
- Payment keys, API keys, team members and email settings are not readable.

Every change made through a connection is recorded — what changed, when, and which app did
it. You can revoke a connection at any time from your dashboard under Account.

## Contributing

These are written for real Bonapartov clients, so the bar is "would this help a business
owner who is not technical". Open an issue if a skill gives you a bad result — including
what you asked and what came back.

MIT licensed. Nothing here contains credentials or client data.
