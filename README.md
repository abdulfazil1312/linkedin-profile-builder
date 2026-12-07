# LinkedIn Profile Builder by Abdul Fazil

> **Unofficial.** This is an independent, community-made plugin by Abdul Fazil.
> It is not made, endorsed or sponsored by LinkedIn Corporation. LinkedIn is a
> trademark of LinkedIn Corporation.

A Claude plugin that helps **junior developers and computer science students**
build a LinkedIn profile that recruiters actually find, and turn their projects
into posts.

Give it your resume or your LinkedIn profile PDF, answer a few questions, and get
every profile section as copy-paste-ready text.

## What it does

| Skill | Command (Claude Code) | What you get |
|---|---|---|
| Build | `/linkedin-profile-builder:build` | A full profile: 3 headline options, About, experience, projects, education, certifications, skills, Featured ideas and a setup checklist |
| Review | `/linkedin-profile-builder:review` | A score out of 100, top 3 fixes, a keyword check for your target role, and rewrites of the weak sections |
| Headline | `/linkedin-profile-builder:headline` | 5 headline options for a target role, with character counts |
| Post | `/linkedin-profile-builder:post` | 2 versions of a LinkedIn post about a project, job, certificate or hackathon |

On claude.ai and in the Claude desktop app, just ask in plain words, for example
"build my LinkedIn profile from this resume" or "review my LinkedIn", and the
matching skill runs.

## What to give it

The plugin never logs in to LinkedIn and never reads LinkedIn pages. That keeps
your account safe: LinkedIn's User Agreement does not allow bots or scraping.
Instead, give it one of these:

1. **Your LinkedIn profile PDF**: on your profile, click **More → Save to PDF**.
2. **Your resume**: PDF, Word or pasted text.
3. **Your GitHub links or project READMEs**.
4. **Nothing**: it will interview you with a few short questions.

## How it writes

- **No made-up facts.** It only uses what you give it. Where a number would help,
  it leaves a placeholder like `[add number]` and lists them all at the end.
- **Plain text.** LinkedIn doesn't support Markdown, so output is ready to paste.
- **Character limits checked**: headline 220, About 2,600, each experience
  description 2,000, posts 3,000.
- **Recruiter keywords** for your target role, using only skills you really have.

## Install

**Claude Code**, from this repository:

```
claude plugin marketplace add abdulfazil1312/linkedin-profile-builder
claude plugin install linkedin-profile-builder@abdulfazil-plugins
```

**Try it without installing:**

```
claude --plugin-dir ./linkedin-profile-builder
```

## Privacy

Your resume and profile stay in your Claude conversation. The plugin has no
servers, no connectors and no tracking. See the [Privacy Policy](PRIVACY.md)
for details.

## License

MIT
