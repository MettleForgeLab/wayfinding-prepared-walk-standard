# Repository Map

**Project:** Wayfinding Prepared Walk Standard  
**Status:** Proposed v0.1 publication structure  
**Scope:** Repository navigation and artifact placement  
**Authority:** Descriptive map, not normative specification

## Purpose

This file describes the intended public repository surface for the Wayfinding Prepared Walk Standard.

It helps readers and builders distinguish:

- the public entrance;
- project-governance records;
- normative specification files;
- annotated examples;
- runnable specimens;
- Potent architectures;
- reusable templates;
- validation and GitHub control surfaces.

This map describes an intended structure.

It does not claim that every listed file or directory already exists in the working root.

It does not authorize moving, renaming, deleting, copying, committing, or publishing any artifact.

## Public Reading Sequence

The intended public sequence is:

1. Specification
2. Annotated specimen
3. Runnable sandbox
4. Potent architectures
5. Reusable templates

The root `README.md` will provide the public entrance.

The `00_PROJECT` directory supports inspection of the repository itself. It is not part of the normative Prepared Walk standard.

## Target Repository Structure

```text
wayfinding-prepared-walk-standard/
|
|-- README.md
|-- LICENSE
|-- THIRD_PARTY_NOTICES.md
|-- .gitignore
|-- .gitattributes
|
|-- 00_PROJECT/
|   |-- PROJECT_CHARTER.md
|   |-- REPOSITORY_MAP.md
|   |-- PUBLICATION_BOUNDARY.md
|   |-- DECISION_LOG.md
|   |-- PATH_NORMALIZATION_LEDGER.md
|   `-- SOURCE_PUBLICATION_LEDGER.md
|
|-- 01_SPECIFICATION/
|   |-- PREPARED_WALK_STANDARD.md
|   |-- CONFORMANCE.md
|   |-- ROOM_ANATOMY.md
|   |-- SOURCE_HANDHOLD_SPEC.md
|   |-- BOUNDARY_CHARTER_SPEC.md
|   |-- READABLE_COMPANION_SPEC.md
|   |-- PUBLISHING_CONVENTIONS.md
|   `-- PREPARED_WALK_VALIDATION.md
|
|-- 02_ANNOTATED_SPECIMEN/
|   |-- PREPARED_WALK_001_ANNOTATED.md
|   `-- TRANSITION_MAP.md
|
|-- 03_PREPARED_WALK_001/
|   |-- Prepared_Walk_No_001.html
|   |-- MFL_Logo_2-Transp.png
|   `-- Environmental_Walk_Sandbox/
|       |-- SANDBOX_MANIFEST.md
|       |-- Source_Files/
|       `-- Support_Notes/
|
|-- 04_POTENTS/
|   |-- README.md
|   |
|   |-- Prepared_Walk_Specification_Potent/
|   |   |-- ENGINE/
|   |   |-- PAYLOAD/
|   |   `-- BOUNDARY.md
|   |
|   |-- Wayfinding_Potent/
|   |   |-- ENGINE/
|   |   |-- EXAMPLE_PAYLOAD/
|   |   `-- BOUNDARY.md
|   |
|   |-- POTENT_ROLE_CROSSWALK.md
|   `-- POTENT_FIELD_NORMALIZATION_MAP.md
|
|-- 05_TEMPLATES/
|   |-- EMPTY_PREPARED_WALK_BRIEF.md
|   |-- EMPTY_PREPARED_WALK.md
|   |-- EMPTY_ROUTE_CARD.md
|   |-- EMPTY_BOUNDARY_CHARTER.md
|   |-- EMPTY_ROOM.md
|   `-- EMPTY_RETURN_ROOM.md
|
|-- scripts/
|   |-- validate_repository.py
|   `-- generate_checksums.py
|
`-- .github/
    `-- workflows/
        `-- validate.yml
```

## Root Entrance

The root files orient the public reader and establish repository-wide controls.

### `README.md`

The public entrance.

It should explain:

- what a Prepared Walk is;
- what the repository contains;
- how to enter the material;
- what the project does not claim;
- how the specification, specimen, sandbox, Potents, and templates relate.

### `LICENSE`

Applies only to material the project has authority to license.

It must not silently relicense third-party source material.

### `THIRD_PARTY_NOTICES.md`

Records third-party artifacts, external rights boundaries, and publication conditions.

### `.gitignore`

Prevents unintended local, temporary, generated, secret-bearing, or operating-system files from entering version control.

### `.gitattributes`

Establishes text handling and line-ending behavior across platforms.

## `00_PROJECT`

`00_PROJECT` contains project-governance and publication-inspection surfaces.

These files describe:

- the project field;
- the intended repository structure;
- publication boundaries;
- recorded decisions;
- historical naming and path drift;
- source-publication status.

These files are not the normative Prepared Walk standard.

They govern how the repository is assembled, inspected, and published.

### `PROJECT_CHARTER.md`

Defines the active field, project promise, roles, boundaries, and change discipline.

### `REPOSITORY_MAP.md`

Describes the intended repository structure and the role of each artifact class.

### `PUBLICATION_BOUNDARY.md`

Defines what public repository presence, GitHub Pages rendering, and release distribution do and do not authorize.

### `DECISION_LOG.md`

Records consequential project decisions, including unresolved decisions and later revisions.

### `PATH_NORMALIZATION_LEDGER.md`

Records historical filenames, current paths, proposed canonical paths, affected references, and verification status.

### `SOURCE_PUBLICATION_LEDGER.md`

Records publication, provenance, rights, sensitivity, checksum, and redistribution decisions for source-bearing artifacts.

## `01_SPECIFICATION`

`01_SPECIFICATION` contains the normative Prepared Walk definition.

This directory establishes:

- required Prepared Walk architecture;
- room grammar;
- source-handhold requirements;
- boundary behavior;
- readable companion rules;
- publishing conventions;
- validation criteria;
- conformance meaning.

Normative requirements belong here.

Examples and implementations must not silently redefine them.

### `PREPARED_WALK_STANDARD.md`

Defines the Prepared Walk form, purpose, required architecture, and governing principles.

### `CONFORMANCE.md`

Defines what it means for a walk, room, return room, gate, or implementation to conform to the standard.

Conformance does not establish truth, adequacy, completeness, or domain correctness.

### `ROOM_ANATOMY.md`

Defines the required structure and function of forward and return rooms.

### `SOURCE_HANDHOLD_SPEC.md`

Defines filename, landing phrase, hit behavior, nearby reading area, source-contact, and return requirements.

### `BOUNDARY_CHARTER_SPEC.md`

Defines how route-wide and room-specific non-claims travel with observations.

### `READABLE_COMPANION_SPEC.md`

Defines how derivative reading surfaces are labeled and related back to primary sources.

### `PUBLISHING_CONVENTIONS.md`

Defines layout, typography, spacing, color use, room proportions, threshold treatment, and other publication conventions.

### `PREPARED_WALK_VALIDATION.md`

Defines the human validation checklist used before publication.

## `02_ANNOTATED_SPECIMEN`

`02_ANNOTATED_SPECIMEN` explains how Prepared Walk No. 001 operates.

The annotations may show:

- what each section is doing;
- how attention is prepared;
- how transitions change the reader’s posture;
- how observations receive boundaries;
- how the supported edge becomes a gate;
- how the gate becomes a turn;
- how returnability completes the walk.

Annotations explain the specimen.

They do not create new evidence about Renton.

### `PREPARED_WALK_001_ANNOTATED.md`

Presents the Environmental Review walk with builder-facing commentary.

### `TRANSITION_MAP.md`

Explains the movement between major sections:

- Trailhead to Route Question;
- Route Question to Boundary Charter;
- Boundary Charter to Forward Walk;
- final forward room to Gate;
- Gate to Turn Around;
- Return Walk to Bounded Close.

## `03_PREPARED_WALK_001`

`03_PREPARED_WALK_001` contains the reader-facing specimen and its bounded working sandbox.

### `Prepared_Walk_No_001.html`

The versioned reader-facing publication artifact.

### `MFL_Logo_2-Transp.png`

The Mettle Forge Lab visual asset used by the specimen, subject to publication confirmation.

### `Environmental_Walk_Sandbox`

The bounded worktable for the specimen.

It may contain:

- a sandbox manifest;
- primary source files;
- readable companions;
- support notes;
- gap records;
- route-specific artifacts.

The sandbox is not the full Renton corpus.

Its boundary must remain visible.

### `SANDBOX_MANIFEST.md`

Records what the sandbox contains, what it excludes, which route it supports, and what level of movement is permitted.

### `Source_Files`

Contains source-bearing artifacts cleared for inclusion.

A file’s presence here does not establish source authority, completeness, or redistribution rights.

### `Support_Notes`

Contains support status, gap boundaries, activation limits, and route-specific non-source artifacts.

Support notes are not primary evidence.

## GitHub Pages Relationship

The intended relationship is:

```text
repository file = versioned artifact
GitHub Pages = rendered access surface
source file = evidence surface
reader = holder of judgment
```

GitHub Pages may make the specimen easier to read.

It does not become the authority over the specimen or the source documents.

Pages deployment remains a separate publication step.

A Pages build must not silently alter:

- source filenames;
- landing phrases;
- room order;
- boundary language;
- return instructions;
- source-companion labels;
- route conclusions or non-claims.

## `04_POTENTS`

`04_POTENTS` contains two distinct Potent architectures.

### Prepared Walk Specification Potent

The Specification Potent supports:

- design;
- inspection;
- structure generation;
- formatter-ready preparation;
- validation;
- conformance review.

Its payload is the generic Prepared Walk specification.

It does not contain a corpus-specific walk.

It does not guide a particular evidence landscape.

### Wayfinding Potent

The Wayfinding Potent supports one bounded evidence landscape.

Its engine governs route behavior.

Its payload supplies:

- route-specific files;
- handholds;
- landings;
- boundaries;
- support notes;
- preserved gaps;
- source-return sequence;
- activation material.

The engine and payload remain visibly separate.

Payload content must not silently alter the engine.

Engine instructions must not silently claim authority over payload sources.

The project does not yet publish a conversion recipe between the two Potent types.

### `POTENT_ROLE_CROSSWALK.md`

Maps the roles and responsibilities of the Specification Potent and Wayfinding Potent without collapsing them into one architecture.

### `POTENT_FIELD_NORMALIZATION_MAP.md`

Maps equivalent packet fields, historical naming drift, canonical labels, and packet numbering conventions.

## Potent Numbering Convention

A GPT may contain twenty uploaded files.

Potent packet numbering begins at `00`.

Files `00` through `19` occupy the twenty available uploaded-file positions.

File number `20` is intentionally unused.

File number `21` always identifies the instruction set.

This convention makes two conditions visible:

- `00` confirms that the first packet file is present;
- `21` always identifies the instructions.

The absence of file `20` does not indicate a missing packet artifact.

## `05_TEMPLATES`

`05_TEMPLATES` contains reusable empty forms.

Templates may establish:

- required headings;
- route fields;
- room structure;
- boundary placement;
- return structure;
- closeout expectations.

Templates provide form.

They do not provide source validity, interpretation, or judgment.

A completed template is not automatically a conforming Prepared Walk.

### `EMPTY_PREPARED_WALK_BRIEF.md`

Captures the landscape, intended reader, route question, source boundary, permitted movement, prohibited conclusions, expected duration, and room count.

### `EMPTY_PREPARED_WALK.md`

Provides the complete empty publication architecture.

### `EMPTY_ROUTE_CARD.md`

Captures route identity, route question, source boundary, sequence, gate, and closeout.

### `EMPTY_BOUNDARY_CHARTER.md`

Provides a route-wide surface for visible non-claims and prohibited promotions.

### `EMPTY_ROOM.md`

Provides the forward-room grammar:

- Stand Here;
- Open;
- Find;
- Look Around;
- Carry This Boundary;
- Return Before Moving On.

### `EMPTY_RETURN_ROOM.md`

Provides the return-room grammar:

- Stand Here;
- Open;
- Find;
- Confirm;
- Carry This Boundary;
- Return.

## `scripts`

The `scripts` directory contains repository-integrity and validation tools.

Initial tooling may check:

- required files and paths;
- filename case;
- unresolved local paths;
- HTML links and assets;
- required forward-room structure;
- required return-room structure;
- forward and return correspondence;
- source-manifest coverage;
- checksum records;
- duplicate or case-colliding filenames;
- temporary or unintended files;
- possible secrets or private local paths.

Automation may verify declared structure.

It must not claim:

- domain truth;
- source authenticity;
- environmental or legal adequacy;
- causality;
- interpretation;
- human judgment.

### `validate_repository.py`

Checks repository structure and declared integrity conditions.

### `generate_checksums.py`

Generates cryptographic checksums for artifacts whose publication state permits hashing and recording.

A checksum confirms byte identity.

It does not establish authenticity or authority.

## `.github`

The `.github` directory contains GitHub-native controls.

The first public version may include:

- a validation workflow;
- bounded release checks;
- GitHub Pages deployment after review.

The following may wait until the standard settles:

- issue forms;
- Discussions;
- project boards;
- wiki surfaces;
- broad contribution automation;
- Potent-conversion request workflows.

### `workflows/validate.yml`

Runs declared repository checks in a repeatable GitHub environment.

A passing workflow establishes only that the declared checks passed.

It does not prove the evidence or interpretation.

## Ownership Map

### Mabel: Wayfinder GitHub

Primary ownership:

- repository entrance and navigation;
- project-boundary surfaces;
- publication and path ledgers;
- repository controls;
- validation tooling;
- Pages planning;
- integrity checks;
- release discipline.

### UncHenry: Wayfinder GitHub

Primary ownership:

- normative specification;
- annotated specimen;
- Potent role crosswalks;
- Potent normalization map;
- reusable templates.

### Porter

Porter remains the human artifact steward, continuity carrier, practical operator, and authorization holder for consequential repository actions.

### Shared Review

Joint-review surfaces include:

- canonical filenames;
- historical path normalization;
- source-publication decisions;
- Potent engine and payload boundaries;
- conformance implementation;
- readable companion labeling;
- specimen-to-standard correspondence;
- forward-room and return-room correspondence;
- release readiness.

Ownership supports clear work.

It does not create unilateral authority over shared seams.

## Current Assembly Boundary

The working root currently contains a source assembly.

The assembly has not yet been reorganized into this target structure.

This map does not authorize:

- moving files;
- renaming files;
- deleting files;
- copying source material;
- publishing source PDFs;
- altering Potent packets;
- performing Git operations;
- creating commits;
- pushing branches;
- creating tags;
- publishing releases;
- deploying GitHub Pages.

Each consequential action requires separate inspection and authorization.

## Navigation Rule

A reader should always be able to tell whether an artifact is:

- normative;
- descriptive;
- illustrative;
- executable;
- source-bearing;
- derivative;
- historical;
- governance-related.

Fields may interact.

They must not collapse.

## Held Line

The map makes the workbench visible.

It does not move the work.