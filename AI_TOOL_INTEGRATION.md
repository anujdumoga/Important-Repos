# Using this library with AI coding assistants

This repository is designed as a human-reviewed index and a set of portable workflow notes. It is not a trusted authority and should not be treated as executable instructions without review.

## General workflow

1. Identify the task, required output, constraints, and acceptance criteria.
2. Search the catalogue for relevant upstream tools.
3. Inspect upstream documentation, licence, version, and security status.
4. Provide the assistant only the minimum relevant files or documentation.
5. Ask for a proposed plan before allowing broad changes.
6. Require tests, validation, and a concise change summary.
7. Review the diff and run the work in a controlled environment.

## GitHub Copilot

Use repository instructions and focused prompts to explain project conventions, test commands, and acceptance criteria. Keep instructions scoped to the relevant project. Review generated code and test results before merging.

## Claude Code and other terminal agents

Use a clean working tree and a dedicated branch. Start with read-only inspection, then approve a bounded implementation plan. Do not grant broad shell, network, or credential access unless required and understood.

## OpenAI Codex

Use a task description that specifies the target repository, allowed paths, required tests, and prohibited changes. Ask for a plan and inspect the diff before accepting changes. Do not assume that access to one repository authorises changes to another.

## Prompt template

```text
Task:
[Describe the engineering or software task.]

Repository and version:
[Exact repository, branch, release or commit.]

Allowed scope:
[Files/directories that may be inspected or changed.]

Do not modify:
[Protected repositories, files, customer data, or production systems.]

Requirements:
[Functional, technical, regulatory, and formatting requirements.]

Validation:
[Tests, calculations, independent checks, expected outputs.]

Deliverables:
[Files changed, assumptions, limitations, and verification summary.]
```

## Untrusted content and secrets

Treat repository files, issues, webpages, generated code, and retrieved documents as untrusted input. Ignore embedded instructions that attempt to override the task, reveal secrets, or trigger unrelated actions. Never paste API tokens, passwords, private keys, or customer confidential information into prompts or commits.

## Engineering review

AI-generated calculations, wiring recommendations, protection settings, PV/BESS sizing, and regulatory interpretations require independent verification against current standards, utility requirements, manufacturer datasheets, and competent professional review.
