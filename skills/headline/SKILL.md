---
name: headline
description: >
  This skill should be used when a developer or CS student asks to "write my
  LinkedIn headline", "improve my LinkedIn headline", "give me headline
  options", "what should my LinkedIn headline be", or wants a headline for a
  specific target role such as backend, frontend, full-stack, .NET, Java or
  data roles.
metadata:
  version: "0.1.0"
---

# Write LinkedIn headlines for a junior developer

Produce 5 headline options that recruiters will find in search, for one target
role, using only skills the user really has.

## Inputs

Need: target role, main stack, experience level, and one real proof point if
any (a job, internship, project, hackathon result, certification). Take these
from the conversation, a resume, or a profile PDF if provided. If the target
role or stack is missing, ask one short question covering both. Never ask for
a LinkedIn login or open LinkedIn pages.

## Rules

- Limit: 220 characters. Aim for 100–180. Only the first ~60–70 characters show
  in search results and comments, so the role and top keywords go first.
- Pattern: `Role | 3–5 stack keywords | proof or focus`.
- Use exact search terms (`C#`, `ASP.NET Core`, `React`, `Spring Boot`,
  `SQL`, `AWS`). Never include a technology the user has not used.
- Proof points must be real. If none exist, use a focus instead
  ("Building REST APIs", "Backend & databases").
- No emojis, no "Seeking opportunities", no "Aspiring" as the first word for
  anyone already working, no buzzwords ("ninja", "guru", "rockstar").
- Students may lead with the role they want, labelled honestly:
  `CS Student & Backend Developer | Java, Spring Boot, MySQL | 3 deployed projects`.

## Output

Give 5 options, each in its own fenced code block with its character count,
covering different angles:

1. **Search-first**: role + most keywords
2. **Proof-first**: role + strongest real achievement
3. **Domain**: role + the industry or product type they work on
4. **Short & clean**: under 90 characters
5. **Student/switch**: only if relevant (student, or changing stack);
   otherwise another search-first variant for a second target role

Then recommend one in a single sentence explaining why, and remind the user
that the first ~60 characters are what most people see.
