# Context composition

An AI-assisted working environment may require intellectual knowledge originating from different context owners and having different scopes of applicability.

Context composition concerns the integration of the relevant intellectual knowledge into a coherent working environment.

## Ownership and applicability

The Repository Context Composition Model distinguishes two dimensions:

- Ownership: Personal or Organizational.
- Scope of applicability: Global or Repository-specific.

Personal context represents intellectual knowledge associated with a particular person.

Organizational context represents intellectual knowledge developed or maintained as part of an organization's activities.

Global applicability refers to applicability across the working environments of the corresponding context owner, subject to relevance and established conditions.

Repository-specific applicability refers to applicability within a particular repository working environment.

## Context layers

The model establishes four context layers.

| Context layer | Directory | Responsibility |
|---|---|---|
| Personal-Global | `ai-context/personal-global/` | Externally maintained personal intellectual knowledge applicable across working environments. |
| Organization-Global | `ai-context/organization-global/` | Externally maintained organizational intellectual knowledge applicable across working environments. |
| Organization-Repository | `ai-context/organization-repository/` | Organizational intellectual knowledge developed and maintained within the repository. |
| Personal-Repository | `ai-context/personal-repository/` | Personal intellectual knowledge developed and maintained within the repository. |

A working environment need not contain all four layers.

Their inclusion depends on the context owners, the purpose of the working environment and the intellectual knowledge required.

## Context precedence

The established order of increasing precedence is:

1. Personal-Global Context.
2. Organization-Global Context.
3. Organization-Repository Context.
4. Personal-Repository Context.

The layers are intended to contribute complementary intellectual knowledge.

Precedence establishes a mechanism for resolving applicable contextual conflicts. It does not imply that intellectual knowledge from lower-precedence layers should generally be disregarded.

## Context ownership and provenance

Ownership, applicability and provenance constitute distinct considerations.

The portability of an AI-Context Package across working environments does not imply its applicability across context owners.

The location of intellectual knowledge within a consuming environment need not reproduce its location within its authoritative development environment.

Intellectual knowledge developed within a repository-specific context may subsequently be distributed as globally applicable context to other working environments.

## Unresolved considerations

The precise treatment of conflicts between intellectual claims, the relationship between context precedence and authorization, and the mechanisms for selecting applicable context require further conceptual and technical development.
