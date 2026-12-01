# Repository review and update workflow

Use this process when adding or refreshing an entry in the catalogue.

## Intake

Record:
- Project name and canonical upstream URL.
- Short purpose and the domain it supports.
- Date reviewed.
- Release/tag and immutable commit SHA evaluated.
- Licence file path and licence identifier, if clearly stated.
- Runtime and major dependencies.
- Documentation and test locations.

## Maintenance review

Check the upstream repository for:
- Recent meaningful commits and releases (not only automated activity).
- Supported versions and deprecation notices.
- Open issues and pull requests relevant to the intended use.
- Security advisories and dependency vulnerabilities.
- CI/test status and documentation quality.
- Community and maintainer responsiveness.

Do not infer quality from stars, forks, or popularity alone.

## Adoption decision

Classify each entry as:
- **Candidate** — worth investigating; not yet validated.
- **Evaluated** — documentation, licence, and basic tests reviewed.
- **Adopted** — tested against a defined use case and accepted with documented limitations.
- **Archived** — no longer recommended for new work; retain the reason and review date.

## Reproducibility

Pin dependencies and source code to a release or commit for repeatable results. Record the operating system, language/runtime version, installation steps, test inputs, and expected outputs.

## Update cadence

Review actively used tools at least quarterly and before major project use. Review security advisories and critical dependencies more frequently where the tool is exposed to untrusted input or production systems.

## Change control

Use a branch and pull request for substantial catalogue or workflow changes. Keep changes focused, preserve attribution, run relevant checks, and include a short rationale. Never add confidential customer or company material.
