# Management of accumulated intellectual knowledge

The management of accumulated intellectual knowledge encompasses its development, organization, preservation, distribution, application and continuous improvement.

## Authoritative development

Intellectual knowledge should have identifiable authoritative development locations.

Within a repository, the development and modification of intellectual knowledge represented in its context directories shall take place exclusively within the applicable repository-specific context directories:

- `ai-context/personal-repository/`
- `ai-context/organization-repository/`

Global context directories contain intellectual knowledge provisioned from external authoritative sources:

- `ai-context/personal-global/`
- `ai-context/organization-global/`

Their contents shall not be modified locally as a means of developing or maintaining that knowledge.

Proposed improvements to globally applicable intellectual knowledge shall be directed to the corresponding authoritative sources.

## Distributed development and consumption

Intellectual knowledge may be developed within one working environment and subsequently applied within many others.

Its organization and distribution need not reproduce the organization of the repositories in which it was originally developed.

The authoritative development location of intellectual knowledge should be distinguished from the environments in which that knowledge is consumed.

This distinction supports the reuse of intellectual knowledge without introducing independently maintained copies.

## Publication and provisioning

AI-Context Packages shall be provisioned into consuming environments from published releases of their authoritative sources.

Unreleased revisions belong to the development process and shall not constitute supported provisioning targets.

Approved modifications to intellectual knowledge shall be distributed through the publication and provisioning of new package releases.

Provisioning should preserve the identity, version, provenance, integrity and applicable licensing information of the distributed intellectual knowledge.

Installing, replacing, updating or removing provisioned packages constitutes context management rather than the local development of their intellectual contents.

## Continuous improvement

The application of intellectual knowledge may reveal limitations, inconsistencies, missing considerations or opportunities for improvement.

Such observations should inform subsequent development at the corresponding authoritative sources.

Proposed improvements should be distinguished from approved intellectual knowledge until they have been reviewed and incorporated.

Through this process, intellectual knowledge developed or refined within one working environment may benefit other environments in which it is applicable.

## Reproducibility

Versioning, provenance tracking, dependency management and integrity verification are intended to support the reproducible composition of AI-Context Environments.

The reproducibility of a context environment should be distinguished from the reproducibility of the behavior of AI entities operating within it.

## Development status

The precise structures of AI-Context Modules, AI-Context Packages, package indexes and reproducible environment declarations remain under development.

The operational mechanisms supporting discovery, dependency resolution, provisioning and synchronization have not yet been formally specified.
