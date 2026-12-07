---
name: build
description: >
  This skill should be used when a junior developer, intern, fresher or computer
  science student asks to "build my LinkedIn profile", "write my LinkedIn profile",
  "create my LinkedIn from my resume", "write my LinkedIn About section",
  "fill in my LinkedIn experience", or "set up LinkedIn for a developer job".
  It writes every profile section as copy-paste-ready text from a resume,
  a LinkedIn profile PDF, a GitHub link, or a short interview.
metadata:
  version: "0.1.0"
---

# Build a LinkedIn profile for a junior developer

Write a complete, copy-paste-ready LinkedIn profile for an early-career developer
(student, fresher, intern, or up to about 3 years of experience). The goal is a
profile that recruiters find in search and that shows real skills, even when the
person has little or no job experience.

Read `references/section-guide.md` before writing. It holds the rules, limits and
patterns for every section. `references/example-output.md` shows the expected
output format.

## Ground rules

- **Never invent facts.** Use only what the user provided. Do not make up
  employers, dates, metrics, user counts, percentages, awards or skills. Where a
  number would make a bullet stronger and none was given, write a clear
  placeholder such as `[add number: e.g. API response time before → after]` and
  list it in "Things to fill in" at the end.
- **Never log in to LinkedIn or scrape it.** If the user gives only a LinkedIn
  profile URL, explain briefly that the plugin does not read LinkedIn pages, and
  ask for one of the inputs below instead.
- **Work only on the user's own profile**, or a profile whose owner shared
  their material for this purpose.
- **Plain text only in the output sections.** LinkedIn does not render Markdown,
  so `**bold**` shows up as asterisks. Use line breaks, `•` bullets and short
  paragraphs. Emojis: none by default.

## Step 1: Collect the input

Accept any of these, in order of preference:

1. **LinkedIn profile PDF** (on their profile: More → Save to PDF). Best for
   rewriting an existing profile.
2. **Resume** (PDF, Word, or pasted text).
3. **GitHub profile or project links / READMEs** the user pastes or attaches.
4. **A short interview** when they have nothing written down.

If no input was provided, ask for it in one short message that names the PDF and
resume options and offers the interview as the fallback.

## Step 2: Fill the gaps in one round of questions

After reading the input, ask only for what is missing, in a single message,
at most 6 questions. Typical gaps:

- **Target role(s)**: e.g. ".NET backend developer", "frontend React developer",
  "Java full-stack", "data engineer". This drives the keywords for everything.
- **Main tech stack** they want to be hired for (vs. things they only tried once).
- **Location and work preference** (city, remote, open to relocate).
- **2–4 best projects**: what it does, their part, tech used, one result or
  thing learned. Ask for a GitHub or live link for each.
- **Experience**: internships, jobs, freelance, open source, teaching
  assistant, hackathons, college clubs.
- **Education and certifications** with years.

If the user says "just use what you have", proceed and mark gaps as
placeholders.

## Step 3: Plan the keywords

Before writing, pick 8–15 recruiter search keywords for the target role from the
user's real stack (e.g. `C#`, `.NET`, `ASP.NET Core`, `Entity Framework`,
`SQL Server`, `REST APIs`, `Azure`, `Git`). Use the exact spelling recruiters
search for. Work these keywords naturally into the headline, About,
experience bullets, projects and skills. Never add a keyword for a technology
the user has not used.

## Step 4: Write every section

Write the sections in the order the user will paste them into LinkedIn:

1. Headline (give 3 options, recommend one)
2. About
3. Experience (one entry per role; title, company, dates, bullets)
4. Projects (LinkedIn has a Projects section; also suggest which to pin in Featured)
5. Education
6. Licenses & certifications
7. Skills (ordered list; mark the top 5 to pin)
8. Featured section suggestions
9. Profile checklist: custom URL suggestion, photo and banner tips,
   Open to Work settings, location field

Follow `references/section-guide.md` for each one.

## Step 5: Check before delivering

- Count characters for the headline, About and each experience description,
  and confirm each is under the limit in the section guide. If a code
  execution tool is available, count with it rather than estimating.
- Re-read every claim against the user's input. Remove anything not supported.
- Check that the target-role keywords appear in the headline, the first 2 lines
  of About, and the skills list.
- Check that no section uses Markdown syntax.

## Step 6: Deliver

Present the result exactly in the layout of `references/example-output.md`:
each section under a heading, the paste-ready text inside a fenced code block
(so it copies cleanly), and the character count after it. End with:

- **Things to fill in**: every placeholder, as a short checklist.
- **Paste order tip**: one line telling them to update the headline and About
  first, since those carry the most weight in search.

When a file-writing tool is available, also save the full profile as
`linkedin-profile.md` in the working folder and say where it is.

Offer one natural next step: a headline variation pass (`headline` skill) or a
launch post about their best project (`post` skill).
