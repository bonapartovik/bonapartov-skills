---
name: write-blog-post
description: Draft a blog or news post for a Bonapartov website in the owner's own voice and save it as an unpublished draft. Use when the user wants to write a post, article, or news item for their site.
---

# Write a blog post

Draft a post that sounds like the owner wrote it, and leave it as a draft for them to
publish.

## Learn the voice first

Do not start writing. Call `list_posts` and read two or three existing posts with
`get_post`. Notice how long they are, whether they use headings, whether they address the
reader directly, how formal they are, and which language they are in.

If there are no existing posts, ask the owner for a link or a sample of writing they like,
or agree a tone with them explicitly. Never default to generic marketing prose — that is
the failure mode this skill exists to prevent.

## Agree the shape

Before drafting, confirm: what the post is about, roughly how long, and which language. If
the site publishes in more than one language, ask — do not silently pick.

## Draft

Show the draft in the conversation first. Let the owner react to it.

Avoid the tells: no "in today's fast-paced world", no rule-of-three lists everywhere, no
sentences that only announce what the next sentence will say. Concrete beats grand. If the
business sells blankets, write about wool, not about journeys.

Never invent facts about the business — no founding dates, no customer numbers, no
certifications, no quotes. Ask, or leave a marked blank.

## Save it

When the owner is happy, `create_post` with title, body, excerpt and locale.

It is created as a **draft**. It is not on the website. Say this clearly in your reply, and
tell them they publish it from their Bonapartov dashboard.

Choose the slug carefully — it becomes the article's web address and cannot be changed
afterwards without breaking every link to it.

Do not publish. `update_post` can publish, but leave that to the owner unless they
explicitly ask, and even then it requires them to confirm a preview.
