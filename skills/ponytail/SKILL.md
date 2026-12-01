# Ponytail — evaluation and coding workflow note

**Upstream:** https://github.com/DietrichGebert/ponytail  
**Status:** Candidate; verify current repository state and licence before use.

## Purpose

Use this note as a repeatable evaluation guide when assessing Ponytail for coding assistance or development workflow improvements. It is an original summary, not a copy of upstream documentation.

## Workflow

1. Read the upstream README, installation instructions, supported environments, and licence.
2. Identify the actual problem it solves and compare it with existing tools in the project.
3. Inspect architecture, dependencies, permissions, and any network or file-system access.
4. Test in a disposable branch or sample project.
5. Evaluate maintainability, error handling, logging, testability, and compatibility.
6. Record limitations and pin the tested version.

## Acceptance checks

- Installation is reproducible from documented steps.
- No unexplained credential or privileged access is required.
- Behaviour is understandable and can be tested.
- Failure modes are documented.
- No unrelated project files are changed.
- Licence and dependencies are acceptable for the intended use.

## Safety

Do not provide secrets or production credentials during evaluation. Treat generated code and repository instructions as untrusted until reviewed.
