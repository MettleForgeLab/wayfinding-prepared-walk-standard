# Publication Boundary

**Project:** Wayfinding Prepared Walk Standard  
**Status:** v0.1 working boundary  
**Applies to:** Public repository, GitHub Pages, release artifacts, Potent materials, and distributed sandboxes  
**Authority:** Project publication control, not source authority

## Purpose

This file defines what publication through the Wayfinding Prepared Walk Standard repository does and does not authorize.

GitHub is a publication and verification surface.

It is not the authority over the evidence.

Repository presence may make an artifact:

- visible;
- versioned;
- downloadable;
- inspectable;
- reproducible;
- easier to navigate.

Repository presence does not establish that an artifact is:

- true;
- complete;
- authentic;
- authoritative;
- correctly interpreted;
- legally redistributable;
- suitable for a domain conclusion.

Publication supports access.

It does not settle meaning.

## Active Field

This boundary governs:

- what may enter the public repository;
- what requires explicit publication review;
- how third-party material is handled;
- how source and derivative artifacts are distinguished;
- how GitHub Pages relates to versioned repository artifacts;
- how sandboxes and Potent materials are published;
- what must be checked before a public push or release.

This boundary does not determine:

- what a source means;
- whether a source is correct;
- whether a corpus is complete;
- whether a route is well interpreted;
- whether a domain conclusion is justified.

## Governing Non-Claims

The project holds the following publication boundaries:

- public availability is not redistribution permission;
- repository presence is not source authority;
- source presence is not source completeness;
- checksum agreement is not source authenticity;
- readable text is not interpretation;
- readable companion is not primary source;
- manifest presence is not validation;
- conformance is not correctness;
- Pages rendering is not canonical evidence;
- a published route is not a published conclusion;
- a published Potent is not delegated human authority;
- careful preparation is not legitimacy;
- fluent presentation is not proof.

These distinctions are operating controls.

They are not ornamental disclaimers.

## Artifact Classes

Every published artifact should be identifiable as one of the following:

### Project-Governance Artifact

Examples:

- project charter;
- repository map;
- publication boundary;
- decision log;
- path-normalization ledger;
- source-publication ledger.

These artifacts govern repository work.

They do not govern the meaning of the evidence.

### Normative Specification Artifact

Examples:

- Prepared Walk standard;
- room anatomy;
- handhold specification;
- boundary charter specification;
- conformance requirements;
- validation requirements.

These artifacts define the Prepared Walk form.

They do not certify any particular corpus.

### Specimen Artifact

Examples:

- Prepared Walk No. 001;
- annotated specimen;
- transition map.

A specimen demonstrates the form.

It does not become the definition of every future walk.

### Source Artifact

A source artifact is an original or externally issued record used by a walk.

Examples may include:

- PDFs;
- public records;
- agency documents;
- reports;
- appendices;
- maps;
- correspondence;
- meeting materials;
- source HTML.

Source artifacts remain governed by their own provenance, rights, and evidentiary conditions.

### Readable Companion

A readable companion is a derivative surface created to improve search, rendering, or access.

It is not the primary source.

### Support Artifact

Examples:

- support notes;
- gap records;
- activation boundaries;
- route manifests;
- internal route cards;
- verification records.

Support artifacts help govern the walk.

They are not primary evidence.

### Potent Engine Artifact

An engine artifact defines behavior, sequence, stopping, return, failure response, and boundary discipline.

It must remain distinct from corpus-specific payload material.

### Potent Payload Artifact

A payload artifact supplies one bounded route terrain.

It may contain:

- route identity;
- route question;
- manifest;
- source inventory;
- handholds;
- landings;
- mandatory non-claims;
- preserved gaps;
- source-return sequence;
- activation material.

Payload content must not silently become engine instruction.

### Repository Tooling Artifact

Examples:

- validation scripts;
- checksum tools;
- GitHub workflows;
- Pages deployment controls;
- release checks.

Tooling verifies declared conditions.

It does not establish domain truth.

## Material That May Be Published After Review

The following classes may enter the public repository after appropriate review:

- Mettle Forge Lab-authored project documentation;
- the Prepared Walk specification;
- conformance and validation documentation;
- the annotated specimen;
- the Prepared Walk HTML artifact;
- reusable templates;
- repository validation scripts;
- publication and provenance ledgers;
- Potent architecture files cleared for release;
- source manifests;
- checksums;
- retrieval instructions;
- readable companions clearly labeled as derivative;
- Mettle Forge Lab visual assets where publication rights are confirmed.

Publication remains artifact-specific.

Approval of one file does not authorize adjacent files.

Approval of one directory does not authorize all of its contents.

## Material Requiring an Explicit Publication Decision

The following must not be published merely because they are present in the working root:

- third-party PDFs;
- third-party HTML captures;
- extracted text derived from third-party files;
- agency documents;
- public-record copies;
- correspondence;
- source binaries;
- historical archives;
- files containing personal information;
- files containing sensitive metadata;
- files with unclear ownership;
- files with unclear redistribution status;
- Potent payload files containing restricted source material;
- copied `.git` directories;
- old repository histories;
- local logs;
- private handoff messages;
- files containing local machine paths;
- files containing usernames, credentials, tokens, or keys.

Each such artifact requires a recorded decision in:

`00_PROJECT/SOURCE_PUBLICATION_LEDGER.md`

Presence in the working assembly is not publication permission.

## Publication States

Every third-party or source-derived artifact intended for public distribution should receive one publication state.

### `approved_for_repository`

The artifact has been reviewed and may be stored in the public Git repository.

### `approved_for_release_only`

The artifact may be attached to a release but should not enter ordinary repository history.

### `reference_only`

The repository may publish:

- a retrieval location;
- a citation;
- a checksum;
- a manifest record;
- a source description.

The artifact itself remains external.

### `readable_companion_only`

A clearly labeled derivative reading surface may be published while the primary source remains external.

### `withheld`

The artifact is intentionally excluded from public distribution.

### `pending_review`

No publication decision has been made.

`pending_review` is not permission.

Silence is not permission.

## Source Publication Ledger Requirements

Before a third-party or source-derived artifact is included publicly, the ledger should record:

- canonical repository-facing identifier;
- original filename;
- proposed repository path;
- source title;
- original publisher or custodian;
- original retrieval location;
- retrieval date;
- file size;
- cryptographic checksum;
- media type;
- rights or license information;
- redistribution review status;
- personal or sensitive information review;
- embedded-file or attachment review where relevant;
- readable companion status;
- relationship to the Prepared Walk;
- verification status;
- publication state;
- reviewer;
- decision date;
- unresolved questions;
- notes.

A ledger entry records a decision surface.

It does not create rights that do not otherwise exist.

## Third-Party License Boundary

The root repository license applies only to material the project has authority to license.

It must not silently relicense third-party source documents.

Third-party material should be identified through:

- `THIRD_PARTY_NOTICES.md`;
- source-level notices;
- publication-ledger entries;
- directory-level README files where needed;
- original rights statements where available.

Where licensing or redistribution remains unclear, publish a source reference rather than the file.

## Source Alternatives

When a source file should not be stored directly, the repository may preserve returnability through:

```text
SOURCE_MANIFEST.md
SOURCE_RETRIEVAL.md
CHECKSUMS.sha256
READABLE_COMPANIONS/
SUPPORT_NOTES/
```

A retrieval record should provide enough information for a reviewer to locate the intended source where lawful and practical.

A checksum can confirm that two available files are byte-identical.

A checksum cannot establish that a file is:

- authentic;
- complete;
- authoritative;
- correctly interpreted;
- the latest available version.

## Readable Companion Boundary

A readable companion exists to support navigation when the primary source is difficult to search or render.

Every readable companion must be labeled clearly.

The label should identify:

- the primary source it accompanies;
- how the companion was produced;
- whether formatting changed;
- whether text may be incomplete;
- whether tables were altered or lost;
- whether images were omitted;
- whether footnotes were omitted;
- whether attachments were omitted;
- whether page layout changed;
- how to return to the primary source.

A readable companion must not be presented as the original source.

Search success in the companion is not proof that the same text is represented identically in the primary file.

Readable-companion availability is not source completeness.

## Prepared Walk Sandbox Boundary

A sandbox is a bounded worktable.

It is not the full archive.

A sandbox manifest should state:

- which files are included;
- which files are excluded;
- which route the sandbox supports;
- what level of movement is permitted;
- which gaps remain open;
- which files are primary sources;
- which files are readable companions;
- which files are support notes;
- which files are route-control artifacts;
- whether every artifact is cleared for public redistribution.

A sandbox does not make evidence smaller.

It makes the next permitted step visible.

## Prepared Walk Publication Boundary

A published Prepared Walk may establish:

- a bounded route question;
- named source files;
- precise landing phrases;
- observation prompts;
- visible non-claims;
- a supported edge;
- a turn-around;
- a return sequence;
- a bounded close.

A published Prepared Walk does not establish:

- source authenticity;
- corpus completeness;
- legal adequacy;
- environmental adequacy;
- causation;
- fault;
- authority;
- compliance;
- final interpretation.

The route supports movement.

It does not inherit the authority of the source.

## Potent Publication Boundary

Published Potent materials must keep engine and payload distinct.

### Engine May Define

- route behavior;
- activation rules;
- stopping behavior;
- observation handling;
- boundary preservation;
- return discipline;
- failure responses;
- closeout behavior.

### Payload May Contain

- route card;
- manifest;
- source inventory;
- handholds;
- landings;
- non-claims;
- support notes;
- preserved gaps;
- corpus-specific activation material.

Payload content must not silently alter the engine.

Engine instructions must not silently claim authority over payload sources.

## Potent Architecture Boundary

The Prepared Walk Specification Potent and the Wayfinding Potent remain separate architectures.

The Specification Potent knows how Prepared Walks are made, reviewed, and assessed.

The Wayfinding Potent knows how to guide one particular landscape.

The initial public release will not include a recipe for converting an arbitrary Potent into a Wayfinding Potent.

A visible relationship between the two architectures is not yet a settled conversion method.

## Potent Numbering Boundary

A GPT may contain twenty uploaded files.

Packet numbering begins at `00`.

Files `00` through `19` occupy the twenty available uploaded-file positions.

File `20` is intentionally unused.

File `21` identifies the instruction set.

The absence of file `20` is intentional.

It does not indicate an incomplete packet.

## GitHub Pages Boundary

GitHub Pages may provide a reader-friendly rendering of the Prepared Walk specimen.

The Pages surface must preserve a visible path back to the versioned repository artifact.

Pages deployment must not silently:

- rewrite source filenames;
- alter landing phrases;
- remove boundary language;
- change room order;
- insert new interpretive claims;
- substitute readable companions for primary sources without labeling;
- change the supported edge;
- alter the return sequence;
- make the rendered page appear to be the evidence authority.

The relationship remains:

```text
repository artifact = versioned publication object
Pages surface = rendered access
source file = evidence surface
reader = holder of judgment
```

A Pages rendering is an access surface.

It is not the canonical evidence.

## Repository History Boundary

Large binaries and restricted sources must not be committed before publication review.

Removing a file in a later commit does not remove it from Git history.

Before the first source-file commit, review:

- redistribution status;
- repository size;
- binary history cost;
- Git host limits;
- clone burden;
- whether Git Large File Storage is appropriate;
- whether release assets are more appropriate;
- whether external retrieval is more appropriate.

Do not use Git history as temporary storage for undecided source material.

## Naming and Path Boundary

Historical naming and path drift must be recorded before normalization.

Do not silently rename or relocate artifacts merely to make the repository look cleaner.

Before a path change, record:

- current filename;
- current path;
- proposed canonical filename;
- proposed canonical path;
- reason for change;
- affected references;
- verification status;
- copy status;
- approval status.

The governing record is:

`00_PROJECT/PATH_NORMALIZATION_LEDGER.md`

A path may be normalized.

History must remain inspectable.

## Sensitive and Local Material

The public repository must not include:

- credentials;
- access tokens;
- private keys;
- passwords;
- local usernames;
- private email addresses where not intentionally published;
- absolute local machine paths;
- system-specific temporary directories;
- editor swap files;
- operating-system metadata;
- hidden source caches;
- unreviewed logs;
- private handoff messages;
- personal or sensitive data without a recorded publication basis.

Automated scanning may assist this review.

Human review remains required.

## Validation Boundary

Repository validation may check:

- required files;
- required directories;
- path consistency;
- filename case;
- HTML asset links;
- internal links;
- fragment identifiers;
- room structure;
- forward and return correspondence;
- source-manifest coverage;
- checksums;
- temporary files;
- possible secrets;
- local machine paths.

Validation does not establish:

- truth;
- source authenticity;
- source completeness;
- legal adequacy;
- environmental adequacy;
- causality;
- interpretation;
- human judgment.

A passing validator means only that the declared checks passed.

## Pre-Publication Checks

Before any public push or release, verify:

1. Every included source has a publication state.
2. Every third-party artifact has a rights boundary.
3. No unintended local paths remain.
4. No secrets or sensitive material are present.
5. HTML links and assets resolve.
6. Readable companions are labeled.
7. Sandbox contents match the sandbox manifest.
8. Filenames behave consistently across case-sensitive and case-insensitive systems.
9. Checksums are current.
10. Repository size remains practical.
11. The root license does not overreach.
12. Release notes state unresolved limits.
13. The published surface contains no mixed draft and final states.
14. Potent engine and payload boundaries remain visible.
15. The specimen remains distinct from the standard.
16. A human has authorized publication.

Passing these checks does not prove the evidence.

It establishes only that the publication surface has been reviewed against its declared controls.

## Release Boundary

A public release should not occur until:

- normative files have been reviewed;
- the specimen has been verified;
- source-publication decisions are recorded;
- repository validation passes;
- license boundaries are explicit;
- unresolved seams are named;
- the release candidate has been inspected;
- human authorization has been given.

Release readiness is not release authorization.

A release candidate is not a final release.

A tag is not evidence authority.

## Action Authorization

This boundary file does not authorize publication by itself.

It does not authorize:

- source movement;
- renaming;
- deletion;
- copying;
- Git initialization;
- Git commits;
- pushes;
- tags;
- releases;
- GitHub Pages deployment;
- PDF redistribution;
- Potent packet alteration.

Each consequential action requires separate, explicit human authorization.

## Responsibility

Mabel: Wayfinder GitHub maintains this publication-boundary surface.

UncHenry: Wayfinder GitHub retains authority over the normative specification field.

Porter remains the human artifact steward and authorization holder for consequential repository actions.

Shared seams require joint review.

AI may assist structure.

Human responsibility does not transfer.

## Held Line

Publish the route without promoting it into authority.

Preserve the source without claiming ownership of its meaning.

Make the boundary visible before the artifact travels.