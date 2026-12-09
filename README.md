# Agent Skills

![License](https://img.shields.io/badge/License-MIT-green.svg)
![Agent Skills](https://img.shields.io/badge/Agent-Skills-blue)
![Codex](https://img.shields.io/badge/Codex-Compatible-black)
![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-orange)
![Open Source](https://img.shields.io/badge/Open_Source-Yes-brightgreen)

An open-source collection of reusable AI agent skills for software engineering, code quality, security, compliance, and development workflows.

Designed for Codex, Claude Code, and other compatible AI agents.

---

## Overview

Agent Skills is a growing library of structured, reusable instructions that help AI agents perform specialized software engineering tasks with greater consistency, accuracy, and reliability.

Each skill provides a dedicated workflow, technical instructions, reference materials, and verification guidelines to help developers achieve high-quality results while maintaining control over their projects.

The goal is to transform repetitive engineering tasks into standardized, reusable AI-powered workflows.

---

## Key Features

- Framework-agnostic skills.
- Cross-agent compatibility.
- Structured engineering workflows.
- Evidence-based analysis.
- Progressive disclosure architecture.
- Reusable report templates.
- Official documentation verification.
- Developer-controlled approval workflows where applicable.
- Independent skill installation.
- Open-source and community-driven development.

---

## Available Skills

| Skill | Category | Description | Status |
|---|---|---|---|
| [google-play-compliance](./google-play-compliance/) | Mobile Development & Compliance | Comprehensive Google Play compliance audits, privacy policy reviews, data safety verification, Android release readiness, and approval-based remediation. | Available |

Additional skills will be introduced as the library evolves.

---

## Supported AI Agents

| AI Agent | Invocation Method | Compatibility |
|---|---|---|
| OpenAI Codex | `$skill-name` | Designed for native skills |
| Claude Code | `/skill-name` | Designed for native skills |
| Other AI Agents | `@skill-name` or manual instructions | Agent-dependent |

Compatibility depends on the agent's support for the Agent Skills specification, its available tools, and its configuration.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/devanasly/agent-skills.git
cd agent-skills
```

### 2. Install a Skill

Each skill can be installed independently.

The following examples demonstrate how to install the Google Play Compliance skill.

#### OpenAI Codex

```bash
mkdir -p ~/.agents/skills

cp -R google-play-compliance ~/.agents/skills/
```

#### Claude Code

```bash
mkdir -p ~/.claude/skills

cp -R google-play-compliance ~/.claude/skills/
```

#### Other AI Agents

Copy the desired skill directory into the location supported by your AI agent.

If the agent does not support automatic skill discovery, provide the `SKILL.md` file and its supporting reference files as context.

Consult your agent's official documentation for installation requirements.

---

## Usage

After installing a skill, open your project using your preferred AI agent.

### Codex

```text
@google-play-compliance
```

Example:

```text
@google-play-compliance

Audit this Android application for Google Play Closed Testing.
```

### Claude Code

```text
/google-play-compliance
```

Example:

```text
/google-play-compliance

Review this application for Google Play compliance and identify
all missing requirements before production release.
```

Other Codex clients may use `$google-play-compliance` or the skill picker. The exact discovery and invocation syntax varies by client version and interface.

### Other Compatible Agents

```text
@google-play-compliance
```

Alternatively:

```text
Use the google-play-compliance skill to audit this application.
```

The exact invocation syntax depends on the AI agent.

---

## Featured Skill

### Google Play Compliance

A specialized skill designed to help Android developers prepare their applications for Google Play publication.

#### Supported Technologies

- Flutter
- Native Android
- Kotlin
- Java
- React Native
- Kotlin Multiplatform
- .NET MAUI
- Ionic
- Capacitor
- Other Android-compatible frameworks

#### Core Capabilities

- Google Play policy compliance auditing.
- Privacy Policy validation.
- Terms and Conditions review.
- Account and data deletion verification.
- Data Safety assessment.
- Android permissions auditing.
- Application security assessment.
- Target SDK verification.
- Android App Bundle validation.
- Android compatibility checks.
- Closed Testing readiness.
- Production release readiness.
- Structured compliance reports.
- Approval-based remediation.

#### Workflow

```mermaid
flowchart TD
    A[Application Discovery] --> B[Official Policy Verification]
    B --> C[Compliance Audit]
    C --> D[Audit Report]
    D --> E[Proposed Remediation Plan]
    E --> F{Developer Approval}
    F -->|Approved| G[Implementation]
    F -->|Rejected or Revised| H[Revise Remediation Plan]
    H --> E
    G --> I[Testing and Verification]
    I --> J[Final Release Readiness Report]
```

The skill requires a complete audit coverage matrix, evidence-based findings, and a separate Play Console checklist. It performs an audit before making any project modifications.

Implementation begins only after explicit developer approval.

For detailed documentation, see:

[Google Play Compliance Documentation](./google-play-compliance/README.md)

---

## Repository Structure

```text
agent-skills/
├── README.md
├── google-play-compliance/
│   ├── SKILL.md
│   ├── README.md
│   ├── LICENSE
│   ├── CHANGELOG.md
│   ├── CAPABILITY-PRESERVATION.md
│   ├── references/
│   │   ├── compliance-checklist.md
│   │   ├── official-policy-sources.md
│   │   ├── privacy-policy-standard.md
│   │   ├── terms-and-conditions-standard.md
│   │   ├── account-deletion-standard.md
│   │   ├── data-safety-standard.md
│   │   ├── android-release-standard.md
│   │   ├── testing-requirements.md
│   │   ├── audit-coverage-standard.md
│   │   ├── data-lifecycle-standard.md
│   │   ├── evidence-validation-standard.md
│   │   ├── policy-classification-standard.md
│   │   ├── report-validation-standard.md
│   │   ├── play-console-readiness-standard.md
│   │   └── evaluation-scenarios.md
│   └── templates/
│       ├── audit-report.md
│       ├── remediation-plan.md
│       ├── data-inventory.md
│       ├── final-release-report.md
│       ├── coverage-matrix.md
│       └── play-console-checklist.md
└── ...
```

Each skill is designed to be self-contained and independently reusable.

---

## Skill Architecture

Skills are organized around the Agent Skills specification.

A typical skill may contain:

```text
skill-name/
├── SKILL.md
├── README.md
├── references/
├── templates/
├── scripts/
└── assets/
```

| Component | Purpose |
|---|---|
| `SKILL.md` | Skill metadata, instructions, and execution workflow. |
| `README.md` | Human-readable documentation and usage examples. |
| `references/` | Supporting technical documentation and standards. |
| `templates/` | Reusable reports and structured output templates. |
| `scripts/` | Optional automation and validation scripts. |
| `assets/` | Optional supporting resources. |

Not every skill requires every optional directory.

---

## Design Principles

### Agent Agnostic

Skills should remain independent of specific AI providers whenever possible.

### Reusability

Skills should support multiple projects, architectures, and development environments.

### Progressive Disclosure

Supporting documentation should be loaded only when relevant to the current task, reducing unnecessary context consumption.

### Evidence-Based Engineering

Findings and recommendations should be supported by source code, documentation, runtime verification, or other reliable evidence.

### Human-in-the-Loop

Sensitive or significant project modifications should remain under developer control.

### Maintainability

Skills should be structured, documented, and easy to extend.

### Accuracy

Skills must distinguish verified facts, assumptions, recommendations, and unresolved requirements.

---

## Roadmap

Planned skill categories include:

- [x] Google Play Compliance
- [ ] Code Review
- [ ] Application Security Audit
- [ ] Performance Optimization
- [ ] UI/UX Optimization
- [ ] Clean Architecture
- [ ] Design Patterns
- [ ] API Design and Validation
- [ ] Git Workflow
- [ ] Testing and Quality Assurance
- [ ] Database Design and Optimization
- [ ] CI/CD and Release Engineering
- [ ] Technical Documentation
- [ ] Accessibility Audit

The roadmap is subject to change based on development priorities
and community feedback.

---

## Contributing

Contributions, suggestions, and improvements are welcome.

You can contribute by:

- Reporting issues.
- Suggesting new skills.
- Improving existing instructions.
- Updating technical references.
- Improving documentation.
- Adding verification workflows.
- Improving cross-agent compatibility.
- Submitting new skills.

### Contribution Workflow

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Verify and document your changes.
5. Commit using a descriptive commit message.
6. Open a Pull Request.

Example:

```bash
git checkout -b feat/new-agent-skill
```

```bash
git commit -m "feat: add new agent skill"
```

New skills should include clear metadata, documentation, a structured
workflow, and appropriate verification guidelines.

---

## Security and Responsible Usage

AI-generated findings and modifications must be reviewed by developers.

Before using any skill:

- Review its instructions and supporting files.
- Review any included scripts before executing them.
- Avoid exposing credentials and sensitive information.
- Review proposed modifications before approval.
- Verify generated code and technical recommendations.
- Follow applicable organizational security policies.

Skills are intended to assist developers, not replace professional
engineering judgment.

---

## Disclaimer

This repository provides reusable instructions and workflows for
AI-assisted software engineering.

The results may vary depending on the AI model, available tools,
project configuration, and execution environment.

Compliance-related skills do not guarantee regulatory compliance,
legal compliance, security certification, or approval by third-party
platforms such as Google Play.

Developers remain responsible for reviewing and validating all results.

---

## License

The Google Play Compliance skill is distributed under the MIT License.

See the [LICENSE](./google-play-compliance/LICENSE) file for details.

---

## Author

**Anas Emad Alkhoddar**

Software Developer

- GitHub: [@devanasly](https://github.com/devanasly)

---

## Support the Project

If you find this repository useful:

- Star the repository.
- Share it with other developers.
- Suggest new skills.
- Contribute improvements.

Together, we can build a reliable and reusable ecosystem of AI agent
skills for software engineering.
