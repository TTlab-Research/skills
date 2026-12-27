# cv

Creates and updates a curriculum vitae in Markdown, in one or more languages, and keeps a register of where every entry comes from and what
proves it. From a job posting it prepares a tailored CV and a cover letter or email. It is for people
who keep their CV as text files and work with an AI agent.

## Install

### Claude Code

```
/plugin marketplace add TTlab-Research/skills
/plugin install cv@ttlab-skills
```

Then open a new session. If another command is already called `cv`, use the full name `/cv:cv`.

Without the plugin, copy the folder `plugins/cv/skills/cv` into `~/.claude/skills`, or into the `skills` folder of `CLAUDE_CONFIG_DIR` if you
set it.

### Codex

Copy the folder `plugins/cv/skills/cv` into `~/.agents/skills`, then call it with `$cv`. Not tested in Codex yet.

The examples below use the Claude Code form, `/cv`: in Codex write `$cv` instead.

## Your first CV

Have ready an old CV, or a list of jobs, qualifications and certifications with their dates. Then write:

```
/cv compile in English. Folder: ./profile/cv, source: ./old-cv.txt
```

You get a draft of the CV, the register `control.md`, and a list of questions about whatever is missing or does not add up. For example, from
an old CV claiming 15 years of experience with a first job in 2015:

> The source claims 15 years, but the earliest date is 03/2015, about 11 years and 9 months.

Your answers go into the files and are recorded in `control.md`, so the same question is not asked again.

## Add a language

```
/cv compile in French. Folder: ./profile/cv
```

The existing CV is translated entry by entry into `cv.fr.md`; the other files stay as they are. You get a list of translation doubts, such as
a diploma with no official equivalent. Have someone who knows the language read the result.

## Update

To add something you already know:

```
/cv update add certification "Scale calibration", Ente Finto, issued 11/2026. Folder: ./profile/cv
```

To look for news in a file:

```
/cv update. Folder: ./profile/cv, source: ./Positions.csv
```

Both forms show the changes first and write only what you approve. With a file, you may see:

| Found in the source | What you see |
|---|---|
| "Laboratori Prova SpA, Quality Manager", already in the CV as "Laboratori Prova S.p.A., Responsabile qualità" | recognised as the same entry |
| an end date of 12/2018 where the CV says 06/2019 | a contradiction: you choose |
| a teaching activity that is not in the CV | a new entry to approve |

Changes are made in every language at once.

## Apply for a job

```
/cv apply. Folder: ./profile/cv, posting: ./posting.txt
```

You first get a table with what the posting asks for and which entry of your CV covers it, or "missing". There is no score. Then you are asked
why you are interested in that company, how to treat what is missing, and whether you want a letter or a short email. The files go into
`applications/<company>-<role>/`.

The tailored CV reorders and selects what is already in your CV: dates, roles and figures stay the same and no experience is removed. Only
entries you have ticked are used. Nothing is sent: read both files before you use them.

## Write a letter or an email

Copy the job posting, or the request of a client, and paste it after the command:

```
/cv letter
We are looking for a quality manager for our laboratory in Bologna. Requirements: ...
```

You see which entries of your CV cover each requirement, then you are asked what the CV cannot say: letter or email, why you are interested,
how to treat what is missing. If you already know, write it: `/cv letter email, for a client`. A file or a link works too, and without a posting
it is enough to say the company, the role and what it needs.

| For | The text |
|---|---|
| an employer | applies for the post, with your two strongest matches |
| a client | starts from their need, says what similar work you have done, proposes a meeting |

The CV folder is found on its own if it is the current folder or its `cv/` subfolder; otherwise name it. Only the letter or the email is
written: for a tailored CV to attach, use `/cv apply`.

## The files

| File | Content |
|---|---|
| `cv.<code>.md` | the CV, one file per language: `cv.en.md`, `cv.it.md` |
| `control.md` | the register: one line per entry, with origin, evidence, notes and a checkbox. Internal, never sent |

An entry in `control.md` looks like this:

```markdown
- [ ] **EXP-02** Officine Esempio S.r.l., Bologna · Laboratory technician · 03/2015 – 06/2019
    - Origin: old-cv.txt, 2026-12-26
    - Evidence: to be provided
    - Note: none
```

Tick the box yourself when the evidence exists, the dates are right and the entry can be shown to others. The agent never ticks it, and
unticks it if the entry changes later.

## Sources

An existing CV, certificates, letters, lists, your own answers, and your LinkedIn data. The skill does not read LinkedIn pages, because the
user agreement forbids automated access. Download your data instead, from a computer: Settings & Privacy, Data privacy, "Download your data".
Positions, Education, Skills and Certifications are enough.

## Send the CV

Ask for a copy to send and say where to save it: without a preference it goes into a `to-send/` subfolder. Entries you have not ticked,
skills and languages included, are left out of the copy, and you are told which ones. The originals do not change.
Exporting to PDF is not included: use your editor or a converter.

## Personal data

The skill reads the CV folder and the sources you name. In a LinkedIn export it opens only the categories listed above, not messages or
connections.

The CV folder contains personal data: do not put it in a public repository.

These are instructions to the agent, not a technical block. Whatever the agent reads is sent to the provider of the model you use.

## Known limits

- The skill does not verify that a certificate is genuine or that a statement is true.
- The privacy statement at the end of the template is the Italian one. For a CV used elsewhere, the skill asks whether to keep or remove it.
- `control.md` is written in your language, not in the language of the CV.

The full rules are in [SKILL.md](skills/cv/SKILL.md).
