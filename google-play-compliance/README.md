# Google Play Compliance

A framework-agnostic Agent Skill for evidence-based Android release audits, legal-document reviews and explicitly approved remediation.

## Install
Clone or download this directory. Keep SKILL.md, references/ and templates/ together. Copy the directory into your agent's supported skills location. Common user-level locations include `~/.agents/skills/` (Codex and compatible agents) and `~/.claude/skills/` (Claude Code). Check your installed agent version's documentation; locations and discovery behavior may vary. Restart or reload skills if necessary.

Example from the parent directory on macOS/Linux:

```sh
mkdir -p ~/.agents/skills
cp -R google-play-compliance ~/.agents/skills/
mkdir -p ~/.claude/skills
cp -R google-play-compliance ~/.claude/skills/
```

On Windows PowerShell, use `New-Item -ItemType Directory -Force` and `Copy-Item -Recurse` with the corresponding agent directory under `$HOME`.

## Invoke
Open the target project in your agent. Depending on the client, select the skill in its skill picker, use `$google-play-compliance` (Codex), `/google-play-compliance` (Claude Code), or `@google-play-compliance` where skill mentions are supported. These are client-specific, not aliases implemented by this repository. Fallback: ask “Use the google-play-compliance skill to audit this project for closed testing.” If automatic discovery is unavailable, provide SKILL.md and its sibling directory as context.

## Workflow
Discovery → current official policies → read-only audit → evidence-based report → explicit approval → scoped remediation → verification. No commits, pushes, deployment or submission without separate permission.

## Structure
- SKILL.md: entry point and mandatory workflow.
- references/: eight policy and technical guides.
- templates/: four report templates.

## Limitations
Requires access to the project and current official documentation for a complete audit. Backend, Console and runtime evidence may require developer assistance. Legal templates are organizational guidance, not legal advice. Google determines publication approval. No automatic installation or executable scripts are included.

## Contributing
Propose focused changes with official policy references, effective dates and rationale. Do not hardcode changing policy thresholds as permanent rules. Preserve the approval gate and framework independence.

## License
MIT; see LICENSE.
