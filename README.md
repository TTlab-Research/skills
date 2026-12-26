# TTlab® skills

Public skills for Claude Code and Codex, in the open [Agent Skills](https://agentskills.io/specification) format.

| Plugin | What it does |
|---|---|
| [cv](plugins/cv/README.md) | creates and updates a CV in Markdown, in one or more languages, with a register of the evidence; prepares a tailored CV and a cover letter for a job posting |

## Install

### Claude Code

```
/plugin marketplace add TTlab-Research/skills
/plugin install cv@ttlab-skills
```

Automatic updates are off by default for third-party marketplaces. To get a new version, run
`/plugin marketplace update ttlab-skills`.

### Codex

Copy the folder `plugins/cv/skills/cv` into `~/.agents/skills`, then call it with `$cv`. Not tested in Codex yet.

## Versions

Each skill has its own version and its own release. Tags have the form `<plugin>--v<version>`, for example `cv--v1.0.0`, and versions follow
[Semantic Versioning](https://semver.org).

## Author

Franco Tampieri, [TTlab®](https://ttlab.it)

## Licence

[MIT](LICENSE)
