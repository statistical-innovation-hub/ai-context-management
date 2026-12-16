# Changelog

## [Unreleased]

### Added

- Initial repository structure for the AI Context Management Framework,
  including preliminary documentation, technical specifications,
  software implementation, examples and tests.
- Component-specific licensing policy establishing CC BY 4.0 for
  conceptual and documentation materials and MIT for software
  implementations, tests and automation scripts.
- Complete CC BY 4.0 and MIT license texts.
- Organization-Repository Context for the AI Context Management
  initiative, including preliminary AI-Context Modules covering
  conceptual foundations, context composition, knowledge management
  and validation.
- Composition of locally maintained organizational knowledge with
  externally provisioned Personal-Global Context.

### Changed

- Updated `README.md` to summarize the component-specific licensing policy
  and link to the policy and both license texts.
- Expanded `README.md` to establish the motivation, objectives and
  scope of AI Context Management, identifying accumulated intellectual
  knowledge as the principal resource managed by the framework.
- Documented the principal deliverables, repository structure,
  AI-assisted development approach and current development status.
- **Breaking change:** AI context initialization now requires both
  Personal-Global Context and Organization-Repository Context.
  Existing and newly created working environments must provision
  the applicable Personal-Global Context from a published release
  of its authoritative source into `ai-context/personal-global/`,
  preserving its licensing information and recording its provenance.
