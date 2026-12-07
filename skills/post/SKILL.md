---
name: post
description: >
  This skill should be used when a developer or CS student asks to "write a
  LinkedIn post about my project", "announce my new job on LinkedIn", "post
  about my certification", "share my hackathon on LinkedIn", "write a LinkedIn
  post about what I learned", or wants to turn a project, internship,
  certificate, open-source contribution or milestone into a LinkedIn post.
metadata:
  version: "0.1.0"
---

# Write a LinkedIn post for a junior developer

Turn something real the user built, learned or achieved into a LinkedIn post
that reads like a developer wrote it, not a marketing team. Posts like this
help juniors show their work to recruiters and get profile visits.

## Inputs

Need: what happened (project, job, certification, hackathon, open-source PR,
lesson learned), the tech involved, one interesting problem or detail, any
real result, and a link if there is one. Take these from the conversation,
a README, a resume or a repo the user shares. If the "interesting detail" is
missing, ask for it in one short question; it is what makes the post worth
reading. Never post to LinkedIn or open LinkedIn pages; the user posts it.

## Rules

- **Never invent results, numbers, users, or praise.** Use `[add …]`
  placeholders for anything missing.
- **Hook in the first ~210 characters**: LinkedIn cuts the post with
  "see more" around there. Open with the problem, a surprising detail, or the
  result. Not "I'm happy to announce" and not "Excited to share".
- **Length**: 700–1,500 characters for most posts (hard limit 3,000).
- **Format**: plain text, short paragraphs of 1–3 lines, `•` or `→` for
  lists. No Markdown. At most 1–2 emojis, only if the user's tone suits it.
- **Show the work**: one concrete technical detail (a bug, a design choice,
  a trade-off) beats a list of 10 technologies.
- **Honest tone**: confident but not boastful; credit teammates and mentors
  by role if the user mentions them (the user can add @-tags themselves).
- **End** with a question to readers or a pointer to the link.
- **Hashtags**: 3–5 relevant ones on the last line (e.g. `#dotnet #csharp
  #webdevelopment`).
- **Links**: suggest putting the GitHub or demo link in the first comment
  if the user prefers, and provide that comment text.

## Output

Give 2 versions, each in a fenced code block with its character count:

1. **Story**: problem → what they built → what they learned → question
2. **Quick update**: 4–6 short lines with bullets, for users who prefer brief

Then list any placeholders to fill in.
