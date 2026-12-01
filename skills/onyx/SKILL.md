# Onyx — platform evaluation note

**Upstream:** https://github.com/onyx-dot-app/onyx  
**Status:** Candidate platform; this is not a standalone portable skill. Verify architecture, licence, and deployment requirements upstream.

## Purpose

Assess Onyx as a search and assistant platform for internal knowledge retrieval or enterprise workflows.

## Due-diligence workflow

1. Read deployment, architecture, security, and administration documentation.
2. Identify supported data connectors and the permissions each connector requires.
3. Map data sources, access-control rules, indexing behaviour, retention, and deletion.
4. Review authentication, authorisation, secrets handling, network exposure, and audit logging.
5. Determine where embeddings, prompts, documents, and logs are processed and stored.
6. Test permission-aware retrieval with synthetic users and documents.
7. Evaluate upgrade, backup, monitoring, and incident-response procedures.

## Acceptance criteria

- Retrieval respects source-system permissions.
- Secrets are stored outside source control.
- Sensitive data handling is documented.
- Administrators can audit and revoke access.
- Deployment and upgrade procedures are repeatable.
- Answers expose sources and make uncertainty visible.

## Guardrails

Do not connect production or customer data until security, privacy, legal, and IT reviews are complete. Test prompt-injection resistance and ensure retrieved documents cannot override system-level controls.
