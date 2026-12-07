---
name: review
description: >
  This skill should be used when a junior developer or CS student asks to
  "review my LinkedIn profile", "rate my LinkedIn", "what's wrong with my
  LinkedIn", "improve my LinkedIn profile", "audit my profile", or shares a
  LinkedIn profile PDF and asks for feedback. It scores each section against a
  rubric for early-career developers and rewrites the weakest parts.
metadata:
  version: "0.1.0"
---

# Review a junior developer's LinkedIn profile

Score an existing LinkedIn profile section by section, explain the problems
plainly, and rewrite the weakest sections so the user can paste the fixes
straight in.

Read `references/scoring-rubric.md` before scoring.

## Ground rules

- **Input is the user's own profile as a PDF or pasted text.** The PDF comes
  from their profile: More → Save to PDF. If the user gives only a LinkedIn URL,
  explain in one line that the plugin does not open LinkedIn pages, and ask for
  the PDF or a paste instead. Never log in to LinkedIn or scrape it.
- **Be honest and specific.** Name the real problems. Do not inflate scores to
  be encouraging; a junior profile scoring 45/100 is normal and fixable.
- **Never invent facts in rewrites.** Use only what is in the profile or what
  the user adds. Use `[add …]` placeholders for missing numbers or links.
- **Plain text in rewrites.** No Markdown inside the paste-ready blocks.
- **Note what the PDF cannot show.** The profile PDF usually leaves out the
  photo, banner, Featured section, Open to Work setting and activity. For any of
  these missing from the input, mark it "not checked" and give a one-line checklist item for each instead of a score.

## Steps

1. **Read the profile.** Extract each section: headline, About, experience,
   projects, education, certifications, skills, contact/URL.
2. **Find the target role.** Infer it from the headline and experience, then
   confirm in one short question if it is unclear, because every score depends
   on it. If the user does not answer, state the assumed role at the top.
3. **Score** each section with the rubric. Total out of 100.
4. **Report** in this order:
   - **Score: N/100** and a one-sentence verdict.
   - **Top 3 fixes**, ranked by impact on recruiter search and first
     impression. One or two lines each.
   - **Section scores** table: section, score / max, the main issue in one line.
   - **Keyword check**: 8–15 search terms for the target role; mark which are
     present (✓) and missing (✗). Only suggest adding a missing term if the
     profile shows the user has used that technology; otherwise list it as
     "worth learning for this role" separately.
   - **Rewrites**: paste-ready versions of the headline (2 options) and every
     section that scored under 60% of its max, each in a fenced code block with
     its character count.
   - **Not checked from PDF**: photo, banner, Featured, Open to Work, activity,
     each with one-line advice.
5. **Offer the next step**: a full rebuild with the `build` skill if the score
   is under 50, otherwise a project post with the `post` skill.

When a file-writing tool is available, also save the review as
`linkedin-review.md` in the working folder.
