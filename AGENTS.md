# Repository agent instructions

This document establishes the context initialization and operational requirements for AI entities participating in the development and maintenance of the AI Context Management initiative within StatHub.

## Context initialization

At the beginning of every session, before undertaking substantive work:

1. Consult `ai-context/personal-global/AGENTS.md` and follow its initialization requirements.
2. Consult `ai-context/organization-repository/AGENTS.md` and follow its initialization requirements.
3. Consult `README.md` and `CHANGELOG.md` to establish the purpose, organization and current documented development status of the repository.
4. Consult additional intellectual knowledge, specifications and supporting documentation relevant to the activity being undertaken.
5. Report initialization status, unavailable required context and unresolved conflicts.

Do not claim complete initialization when required context is unavailable or has not been consulted.

If required provisioned context is absent or incomplete, report the deficiency and request its provisioning or restoration before undertaking substantive work.

## Context composition

The repository context composition model distinguishes four context layers, listed in increasing order of precedence:

1. Personal-Global Context: `ai-context/personal-global/`.
2. Organization-Global Context: `ai-context/organization-global/`.
3. Organization-Repository Context: `ai-context/organization-repository/`.
4. Personal-Repository Context: `ai-context/personal-repository/`.

The context layers currently selected for this repository are Personal-Global Context and Organization-Repository Context.

Additional context layers may be introduced when their applicability and initialization requirements have been established.

Apply intellectual knowledge according to its ownership, scope of applicability and established precedence. Report unresolved conflicts rather than silently introducing unsupported resolutions.

## Intellectual knowledge development

The accumulated intellectual knowledge developed within this repository as part of the AI Context Management initiative constitutes organizational intellectual knowledge.

Its AI-oriented representations shall be developed and maintained within `ai-context/organization-repository/`.

Within the context directories, intellectual knowledge shall be developed and modified exclusively within the applicable repository-specific layers.

Global context directories contain intellectual knowledge provisioned from external authoritative sources. Do not modify their contents as a means of developing or maintaining that knowledge.

Propose improvements to externally maintained intellectual knowledge at its corresponding authoritative source.

## Repository development

- Apply the relevant intellectual knowledge when undertaking activities within this repository.
- Distinguish established principles, approved decisions, provisional proposals and unresolved questions.
- Maintain conceptual consistency between AI-Context Modules, research manuscripts, technical specifications, user manuals and software implementations.
- Do not treat preliminary architectural conventions as finalized technical specifications.
- Obtain explicit approval before modifying repository files.
- Follow the applicable repository management conventions when proposing commits and CHANGELOG modifications.
- Report assumptions, blockers, limitations and validation results.

## Context provisioning

Provisioning of externally maintained AI-Context Packages is currently performed manually.

Provision packages from published releases of their authoritative sources. Preserve their licensing information and record their provenance.

Keep locally provisioned global context excluded from Git tracking.

Do not introduce package metadata formats, automated provisioning mechanisms or dependency resolution conventions as established specifications without approval.
