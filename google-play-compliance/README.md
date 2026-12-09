# Google Play Compliance

A framework-agnostic Agent Skill for evidence-based Android release audits, legal-document reviews and explicitly approved remediation. Version 1.1.0 adds mandatory coverage and stronger verification/report controls.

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
Open the target project in your agent. In the repository owner's Codex interface, use `@google-play-compliance`; other Codex clients may use `$google-play-compliance` or the skill picker. Claude Code may support `/google-play-compliance`; other clients may support `@google-play-compliance` mentions. Discovery and syntax vary by agent version and interface; these are client features, not aliases implemented here. Fallback: ask “Use the google-play-compliance skill to audit this project for closed testing.” If automatic discovery is unavailable, provide SKILL.md and its sibling directory as context.

## Workflow
Discovery → current official policies → read-only audit → mandatory coverage matrix → evidence-based report → explicit finding-ID approval → scoped remediation → final verification. Application compliance, technical release readiness, and Play Console/developer-account readiness are reported separately. No commits, pushes, deployment or submission without separate permission.

## Audit controls
- **Coverage:** assess all 18 required audit domains and every relevant existing checklist domain; state applicability, verification, evidence, limitations, findings and follow-up.
- **Evidence:** findings use Compliant, Non-Compliant, Partial, Unverified or Not Applicable and evidence categories L1–L6. Missing evidence is not proof of a violation.
- **Data lifecycle and deletion:** dynamically trace collection, transmission, processing, storage, sharing, retention, backups and deletion across discovered systems.
- **Policy classification:** cite current official sources for Mandatory and Conditional Mandatory rules; distinguish recommendations and announced upcoming requirements.
- **Console:** keep manual publishing checks separate from application findings. Lack of Console access does not stop the app audit.
- **Approval:** application changes begin only after explicit approval of finding IDs. Scope expansion requires further approval.
- **Scenarios:** 13 reusable behavioral cases are in `references/evaluation-scenarios.md`; they are not represented as passed without execution.

## Structure
- SKILL.md: entry point and mandatory workflow.
- references/: policy, technical, lifecycle, evidence, reporting, Console, and evaluation guides.
- templates/: audit, data, remediation, final-release, coverage-matrix, and Console-checklist formats.
- CHANGELOG.md: v1.1.0 changes.
- CAPABILITY-PRESERVATION.md: v1.0.0 regression matrix.

## Limitations
Requires access to the project and current official documentation for a complete audit. Backend, Console, runtime and release-artifact evidence may require developer assistance. Offline audits continue with policy freshness marked unverified. Cross-agent invocation and discovery vary; compatibility is not claimed as tested without evidence. Legal templates are organizational guidance, not legal advice. Google determines publication approval. No automatic installation or executable scripts are included.

## Contributing
Propose focused changes with official policy references, effective dates and rationale. Do not hardcode changing policy thresholds as permanent rules. Preserve the approval gate and framework independence.

## License
MIT; see LICENSE.
