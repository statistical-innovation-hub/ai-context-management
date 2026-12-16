# AI Context Management

AI Context Management is a research and development initiative concerned with the organization, preservation, distribution and application of accumulated intellectual knowledge in AI-assisted working environments.

The initiative seeks to develop a conceptual framework, implementation-independent technical specifications and supporting software infrastructure that enable human users and organizations to maintain reusable, version-controlled context independently of particular AI systems.

The initiative is developed and maintained within StatHub.

## Motivation

The effective use of AI systems in sustained intellectual work requires more than the communication of task-specific instructions. It also requires access to accumulated knowledge, methodological principles, organizational conventions, preferences and decisions developed through previous work.

When this context remains confined to individual conversations, proprietary memory systems or particular working environments, its preservation, maintenance and reuse become difficult.

AI Context Management seeks to address this problem through the development of a version-controlled external representation of accumulated intellectual knowledge, together with infrastructure for its distribution, application and continuous improvement.

The principal resource addressed by this framework is accumulated intellectual knowledge, rather than the particular documents, instructions, prompts or technological mechanisms through which that knowledge is represented and made available to AI systems. These representations and mechanisms are considered means for its preservation, distribution and application, rather than the primary objects of management.

## Objectives

The principal objectives of this initiative are to:

- Preserve accumulated intellectual knowledge in maintainable external representations, independently of individual AI systems and conversational sessions.
- Organize knowledge into reusable and maintainable units with clearly established authoritative sources.
- Enable the selective distribution and application of relevant context across different working environments.
- Support the reproducible composition of AI-Context Environments through versioning, dependency management and provenance tracking.
- Establish mechanisms for evaluating the structural integrity and practical effectiveness of provisioned context.
- Facilitate the continuous improvement of accumulated knowledge through its application in human and AI-assisted activities.
- Develop a framework that remains independent of particular AI systems and software implementations.

## Principal deliverables

The initiative encompasses the development of the following complementary intellectual products.

### Research manuscript

A manuscript establishing the motivation, conceptual foundations, architectural principles and methodological considerations of the AI Context Management Framework, including its relationship with existing approaches and its practical evaluation.

### Technical specifications

Implementation-independent specifications establishing the artifacts, relationships, requirements and operations of the framework.

### User manual

Practical documentation guiding human users and organizations in the development, organization, maintenance, distribution and application of AI context.

### Reference implementations

Examples and working environments illustrating the application of the framework and supporting the validation and refinement of its specifications.

### AI-Context Package Manager

A software implementation supporting the discovery, provisioning, dependency resolution, version management, integrity verification and reproducible composition of AI-Context Environments.

## Repository structure

| Directory | Purpose |
|---|---|
| `quarto/manuscripts/` | Source documents for research manuscripts. |
| `quarto/manuals/` | Source documents for user manuals. |
| `docs/manuscripts/` | Generated research manuscripts. |
| `docs/manuals/` | Generated user manuals. |
| `specifications/` | Implementation-independent technical specifications. |
| `src/` | Software implementation. |
| `examples/` | Examples and reference implementations. |
| `tests/` | Software tests and supporting validation resources. |
| `ai-context/` | Repository-specific AI context and locally provisioned global context. |
| `LICENSES/` | Complete texts of the applicable licenses. |

The repository structure will evolve as the requirements of the initiative become more clearly established.

## AI-assisted development

The initiative applies its own emerging principles to its development process.

AI entities participating in the development and maintenance of this repository operate within working environments containing explicitly selected and provisioned AI context.

Locally provisioned AI-Context Packages are maintained independently of the version-controlled contents of this repository. Their authoritative sources, versions and provisioning provenance are recorded separately.

The current working environment combines Personal-Global Context
with Organization-Repository Context. The latter is maintained in
[ai-context/organization-repository/](ai-context/organization-repository/).

Before undertaking AI-assisted development, provision the applicable
Personal-Global Context from a published release of its authoritative
source into `ai-context/personal-global/`. Preserve its licensing
information and record its provisioning provenance locally.

The personal context selected for each working environment must
correspond to its intended context owner.

Repository-specific instructions for AI entities are established in [AGENTS.md](AGENTS.md).

This approach allows the development process itself to contribute practical experience to the evaluation and continuous improvement of the framework.

## Development status

The initiative is currently in its initial development and bootstrapping stage.

Preliminary infrastructure has been established, and initial AI-Context Packages are being developed and applied across different working environments.

The conceptual framework, technical specifications and operational conventions remain under development. Existing reference implementations should therefore be regarded as preliminary rather than as implementations of a finalized specification.

The evolution of this repository is documented in [CHANGELOG.md](CHANGELOG.md).

## Authorship and maintenance

- **Initial author and developer:** Raul Gomez
- **Maintaining organization:** StatHub
- **Institutional affiliation:** Tecnologico de Monterrey

## Licensing

This repository applies different licenses to different components.

- [CC BY 4.0](LICENSES/CC-BY-4.0.md) covers the original conceptual framework, specifications, documentation, manuscripts, diagrams, illustrations and AI-Context Modules.
- [MIT](LICENSES/MIT.md) covers the original software implementation, tests, build scripts and automation scripts.

See the [licensing policy](LICENSE.md) for component defaults, exceptions and guidance on examples, third-party materials and locally provisioned context.
