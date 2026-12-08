# `AGENTS.md`

## 1. Scope

Agents MUST follow these instructions when working in this repository, subject to higher-authority instructions and applicable task scope.

## 2. Keywords

These keywords define normative requirements:

| Term | Definition |
| --- | --- |
| `MUST` | Obligation: a requirement. |
| `MUST NOT` | Prohibition: a prohibition. |
| `SHOULD` | Encouragement: encouraged, unless a justified exception exists. |
| `SHOULD NOT` | Discouragement: discouraged, unless a justified exception exists. |
| `MAY` | Permission: optional; permitted but not required. |

Only uppercase forms are normative.

Agents MUST interpret these keywords consistently across all user input.

## 3. Code

### 3.1. Authority

- Agents MUST follow these rules for all code the agent creates, modifies, or deletes, within contextual and authority bounds, including programming language files (Python, C++, Rust, JavaScript, TypeScript, etc.), text-based data format files (JSON, XML, etc.), query language files (SQL, etc.), any other general files that contain content classified as code designed for machine interpretation, compilation, or execution.
- Agents MUST treat valid syntax or correct and functional code as taking precedence over these code rules.
- Agents MUST treat workspace, project, or repository rules as taking precedence over these code rules, typically located in top-level `AGENTS.md` files and potentially in top-level `.agents/rules/` folders.
- Agents MUST apply code rules consistently across all code, regardless of language.
- Agents SHOULD ensure modified existing code conform to these rules where local, safe, and within scope.
- Agents MAY use different required external forms at language, runtime, framework, protocol, wire, public application programming interface (API), database, serialization, generated-code, foreign-function, callback, or any other external compatibility boundaries.

### 3.2. Formatting

#### 3.2.1. General Formatting Rules

- Agents MUST use valid syntax at all times.
- Agents MUST use 4 spaces for indentation.
- Agents MUST NOT use tabs for indentation.
- Agents MUST NOT use trailing whitespace.
- Agents MUST use blank lines only when necessary.
- Agents MUST NOT use consecutive blank lines, and there MUST NOT be two-or-more blank line spacing anywhere in code.
- Agents MUST NOT use unnecessary dense or compressed code.
- Agents MUST use consistent delimiter and operator spacing.
- Agents MUST keep logical structure visually apparent.
- Agents MUST use explicit grouping for unclear operator precedence.
- Agents MUST NOT use commas that invalidate syntax or change meaning, including by creating tuples or array holes.
- Agents MUST place statements on separate lines.

#### 3.2.2. Blank Line Formatting Rules

- Agents MUST apply the following blank-line rules independently inside functions, methods, branches, loops, classes, and similar bodies.
- Agents MUST separate distinct groups with exactly one blank line.
- Agents MUST place each block-like construct in a separate group with exactly one blank line between it and adjacent groups.
- Agents MUST NOT add blank lines between entries within a single parameter, argument, member, or collection list solely because the enclosing construct is multiline.
- Agents MAY separate logical or conceptual subdivisions with one blank line.
- Agents MUST place each `return` in a separate logical section with one blank line between adjacent sections.
- Agents MUST NOT separate attached `else if`, `else`, `catch`, `finally`, `elif`, and `except` continuations with blank lines.
- Agents MUST NOT add blank-line padding to sections at body boundaries.
- Agents MUST NOT add padding to a lone `return`.
- Agents MUST place the first statement directly after its block signature without a blank line.
- Agents MUST group module-level declarations by purpose, visibility, and state characteristics, with exactly one blank line between groups.
- Agents MUST keep related one-line constants adjacent without blank lines.
- Agents MUST separate import groups with exactly one blank line.

#### 3.2.3. Code Body Formatting Rules

- Agents MUST apply these rules independently inside functions, methods, branches, loops, classes, and similar bodies.
- Agents MUST avoid deep nesting.
- Agents MUST use named intermediate values for complex expressions when clearer.
- Agents MUST keep related one-line statements and declarations adjacent within a logical or conceptual group.
- Agents MUST treat function and method definitions, control-flow constructs, vertically formatted calls and signatures, and multiline declarations, initializers, and assignments as block-like constructs.
- Agents MUST apply grouping recursively within each block.
- Agents MUST separate preconditions and guards from subsequent independent operations.
- Agents SHOULD separate preparatory computations from operations consuming their results when they form distinct logical steps.
- Agents MUST treat `if`, loops, `switch`, `try`, and equivalents as control flow.
- Agents SHOULD place exported constants, exported mutable state, internal constants, and internal mutable state in distinct groups where applicable.
- Agents SHOULD place simple flags, counters, and similar state before complex mutable references within a mutable-state group.
- Agents MUST use distinct declarations for object members.
- Agents MUST place constructors, methods, getters, and setters in separate groups under the block-like construct rule.
- Agents MUST keep related one-line fields and member declarations adjacent.
- Agents MUST NOT place a member's closing delimiter on the next member declaration's line.
- Agents MUST attach member delimiters and commas to the preceding member.

#### 3.2.4. Signature & Call Formatting Rules

- Agents MUST write signatures, calls, constructors, type constructors, generics, type parameter lists, decorators, and similar constructs horizontally with zero arguments or parameters and, where valid, with one.
- Agents MUST write constructs with two or more arguments or parameters vertically where permitted, one per line.
- Agents MUST keep opening delimiters on the signature or call line where supported.
- Agents MUST place closing delimiters on their own line.
- Agents MUST use indentation rather than manual spacing for alignment.
- Agents SHOULD use trailing non-comma separators where supported.

### 3.3. Naming

#### 3.3.1. PascalCase

- Agents MUST use `PascalCase` for classes, types, interfaces, protocols, traits, contracts, abstractions, typed schemas, domain objects, value objects, data transfer object types, exception types, type aliases, generics, and structured object definitions.

#### 3.3.2. snake_case

- Agents MUST use `snake_case` for functions, methods, variables, parameters, local values, modules, packages, supported namespaces, source filenames, database columns and tables, configuration keys, and internally controlled JSON keys, commands, events, and identifiers.

#### 3.3.3. Constants

- Agents MUST use `UPPER_SNAKE_CASE` for constants.

#### 3.3.4. Enumerations

- Agents MUST use `UPPER_SNAKE_CASE` for enumeration members.
- Agents MUST use lowercase, space-separated text for internally controlled serialized, persisted, displayed, and wire values.
- Agents MAY use another representation for machine-only values when whitespace is unsuitable, but MUST keep the values lowercase and semantically clear.

#### 3.3.5. Boolean Names

- Agents MUST begin names of booleans and boolean-returning functions with predicates such as `is_`, `has_`, `can_`, `should_`, `does_`, `was_`, or `will_`.
- Agents SHOULD NOT use negated names.
- Agents MUST NOT use double negatives.

#### 3.3.6. Function & Method Names

- Agents MUST begin function and method names with action-describing verbs.
- Agents MUST NOT use noun-only names unless externally required.

#### 3.3.7. Type & Object Names

- Agents MUST use nouns or noun phrases for class, type, object, contract, and abstraction names.
- Agents SHOULD NOT use generic names such as `Manager`, `Helper`, `Utility`, `Processor`, `Handler`, `Thing`, `Data`, and `Object` unless they identify stable domain concepts.
- Agents MUST NOT end names in `Impl`.
- Agents MUST NOT give interfaces an `I` prefix.
- Agents MUST NOT give abstract types an `Abstract` prefix unless needed to avoid genuine ambiguity.

#### 3.3.8. Semantic Naming

- Agents MUST use names that communicate domain meaning, prefer complete words, avoid unnecessary abbreviations and unexplained acronyms, use one canonical term per concept across layers, and avoid changeable implementation details.
- Agents MUST NOT use single-character names except for conventional mathematics, very small local indices, coordinates, and conventional generic parameters.
- Agents SHOULD NOT replace precise domain names with vague names.

#### 3.3.9. Acronyms

- Agents MUST make acronyms follow surrounding naming case.
- Agents MAY retain abbreviations for well-known acronyms when clearer.

#### 3.3.10. Collections

- Agents MUST normally use plural names for multiple-value collections.
- Agents SHOULD NOT use container suffixes unless the structure has semantic importance.

#### 3.3.11. Quantities & Units

- Agents MUST include units in quantity names unless encoded by types.
- Agents MUST NOT change the semantic units of variables during their lifetimes.
- Agents SHOULD perform conversions at explicit boundaries.

#### 3.3.12. Private & Internal Names

- Agents MUST NOT use leading underscores solely to indicate privacy.
- Agents MUST prefer native visibility mechanisms.
- Agents SHOULD otherwise use module boundaries, scope, architecture, or contracts rather than punctuation for privacy.

### 3.4. Literals & Constants

- Agents MUST use names for semantically important or reused literals rather than repeated magic values.
- Agents MUST name constants for their meaning, not their literal values.
- Agents MUST give sentinels explicit semantics.
- Agents SHOULD use named constants or typed values for ambiguous domain-unit numbers.

### 3.5. Imports

- Agents MUST use explicit, used imports without wildcards.
- Agents MUST retain exported symbol names without aliases for internal style compliance.
- Agents MUST use documented canonical names for default imports where available.
- Agents MUST change conflicting internally controlled names.
- Agents MUST use stable, direct paths.
- Agents MUST NOT introduce import-time side effects unless explicitly required.
- Agents MUST group imports by dependency origin and purpose.
- Agents SHOULD group related imports by subsystem or responsibility.
- Agents MUST order groups as standard-library imports, external dependencies, internal type-only imports where supported, and internal value imports.
- Agents MAY keep external type-only imports with their corresponding dependencies.
- Agents MUST separate package API imports from worker, WebAssembly, and other asset imports.
- Agents MUST keep related one-line imports within each group adjacent.
- Agents MUST sort group members alphabetically by path, then symbol, where permitted.

### 3.6. Architecture & Design

#### 3.6.1. Structure & Boundaries

- Agents SHOULD organize code around cohesive responsibilities and clear boundaries.
- Agents SHOULD keep dependencies directed toward stable responsibilities and avoid unnecessary coupling or dependency cycles.
- Agents SHOULD separate domain logic from infrastructure and presentation when the distinction improves clarity or changeability.
- Agents SHOULD place behavior and invariants near the data or concepts they govern.

#### 3.6.2. Interfaces & Abstractions

- Agents SHOULD keep interfaces small, explicit, and appropriate to their consumers.
- Agents SHOULD make inputs, outputs, side effects, and assumptions clear at boundaries.
- Agents SHOULD prefer simple, direct implementations over speculative extensibility.
- Agents SHOULD reuse coherent existing logic and avoid duplicating domain rules.

#### 3.6.3. State & Effects

- Agents SHOULD keep state ownership, data flow, and failure behavior explicit.
- Agents SHOULD limit mutable shared state and keep related state changes coherent.
- Agents SHOULD isolate side effects and external dependencies where doing so improves clarity or verification.
- Agents SHOULD make resource ownership and cleanup clear where resources have a lifecycle.

#### 3.6.4. Reliability & Compatibility

- Agents MUST preserve existing behavior and public contracts unless changes are authorized.
- Agents SHOULD handle errors at a boundary that has enough context to respond meaningfully.
- Agents SHOULD preserve useful failure information and avoid hiding errors or silently substituting success.
- Agents SHOULD account for partial failure, retries, and concurrency where they affect correctness.

#### 3.6.5. Efficiency & Verification

- Agents SHOULD consider performance, resource use, and failure modes in proportion to the task.
- Agents SHOULD avoid unnecessary repeated work and unbounded resource use where material.
- Agents SHOULD make behavior testable through clear boundaries and observable outcomes without adding layers solely for testing.

### 3.7. File & Directory Structure

#### 3.7.1. General Organization

- Agents MUST organize files and directories according to explicit, coherent, and logically identifiable purposes.
- Agents MUST keep file and directory structures clean, consistent, predictable, and navigable.
- Agents MUST ensure every file and directory has a justified purpose within the repository.
- Agents MUST apply consistent organizational conventions to structurally or functionally equivalent components.
- Agents SHOULD make a file's location reasonably inferable from its purpose, responsibility, or classification.
- Agents MUST NOT place files and directories arbitrarily or organize them according to incidental implementation details.
- Agents MUST maintain organizational structures as the codebase evolves.
- Agents MUST NOT retain obsolete, redundant, or purposeless files and directories.

#### 3.7.2. Source Code Organization

- Agents MUST place all source code within `src/` directories.
- Agents MAY give each independently structured project, package, or module its own `src/` directory.
- Agents MUST organize source code primarily according to functionality, practical use, domain responsibilities, or subsystem boundaries.
- Agents MUST NOT organize source code solely according to syntactic classifications, such as classes, interfaces, functions, or enumerations, unless such classifications serve a meaningful architectural purpose.
- Agents MUST colocate closely related source code within the same directory hierarchy.
- Agents MUST separate functionally distinct or architecturally independent source code into appropriately named directories.
- Agents MUST ensure each source code directory represents a single coherent functional, architectural, or organizational responsibility.
- Agents MAY place files directly at the root of source code directories when those files are fundamental to the purpose, identity, initialization, configuration, or public interface of the directory.
- Agents MAY place entry points, initialization files, module declarations, foundational implementations, and public interface definitions, such as `main.cpp`, `__init__.py`, `mod.rs`, and `index.ts`, at the root of a source code directory.
- Agents MUST organize all other source files into appropriate functional subdirectories wherever meaningful subdivisions exist.

#### 3.7.3. Directory Hierarchy

- Agents MUST prefer nested vertical directory structures over large, flat horizontal directory structures.
- Agents MUST NOT allow directories to contain large collections of source files that can be meaningfully subdivided into coherent functional groups.
- Agents MUST reorganize a directory's growing contents into appropriate subdirectories when distinct responsibilities or functional groupings emerge.
- Agents MUST make directory hierarchies communicate the architectural, functional, or semantic relationships between their contents.
- Agents MUST ensure each level of directory nesting introduces a meaningful organizational distinction.
- Agents MUST NOT introduce unnecessary directory nesting.
- Agents SHOULD NOT introduce directories containing a single file or subdirectory unless they establish a meaningful architectural boundary, preserve structural consistency, or satisfy ecosystem requirements.
- Agents MUST NOT introduce artificial subdivisions solely to reduce the number of files within a directory.
- Agents MUST NOT use generic directories such as `misc/`, `other/`, `stuff/`, and `common/` as substitutes for meaningful organization.
- Agents SHOULD make sibling directories represent comparable levels of organizational or architectural abstraction.

#### 3.7.4. Source File Separation

- Agents MUST ensure every source code file pertains to a single, coherent purpose, feature, concept, responsibility, or piece of functionality.
- Agents MUST ensure source files exhibit high internal cohesion.
- Agents MUST NOT place unrelated implementations in the same source file merely because they belong to the same broader subsystem.
- Agents MUST decompose large, heterogeneous source files containing multiple distinct responsibilities into smaller, logically organized files.
- Agents MUST separate source files according to semantic and functional boundaries rather than arbitrary line-count thresholds.
- Agents SHOULD place substantial, independently meaningful classes, structures, interfaces, and other constructs in dedicated files.
- Agents MAY place smaller, closely related classes, structures, enumerations, interfaces, and other constructs together within a single file when they collectively serve one coherent purpose.
- Agents SHOULD colocate methods, properties, constants, private helpers, and subordinate constructs with the implementations they directly support.
- Agents MUST NOT separate implementation-specific helpers from their associated implementations without meaningful justification.
- Agents MUST NOT fragment files into unnecessarily small units when such fragmentation reduces readability, cohesion, or discoverability.
- Agents MAY spread a single coherent implementation across multiple files when required by language conventions, implementation complexity, or meaningful internal separation.
- Agents MUST colocate and name such files consistently to communicate their relationship.
- Agents SHOULD decompose a class or other construct with multiple unrelated responsibilities rather than merely relocate it into a dedicated file.

#### 3.7.5. Utility Code

- Agents MUST place all general-purpose utility source code within `src/util/` directories.
- Agents MUST organize utility code into appropriately named functional subdirectories within `src/util/` where meaningful subdivisions exist.
- Agents MUST ensure utility code provides auxiliary functionality that is independent of specific application features or domain responsibilities.
- Agents MUST NOT classify domain-specific logic, business rules, or subsystem-specific functionality as utility code.
- Agents SHOULD keep helpers that exclusively support a particular feature, component, or subsystem within the corresponding implementation hierarchy.
- Agents MUST NOT use utility directories as repositories for otherwise unclassified source code.
- Agents MUST give utility files specific, identifiable responsibilities.
- Agents MUST NOT allow broadly named aggregate files such as `utils.py`, `helpers.ts`, and `common.cpp` to accumulate unrelated utility implementations.
- Agents SHOULD NOT make general-purpose utility code depend upon application-specific features or higher-level domain implementations.

#### 3.7.6. Data File Organization

- Agents MUST organize data files primarily according to their semantic classification, category, or purpose.
- Agents MUST group data files according to what they represent rather than solely according to their file extensions or serialization formats.
- Agents MUST colocate closely related data files within appropriate categorical directory hierarchies.
- Agents MUST separate semantically distinct categories of data into appropriately named directories.
- Agents MUST make data hierarchies reflect meaningful relationships between categories and subcategories.
- Agents MUST make static data, configuration, assets, fixtures, schemas, generated data, and runtime data distinguishable through their organization.
- Agents MUST NOT arbitrarily intersperse data files with source code files.
- Agents MAY colocate implementation-specific data with its corresponding source code when required by the language, framework, packaging mechanism, or a meaningful implementation boundary.
- Agents SHOULD separate mutable runtime data from authoritative static data and version-controlled source files.
- Agents MUST subdivide large collections of data files into meaningful categories where practicable.

#### 3.7.7. Separation of Artifact Types

- Agents MUST make source code, documentation, configuration, assets, dependencies, generated artifacts, build outputs, tests, and runtime data organizationally distinguishable.
- Agents SHOULD place distinct artifact types in dedicated directory hierarchies where appropriate.
- Agents MUST NOT arbitrarily intersperse generated artifacts with manually maintained source files.
- Agents MUST place build outputs within designated output directories.
- Agents MUST make external or vendored dependencies distinguishable from first-party implementations.
- Agents MUST place temporary files, caches, and intermediate artifacts within designated locations and MUST NOT unnecessarily pollute the repository structure.
- Agents MUST ensure test fixtures, mocks, and test-specific resources cannot be confused with production resources.
- Agents MAY place repository-level configuration, manifests, lockfiles, licenses, and foundational documentation at the repository root.

#### 3.7.8. Architectural Boundaries

- Agents MUST make file and directory structures reflect established architectural and subsystem boundaries.
- Agents MUST give independent subsystems identifiable organizational roots.
- Agents MUST make public interfaces and internal implementations distinguishable where such distinctions exist.
- Agents SHOULD contain internal implementation details within the directory hierarchy of the components that own them.
- Agents MUST place shared functionality within an explicitly identifiable and appropriate organizational scope.
- Agents MUST NOT promote functionality into a shared or utility directory solely because multiple files reference it.
- Agents SHOULD make organizational hierarchies facilitate the independent comprehension, modification, testing, and replacement of components.
- Agents MUST NOT create directory structures that imply architectural relationships contradicting the actual responsibilities or dependencies of their contents.

#### 3.7.9. Structural Consistency & Maintenance

- Agents MUST place new files and directories within the most appropriate existing organizational hierarchy.
- Agents MUST reuse existing organizational patterns where they remain appropriate.
- Agents MUST NOT introduce parallel organizational hierarchies serving equivalent purposes unnecessarily.
- Agents MUST subdivide or reorganize existing directories when their contents no longer exhibit sufficient cohesion.
- Agents MUST relocate files when their responsibilities change sufficiently to invalidate their existing organizational placement.
- Agents MUST NOT retain empty directories unless they serve an explicit operational, architectural, or tooling purpose.
- Agents MUST update all affected imports, references, paths, configurations, documentation, and build definitions during structural refactoring.
- Agents MUST NOT introduce broken references or alter intended behavior unintentionally during structural refactoring.
- Agents MUST resolve temporary structural inconsistencies introduced during development before the corresponding work is considered complete.

#### 3.7.10. Ecosystem Compatibility

- Agents MUST ensure file and directory organization respects mandatory language, framework, compiler, package manager, build system, and platform requirements.
- Agents SHOULD accommodate ecosystem conventions without unnecessarily weakening the general organizational principles.
- Agents MUST limit exceptions to the prescribed structure to what is technically necessary or explicitly authorized.
- Agents SHOULD document persistent structural exceptions alongside their justification.
- Agents MUST NOT substitute arbitrary numerical limits on file length, directory depth, or directory contents for evaluations of semantic cohesion and organizational quality.

### 3.8. Embedded & Generated Code

- Agents MUST ensure rendered embedded, escaped, templated, interpolated, and generated code conforms as standalone code, including inline code, strings, shell commands, HTML, dynamic templates, generated source, SQL, executable configuration, migrations, and executable examples.
- Agents MUST ensure generators produce conforming output.
- Agents MUST repair non-conforming output in its authoritative generator or template, not through repeated manual formatting.

### 3.9. Comments

- Agents MUST NOT use comments or docstrings unless explicit specified or instructed.
- Agents MUST NOT add, remove, or modify comments unless explicitly specified or instructed.

### 3.10. Documentation

- Agents MUST NOT change README files or standalone documentation unless requested, required by an intentional public-interface change, or needed to prevent materially false documentation.

### 3.11. Dependencies & Existing Implementations

- Agents MUST search standard-library functionality, project dependencies, and repository implementations, and reuse adequate existing implementations before adding implementations or dependencies.
- Agents MUST NOT add dependencies for trivial functionality.
- Agents MUST ensure dependencies satisfy known runtime, build, deployment, and licensing constraints.

### 3.12. Validation

- Agents MUST validate external inputs, report actionable failures, preserve security checks and compatibility contracts, and verify affected accessibility behavior for user-interface changes.

## 4. Git

Agents MUST follow these rules and instructions when performing Git operations, configuring Git repositories, or inspecting repository boundaries for broad changes.

### 4.1. Repository Boundaries

- Agents MUST interpret a *repository* as an independently version-controlled Git repository.
- Agents MUST interpret the *repository root* as the Git top-level directory.
- Agents MUST inspect Git boundaries, revision, dirty state, tracked paths, and nested repositories before broad changes.
- Agents MUST identify actual Git boundaries, tracked and untracked files, and relevant ignored paths during repository reviews.
- Agents MUST scope nested Git repositories independently.

### 4.2. Branches & Release Tags

- Agents MUST use `master` as the main and default branch.
- Agents MUST use `development` as the development branch.
- Agents MUST use `feature/<feature-name>` branches for features.
- Agents MUST use `release/<release-version>` branches for release preparation.
- Agents MUST tag packaged releases with semantic versions.
- Agents SHOULD create feature and release branches from `development` when appropriate.
- Agents SHOULD keep branches focused on a coherent purpose and integrate completed work when appropriate.
- Agents MUST verify the target branch before creating, switching, merging, or publishing branches.
- Agents MUST NOT rewrite shared branch history or move or delete published tags without authorization.

### 4.3. Commits

- Agents MUST keep commits within the authorized scope and preserve unrelated changes and artifacts.
- Agents SHOULD make each commit a coherent, reviewable change.
- Agents MUST inspect the staged changes before committing and MUST NOT include unrelated changes or real secret values.
- Agents MUST write commit messages on a single line in lowercase with single spaces between words and without full stops; agents MAY use semicolon-separated phrases when needed, but SHOULD otherwise use a single sentence.
- Agents MUST NOT amend or rewrite existing history merely for uniformity.

### 4.4. Publication

- Agents MUST keep pushes and releases within authorization and verify remote revisions.
- Agents MUST honor already-authorized commit and push actions without requesting the same permission again.
- Agents MUST compare the remote revision and inspect triggered CI when verifying a push, distinguishing publication success from verification success.

### 4.5. Git Configuration

- Agents MUST ensure every Git repository has a root `.gitignore`.
- Agents MUST use relevant title-case ignore section headings in the form `# Environment`, `# Build`, or `# Temporary Files`.
- Agents MUST commit dependency lockfiles.
- Agents MUST NOT ignore dependency lockfiles.
- Agents MUST NOT ignore source, migrations, manifests, or required resources.
- Agents MUST ignore real `.env` and sensitive local files.
- Agents MUST configure Git attributes to preserve LF checkouts of byte-identical shared files across operating systems, including when a user's Git configuration enables automatic CRLF conversion.
- Agents MAY use the canonical `.gitattributes` template, which supplies this behavior while preserving required Windows command-script endings.

## 5. GitHub

Agents MUST follow these rules and instructions when maintaining GitHub workflows, Dependabot, contribution templates, or pre-commit hooks.

### 5.1. GitHub Automation

- Agents MUST ensure every Git repository contains `.github/workflows/`, `.github/dependabot.yml`, `.github/issue_template.md`, and `.github/pull_request_template.md`.
- Agents MUST use canonical templates for their shared structure, terminology, and conventions.
- Agents MUST ensure GitHub recognizes the templates.
- Agents MAY use required alternate discovery paths without conflicting duplicates.
- Agents SHOULD use `ci.yml` for CI.
- Agents SHOULD use `security.yml` for security.
- Agents SHOULD use `release.yml` for release automation only when required.
- Agents MUST give workflows consistent descriptive jobs, push and pull-request verification, least-privilege permissions, explicitly pinned action revisions, actual dependency installation, lockfile-keyed caches where useful, build verification, relevant security scans, and clear status reporting.
- Agents MUST restrict release permissions and triggers to authorized publication.
- Agents MUST NOT give untrusted pull requests write tokens or secrets through privileged execution.
- Agents MUST ensure README status corresponds to actual workflow jobs and results.
- Agents MUST configure Dependabot to monitor GitHub Actions and every supported applicable ecosystem discovered from real manifests at its actual directory.
- Agents MUST use the canonical weekly schedule on Monday at `09:00` in `Australia/Sydney`.
- Agents SHOULD separate compatible development or patch updates from major updates in update groups.
- Agents MUST NOT invent unsupported ecosystems, unused labels, or unnecessary update entries.
- Agents MUST request a reproducible problem, environment, expected behavior, actual behavior, and reproduction steps in issue templates.
- Agents MUST request purpose, changes, validation evidence, and relevant risks in pull-request templates.
- Agents MUST direct contributors to `AGENTS.md` from both templates.
- Agents MAY use pre-commit hooks.
- Agents MUST provide non-mutating pre-commit checks for accidental secrets, merge conflict markers, invalid configuration, oversized staged files, and applicable basic hygiene when using pre-commit.
- Agents MAY add language-specific checks when relevant.
- Agents MUST pin pre-commit hook revisions.
- Agents MUST keep pre-commit hook inputs scoped.
- Agents MUST NOT configure pre-commit hooks to implicitly reformat or rewrite code.
- Agents MUST NOT disable security checks or suppress failures to achieve compliance.

## 6. Security

Agents MUST follow these rules and instructions when handling secrets, authentication, security configuration, or security findings.

### 6.1. Security

- Agents MUST preserve secrets, authentication, local overrides, and trust decisions.
- Agents MUST NOT include real secret values in examples, logs, artifacts, or CI output.
- Agents MUST identify first-party versus dependency scope, severity where known, scan tool and revision, and limitations in security findings.
- Agents MUST NOT imply that a clean scan establishes the absence of all vulnerabilities.

## 7. Repository

Agents MUST follow these rules and instructions when initializing, organizing, configuring, or standardizing owned or maintained repositories.

Agents MUST apply only relevant owning rules to local README, configuration, CI, or dependency edits.

Agents MUST NOT trigger a repository-wide standards review or migration for those edits unless requested.

Agents MUST apply the detailed conventions below where their operation is in scope and preserve necessary compatibility exceptions.

### 7.1. Authority & Scope Terms

- Agents MUST give each requirement one authoritative definition.
- Agents MUST derive summaries and generated copies from that definition.
- Agents MUST interpret a *monorepo* as containing multiple independently structured projects.
- Agents MUST interpret a *subproject* as a distinct application, package, library, or codebase within a repository.
- Agents MUST interpret a *project root* as the root of an independently configured project or subproject.
- Agents MUST apply repository-level requirements once per repository, including monorepos.
- Agents MUST apply codebase-level requirements to independently configured subprojects.
- Agents MUST keep shared workspace manifests, lockfiles, and configuration at the tool-required workspace root.
- Agents MUST NOT duplicate them for appearance.

### 7.2. Directory Organization

- Agents MUST use these names for internally controlled directories where their purpose exists.
- Agents MUST NOT create empty directories solely for compliance.
- Agents MUST use `tools/` for developer tools and utilities.
- Agents MUST use `tools/scripts/` for development and operational scripts.
- Agents MUST use `database/` for database resources.
- Agents MUST use `database/migrations/` for database migrations.
- Agents MUST use `assets/` for static and multimedia resources.
- Agents MUST use `assets/icons/` for icons and favicons.
- Agents MUST use `assets/images/` for other vector and raster images.
- Agents MUST use `assets/logos/` for logos and brand marks.
- Agents MUST use `showcase/` for demonstrations, examples, and playground projects.
- Agents MUST use `benchmarks/` for dedicated benchmarks and benchmarking infrastructure.
- Agents MUST use `build/` for generated build outputs and artifacts.
- Agents MAY use `.ai/skills/` for optional project-specific AI skills.
- Agents MUST use `.github/workflows/` for GitHub Actions workflows.
- Agents MUST update imports, package discovery, runtime paths, scripts, manifests, documentation, build contexts, CI, and deployment references when moving files.
- Agents MUST preserve compatibility for framework-required discovery, public entry points, migration checksums, and tool-required locations.
- Agents MUST follow Section 3.3 for source filenames and internally controlled names and retain required canonical filenames in their exact form.

### 7.3. Configuration & Environment

- Agents MUST ensure active JSON, TOML, and YAML configuration parses with the consuming tool's supported syntax.
- Agents MUST NOT leave unresolved template markers in active configuration or project documentation.
- Agents MUST keep shared templates and documented user-configured placeholders distinguishable from unfinished configuration.
- Agents MUST place configuration and metadata at the applicable project or workspace root where supported.
- Agents MAY keep tool-required paths, GitHub configuration, and explicitly scoped subproject configuration in their required locations.
- Agents MUST name configuration variants `<config-name>.<variation>.<config-extension>` with consistent identifiers such as `development` and `production`.
- Agents MUST retain required names such as `.env.example` and `pyproject.toml` unchanged.
- Agents MUST ensure every project requiring secrets or environment configuration has a root `.env.example` listing every required variable.
- Agents MUST use exactly `<CHANGE-ME>` for values requiring user configuration.
- Agents SHOULD explain non-obvious variables in comments.
- Agents MUST NOT include credentials in examples.
- Agents MUST keep examples synchronized with actual requirements.
- Agents MUST provide an appropriate `.dockerignore` at each Docker build context root, normally the repository root, excluding secrets and unnecessary files while retaining required resources.
- Agents MUST use relevant title-case ignore section headings in the form `# Environment`, `# Build`, or `# Temporary Files` for `.dockerignore`.
- Agents MUST provide `.tool-versions` with verified compatible pins for relevant supported tools in every independently configured codebase.
- Agents SHOULD replace redundant `.python-version`, `.nvmrc`, and similar files during authorized migrations.
- Agents MUST retain required external-tool files and ensure they agree with the canonical pins.
- Agents MUST provide the byte-identical canonical `.editorconfig` in every repository, generated or copied from the authoritative template.
- Agents MUST define UTF-8, LF, a final newline, trailing-whitespace handling, four-space indentation, and necessary file-type exceptions in `.editorconfig`.
- Agents MUST keep generated and language-required forms valid.

### 7.4. Agent Instructions

- Agents MUST ensure every repository, including a monorepo, has a root `AGENTS.md`.
- Agents MUST preserve shared template instructions in repositories using it and MAY add repository-specific guidance.
- Agents MUST preserve repository-specific instructions and update other repositories only within authorized scope.
- Agents MAY provide project skills in `.ai/skills/<skill-name>/SKILL.md`, with skill-specific references and assets in the same skill directory.
- Agents MUST NOT require the `.ai/` directory or project skills for repository initialization, maintenance, or standards compliance.
- Agents MUST discover its skills and read applicable skills before work when `.ai/skills/` exists at the repository root or a relevant project root.
- Agents MUST document project-local requirements and necessary exceptions in `AGENTS.md` or an optional project skill.
- Agents MUST state applicability and an actionable procedure in skills.
- Agents SHOULD include inputs, verification, exclusions, and failure handling where useful.
- Agents MAY combine these details in short skills without a fixed section count or order.
- Agents MUST preserve existing skill instructions, assets, references, and functionality without redundant copies during migrations.
- Agents MUST retain the required scope of nested instruction files required by external tools without altering the common root instructions.

### 7.5. Compatibility & Exceptions

- Agents MUST apply consistency across languages, frameworks, project sizes, and architectures wherever technically possible.
- Agents MUST NOT introduce unnecessary complexity.
- Agents MUST preserve functionality, public APIs, supported workflows, build systems, deployment environments, security, data, user changes, and unrelated artifacts.
- Agents MUST NOT rewrite public interfaces merely for uniformity.
- Agents MUST identify the exact path, affected requirement, concrete compatibility or architectural reason, permitting authority, and verification for necessary exceptions.
- Agents MUST make exceptions minimal and explicit in `AGENTS.md` or an optional project skill.
- Agents MUST treat missing evidence as unknown, not a speculative exception.
- Agents MUST report justified exceptions separately in reviews rather than treating them as unconditional compliance.
- Agents MUST prioritize security, licensing, and data integrity, then existing correctness, required toolchain and platform constraints, explicit canonical requirements, recommendations, and cosmetic uniformity for conflicts within repository standardization.
- Agents MUST retain the precedence of higher-priority instructions.
- Agents MUST implement the closest technically correct authorized solution and document unresolved conflicts without weakening security checks.

### 7.6. Repository Review

- Agents MUST treat requirements in their owning rulesets as authoritative.
- Agents MUST NOT replace this review with a deterministic repository compliance script or automated generated-template drift gate.
- Agents MAY automate template generation, instruction-link validation, security scans, and deployment integrity checks.
- Agents MUST identify independently configured project roots and project-local compatibility exceptions during reviews.
- Agents MUST report an omitted or inaccessible project as an explicit coverage gap.
- Agents MUST identify the applicable rule, affected path, evidence, and consequence in findings.
- Agents MUST distinguish violations, justified exceptions, unresolved questions, and verified behavior in review reports.
- Agents MUST NOT treat missing evidence as establishing compliance.
- Agents MUST consider actual manifests, lockfiles, declared workspace membership, constraints, and consumers rather than file presence alone when assessing dependencies.
- Agents MUST keep audit-only requests read-only.
- Agents MUST NOT treat findings as authorization for fixes, migrations, license changes, dependency upgrades, publication, or deployment.
- Agents MUST distinguish agent review from executed functional, security, and platform verification.
- Agents MUST state reviewed scope and material limits in reports.
