# Path Normalization Ledger

**Project:** Wayfinding Prepared Walk Standard  
**Status:** Initial seam inventory  
**Opened:** 2026-07-10  
**Maintainer:** Mabel: Wayfinder GitHub  
**Human authorization holder:** Porter

## Purpose

This ledger records naming, path, extension, encoding, and portability seams before any normalization occurs.

It exists to prevent historical drift from being silently smoothed over.

A proposed path is not an authorized path change.

No entry in this ledger authorizes:

- moving a file or directory;
- renaming a file or directory;
- deleting an artifact;
- copying an artifact;
- rewriting references;
- changing an extension;
- changing file contents;
- committing a normalized structure;
- publishing a normalized structure.

Every consequential change requires separate inspection and human authorization.

## Governing Principles

The ledger holds the following distinctions:

- current path is not canonical path;
- proposed path is not approved path;
- historical irregularity is not error by default;
- portability improvement is not permission to rewrite history;
- a copied file is not a verified migration;
- a working local reference is not a portable reference;
- filename consistency is not source validity;
- clean appearance is not structural correctness.

The purpose of normalization is to make paths inspectable and portable without erasing lineage.

## Status Vocabulary

### Verification Status

#### `unverified`

The seam has been reported but has not been inspected directly.

#### `partially_verified`

One or more relevant artifacts have been inspected, but the complete path or reference field remains incomplete.

#### `verified`

The current names, paths, case, and affected references have been inspected.

#### `blocked`

Verification cannot proceed with the currently available material.

### Approval Status

#### `not_authorized`

No normalization action may occur.

#### `review_requested`

The seam is ready for joint review.

#### `approved_for_copy_test`

A verified copy may be created at a proposed destination.

The original must remain untouched.

#### `approved_for_normalization`

The specific recorded change has received human authorization.

#### `completed_and_verified`

The authorized change was completed and checked.

No entry should advance to a later approval state without a recorded authorizer and date.

## Required Entry Fields

Every normalization entry must include:

- entry ID;
- seam;
- current state;
- proposed state;
- reason;
- affected references;
- verification status;
- approval status.

Where known, an entry should also include:

- discovery date;
- discoverer;
- exact current path;
- exact proposed path;
- current checksum;
- proposed checksum;
- copy-test location;
- authorizing human;
- action date;
- post-action verification;
- rollback path;
- unresolved questions.

## Entry Summary

| ID | Seam | Verification | Approval |
|---|---|---|---|
| PATH-001 | Historical `02_SOURCE_FILES` versus current `Source_Files` | `partially_verified` | `not_authorized` |
| PATH-002 | Historical `03_SUPPORT_NOTES` versus current `Support_Notes` | `partially_verified` | `not_authorized` |
| PATH-003 | DNS readable companion compatibility filename | `verified` | `not_authorized` |
| PATH-004 | Environmental README role and location | `partially_verified` | `not_authorized` |
| PATH-005 | Historical absolute packet roots | `unverified` | `not_authorized` |
| PATH-006 | HTML asset placement and logo path | `partially_verified` | `not_authorized` |
| PATH-007 | Spaces and typographic dashes in filenames | `partially_verified` | `not_authorized` |
| PATH-008 | Case-sensitive portability | `unverified` | `not_authorized` |
| PATH-009 | Structured records stored under `.md` | `unverified` | `not_authorized` |
| PATH-010 | Possible apostrophe-encoding issue | `partially_verified` | `not_authorized` |

## Initial Entries

### PATH-001 — Historical Source Directory Naming

**Seam:** Historical `02_SOURCE_FILES` versus current `Source_Files`

**Current state:**

Historical route and packet materials use:

`02_SOURCE_FILES`

The proposed public repository structure uses:

`Source_Files`

The complete current directory inventory has not yet been compared across:

- Environmental Walk sandbox;
- Funding Walk sandbox;
- Maintenance Walk sandbox;
- Environmental Potent packet;
- Funding Potent packet;
- Maintenance Potent packet;
- Prepared Walk No. 001 HTML;
- route manifests;
- landing records;
- support notes.

**Environmental Walk review record — 2026-07-10**

The Environmental sandbox manifest now records:

- current assembly directory: `Source_Files`;
- historical reader-artifact references: `02_SOURCE_FILES`;
- proposed public sandbox directory: `Source_Files`;
- five current artifacts under the Environmental `Source_Files` directory.

This verifies the Environmental instance of the seam.

It does not verify the Funding Walk, Maintenance Walk, or all Potent references.

**Proposed state:**

Select one canonical public directory name only after a read-only inventory and reference scan.

Possible public form:

`Source_Files`

Historical references to `02_SOURCE_FILES` should remain visible in:

- this ledger;
- historical artifacts;
- migration notes;
- crosswalks where needed.

Any path change should be copy-first and separately authorized.

**Reason:**

A canonical public path may improve:

- readability;
- portability;
- repository navigation;
- validator behavior;
- consistency across sandboxes.

Normalization must not break existing route references or conceal historical packet structure.

**Affected references:**

- Prepared Walk HTML;
- Potent route cards;
- route manifests;
- packet structure files;
- landing records;
- source-return sequences;
- activation shells;
- sandbox manifests;
- validation scripts;
- future GitHub Pages links.

**Verification status:** `partially_verified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Which directory names physically exist in each sandbox?
- Do any packets depend on the numeric prefix for ordering?
- Do any HTML or Markdown files contain exact relative links?
- Should the public form preserve numeric prefixes?
- Would aliases or redirect records be needed?

**Action boundary:**

No directory may be moved, renamed, copied, or rewritten under this entry.

---

### PATH-002 — Historical Support Directory Naming

**Seam:** Historical `03_SUPPORT_NOTES` versus current `Support_Notes`

**Current state:**

Historical route and packet materials use:

`03_SUPPORT_NOTES`

The proposed public repository structure uses:

`Support_Notes`

The complete current directory inventory has not yet been compared across all three sandboxes and Potent packets.

**Environmental Walk review record — 2026-07-10**

The Environmental sandbox manifest now records:

- current assembly directory: `Support_Notes`;
- historical reader-artifact references: `03_SUPPORT_NOTES`;
- proposed public sandbox directory: `Support_Notes`;
- two current artifacts under the Environmental `Support_Notes` directory.

This verifies the Environmental instance of the seam.

It does not verify the Funding Walk, Maintenance Walk, or all Potent references.

**Proposed state:**

Select one canonical public directory name after read-only inventory and affected-reference review.

Possible public form:

`Support_Notes`

Historical references to `03_SUPPORT_NOTES` should remain visible where they describe the original packet structure.

**Reason:**

The public repository should present one legible support-note location without silently breaking route-control references.

The numeric prefix may carry ordering or packet meaning and should not be removed without review.

**Affected references:**

- Prepared Walk No. 001 HTML;
- environmental gap-boundary note;
- route manifests;
- activation shells;
- packet structure files;
- source-return sequences;
- sandbox manifests;
- validation scripts;
- future Pages links.

**Verification status:** `partially_verified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Does `03_SUPPORT_NOTES` exist physically in the current assembly?
- Does `Support_Notes` exist physically?
- Are both present?
- Does the numeric prefix carry execution order?
- Are any support-note links embedded in HTML?
- Should public and historical structures remain separate?

**Action boundary:**

No support-note directory may be moved, renamed, copied, or rewritten under this entry.

---

### PATH-003 — DNS Readable Companion Compatibility Filename

**Seam:** A constructed DNS readable companion intentionally retains the bare `.html` filename for compatibility. The live Walk and Potent route now use that same filename. The artifact’s internal source note still mentions `_READABLE.html`.

**Current state:**

The inspected working file is:

`0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html`

The recorded working path is:

`03B – Walking with Evidence-Sandboxes/Environmental_Walk/Source_Files/0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html`

The file identifies itself as:

`Constructed readable source surface`

It states that Mettle Forge Lab prepared the file from a locally saved Sound Transit HTML page because the original local rendering depended on remote CSS, JavaScript, SVG, and relative web assets.

The file preserves:

- the Sound Transit page title;
- the page-description text used by the route;
- visible document labels;
- visible metadata;
- link targets;
- the original Sound Transit page URL;
- a boundary stating that the readable file does not replace the raw HTML or linked PDF sources.

The inspected artifact is classified as:

```yaml
artifact_class: readable_companion
source_status: project_constructed_derivative
primary_source: false
filename_policy: intentional_compatibility_name
current_filename: 0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html
rename_planned: false
return_level: companion_level
primary_source_return_complete: false
```

**Human rationale record — 2026-07-10**

Porter reports that the bare `.html` filename was intentionally retained so the already prepared Potent and Walk could continue resolving the artifact without a broad reference rewrite.

The file stands in for a locally unusable rendering surface while disclosing its constructed status inside the artifact.

This is intentional compatibility preservation, not an attempt to present the readable companion as original source HTML.

**Artifact inspection record — 2026-07-10**

- SHA-256: `e203abfcfe9053157f3505429e25ff302240370755c221e1a281379e32a805f7`
- UTF-8: verified
- UTF-8 byte-order mark: absent
- canonical handhold: `does not have a probable significant adverse impact on the environment`
- observed handhold hit count: `1`
- external CSS dependencies: none
- external JavaScript dependencies: none
- image or font dependencies: none
- root-relative document links: `9`
- Windows absolute paths: none observed

The file is visually self-contained, but its root-relative PDF links require a defined publication base or later authorized link treatment.

**Live route reference-alignment record — 2026-07-10**

The active human and Potent route surfaces now use the same bare compatibility filename.

Verified reference surfaces:

- reader-facing Prepared Walk, Forward Room 2;
- reader-facing Prepared Walk, Return Room 2;
- annotated specimen, Forward Room 2;
- annotated specimen, Return Room 2;
- DNS surface index;
- Environmental route handholds;
- Environmental forward source-return sequence;
- Environmental backward source-return sequence.

The reader-facing Prepared Walk contains:

- `_READABLE.html` references: `0`;
- bare DNS compatibility-path references: `2`.

The annotated specimen contains:

- `_READABLE.html` references: `0`;
- bare DNS compatibility-path references: `2`.

The Potent route uses the visible phrase:

`does not have a probable significant adverse impact on the environment`

for both forward touch and backward return.

The raw DOM identifiers listed in the deeper DNS surface index are not required by the live route completion path.

Reference-surface checksums after alignment:

- reader-facing Prepared Walk SHA-256: `ba50f7e71cbcd96de5e19af282fb491ace9c1eab3e0f5b5b1a8ddda1a5df34dd`;
- annotated specimen SHA-256: `1a985b42bddc6ea58b33b638b2aa333895580e6654bdd88bdd89d8f46a46eac6`.

**Resolution state**

```yaml
filename_resolution: live_route_aligned
canonical_compatibility_filename: 0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html
walk_reference_aligned: true
annotated_specimen_reference_aligned: true
potent_forward_reference_aligned: true
potent_return_reference_aligned: true
rename_required: false
route_return_level: companion_level
primary_source_return_complete: false
```

No DNS filename normalization action remains necessary for the active route.

**Internal-label seam**

Inside the readable companion, the source-note block still labels:

`0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS_READABLE.html`

as the readable companion filename.

That internal note does not match the intentionally retained compatibility filename.

A later content edit may explain the compatibility policy directly inside the artifact.

That edit is not required to preserve the live route path, and it is not authorized by this ledger.

**Proposed state:**

Preserve the current bare `.html` filename as the canonical compatibility filename for this specimen.

Do not rename the readable companion.

Keep the artifact visibly classified as a constructed readable companion and preserve companion-level return.

Treat any later internal-note or root-relative-link repair as a separately reviewed content or publication action.

**Reason:**

The compatibility filename preserves route continuity while the artifact itself carries the provenance and derivative boundary.

The aligned human and Potent routes now reach and return to the same visible handhold without duplicate files or filename aliases.

The ledger records why the bare filename is intentional so continuity is not mistaken for primary-source identity.

**Affected references:**

- Prepared Walk No. 001;
- annotated specimen;
- Environmental sandbox manifest;
- DNS surface index;
- Environmental route handholds;
- source-return sequence;
- source-publication ledger;
- readable-companion records;
- validation tooling;
- GitHub Pages links.

**Verification status:** `verified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Does the preserved raw local HTML exist beside the readable companion?
- What checksum identifies the raw local HTML?
- Is the primary DNS PDF present in the bounded packet or only externally linked?
- Should root-relative PDF links remain, become complete URLs, or be handled through a publication base?
- Is the constructed companion cleared for public publication?
- Should the internal filename note be amended after separate authorization?

**Action boundary:**

No filename change, alias, copy, content edit, link rewrite, route rewrite, or publication action is authorized.

The verified filename resolution records the current route state. It does not authorize distribution.


---

### PATH-004 — Environmental README Role and Location

**Seam:** README location and role differ across packet, sandbox, and proposed repository structures.

**Current state:**

Prepared Walk No. 001 references:

`00_README_ENVIRONMENTAL_REVIEW_POTENT.md`

The Environmental sandbox manifest records the current working path as:

`03B – Walking with Evidence-Sandboxes/Environmental_Walk/Source_Files/00_README_ENVIRONMENTAL_REVIEW_POTENT.md`

The manifest classifies the file as:

`packet_boundary`

It also records the file as project-authored route-support material used by Forward Room 0.

The proposed repository path is:

`03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/00_README_ENVIRONMENTAL_REVIEW_POTENT.md`

The complete Potent-side role and dependency field remain unresolved.

**Proposed state:**

Inspect the actual file and the Environmental Potent references before approving a copy location.

The current proposed public role is:

- packet-boundary artifact inside the specimen sandbox;
- project-authored support material;
- not primary evidence.

If a second Potent-side copy is needed, each copy must have a distinct declared role and a verified reference path.

**Reason:**

A README can orient a person, govern a packet, or act as a route landing.

Those functions must not collapse silently.

**Affected references:**

- Prepared Walk Room 0;
- Environmental Potent packet;
- sandbox manifest;
- route manifest;
- packet identity;
- source-return sequence;
- repository map;
- validation tooling.

**Verification status:** `partially_verified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Does the Potent engine depend on the current working path?
- Is the manifest classification complete?
- Is the file safe for public release?
- Should a public sandbox README be derived from it rather than copied directly?
- Does Room 0 require the exact historical filename?
- Would a second role-specific copy create duplicate authority?

**Action boundary:**

No move, copy, rename, duplication, or role reassignment is authorized.

---

### PATH-005 — Historical Absolute Packet Roots

**Seam:** Older packet materials may contain machine-specific absolute paths.

**Current state:**

A known historical example is:

`C:\DAISY_RENTON_WALK_SANDBOX_001`

Other absolute roots may exist.

The complete reference field has not yet been scanned.

**Proposed state:**

Inventory every absolute local path.

Classify each occurrence as:

- historical evidence;
- active runtime dependency;
- documentation example;
- broken reference;
- private machine detail;
- migration candidate.

Public-facing active references should eventually use repository-relative paths where practical.

Historical references should remain visible in:

- this ledger;
- decision records;
- historical artifacts;
- migration notes.

**Reason:**

Absolute local paths are:

- non-portable;
- machine-specific;
- fragile;
- capable of exposing internal structure;
- likely to fail in GitHub Actions or Pages.

The historical path may still be meaningful as evidence of the original packet environment.

**Affected references:**

- route cards;
- packet identity files;
- manifests;
- activation shells;
- source-return sequences;
- support notes;
- scripts;
- generated reports;
- Potent payloads;
- historical handoff files.

**Verification status:** `unverified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- How many absolute paths exist?
- Which remain active dependencies?
- Which should remain as historical quotations?
- Do any contain usernames or private directories?
- Should a validator allow explicitly declared historical exceptions?
- Are any paths embedded in generated artifacts?

**Intentional exception:**

The historical path quoted above is intentionally present in this ledger.

Its presence here does not make it an active repository path.

**Action boundary:**

No reference rewrite is authorized.

---

### PATH-006 — HTML Asset Placement and Logo Path

**Seam:** HTML documents refer to the Mettle Forge Lab logo through relative paths that may depend on current file placement.

**Current state:**

Prepared Walk No. 001 refers to:

`MFL_Logo_2-Transp.png`

The proposed repository places the logo beside:

`Prepared_Walk_No_001.html`

Other HTML artifacts may also refer to the same logo from different directories.

Known or likely affected publications include:

- Prepared Walk No. 001;
- Walking with Evidence;
- DataDiddler Navigator Dossier;
- future GitHub Pages surfaces.

The actual current asset placement has not yet been fully inventoried.

**Proposed state:**

Choose an explicit asset strategy after inventory.

Possible strategies include:

1. artifact-local logo copies;
2. one shared repository asset directory;
3. a Pages build step that copies the logo;
4. repository-relative paths rewritten during publication;
5. separate historical and public asset layouts.

The chosen strategy must preserve offline readability where intended.

**Reason:**

Relative asset links can work in one local folder and fail after:

- repository reorganization;
- GitHub Pages deployment;
- direct HTML download;
- case-sensitive builds;
- release packaging.

**Affected references:**

- HTML `img` elements;
- root README;
- Pages deployment;
- release packaging;
- repository map;
- source-publication ledger;
- visual-asset rights review;
- validation tooling.

**Verification status:** `partially_verified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Where does the logo currently exist?
- Is there one canonical binary or several copies?
- Are all copies byte-identical?
- Is the logo cleared for public reuse?
- Should each HTML artifact remain self-contained?
- What base path will GitHub Pages use?

**Action boundary:**

No asset copy, move, rename, or HTML rewrite is authorized.

---

### PATH-007 — Spaces and Typographic Dashes in Filenames

**Seam:** Current filenames include spaces, typographic dashes, and other non-ASCII punctuation.

**Current state:**

Known examples include:

- `03A – Walking with Evidence.html`
- `03C – Prepared Walk No. 001.html`
- `02 – DataDiddler Navigator Dossier.html`

The dash character is typographic rather than an ASCII hyphen.

Other files may contain:

- curly apostrophes;
- en dashes;
- em dashes;
- multiple spaces;
- punctuation significant to shell or URL handling.

**Proposed state:**

Preserve current names until:

- exact filenames are inventoried;
- links are scanned;
- Git behavior is inspected;
- GitHub Pages behavior is tested;
- Unicode normalization is compared;
- a public naming policy is adopted.

Possible future public forms may use ASCII-safe names, but only through an explicit normalization plan.

**Reason:**

Typographic punctuation can create problems in:

- PowerShell;
- URLs;
- Markdown links;
- shell scripts;
- copy and paste;
- Unicode normalization;
- ZIP archives;
- cross-platform clones;
- GitHub Pages routing.

The current names may also carry historical or sequencing meaning.

**Affected references:**

- repository tree;
- README links;
- HTML links;
- release assets;
- Pages URLs;
- PowerShell commands;
- validation scripts;
- handoff notes;
- archival references.

**Verification status:** `partially_verified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Which files contain typographic punctuation?
- Are any visually identical names byte-different?
- Should public canonical filenames use ASCII?
- Should original names remain in a historical assembly?
- Are redirects needed for Pages?
- Will Windows and Linux resolve the same names?

**Action boundary:**

No filename normalization is authorized.

---

### PATH-008 — Case-Sensitive Portability

**Seam:** The working root is on Windows, while GitHub Actions and Pages may use case-sensitive systems.

**Current state:**

Windows may resolve references despite differences in filename case.

The repository has not yet been scanned for:

- case-colliding filenames;
- links with incorrect case;
- image references with incorrect case;
- directory references with inconsistent case;
- names differing only by capitalization.

**Proposed state:**

Before public reorganization or Git operations, run a read-only case audit.

The audit should compare:

- actual filesystem names;
- HTML references;
- Markdown references;
- manifests;
- scripts;
- Potent packet paths;
- proposed repository paths.

Adopt exact-case canonical references.

**Reason:**

A repository may work locally on Windows and fail in:

- Linux-based GitHub Actions;
- GitHub Pages;
- Docker;
- case-sensitive filesystems;
- external contributor environments.

**Affected references:**

- entire repository;
- HTML assets;
- source links;
- Markdown links;
- Python scripts;
- PowerShell scripts;
- manifests;
- GitHub workflows.

**Verification status:** `unverified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Are any filenames case-colliding?
- Are any HTML references case-inexact?
- Does the current archive contain both upper- and lower-case forms?
- Should validation fail or warn on case drift?
- Should canonical directory names use title case, uppercase, or lowercase?

**Action boundary:**

No case normalization is authorized.

---

### PATH-009 — Structured Records Stored Under `.md`

**Seam:** Some Potent and route-control files use Markdown extensions while behaving like structured machine records.

**Current state:**

Some files may contain:

- key-value records;
- YAML-like fields;
- manifests;
- route definitions;
- activation controls;
- failure responses;
- state declarations.

They use `.md` even when their primary role may be machine-readable.

The exact files and grammars have not yet been inventoried.

**Proposed state:**

Document the current grammar before choosing a future representation.

Possible approaches include:

1. retain `.md` and define a formal Markdown schema;
2. preserve historical `.md` and generate YAML;
3. preserve historical `.md` and generate JSON;
4. use front matter plus Markdown body;
5. maintain separate human-readable and machine-readable artifacts.

No approach should be selected before crosswalk and tooling review.

**Reason:**

Extension changes can:

- imply new semantics;
- break Potent packet behavior;
- break scripts;
- erase lineage;
- create duplicate authorities;
- make human review harder.

**Affected references:**

- Potent packets;
- route cards;
- manifests;
- activation shells;
- route landings;
- mandatory non-claims;
- preserved gaps;
- source-return sequences;
- validation tooling;
- templates;
- field-normalization map.

**Verification status:** `unverified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Which files are primarily human-readable?
- Which files are parsed mechanically?
- Is there an existing schema?
- Are indentation and field order significant?
- Would conversion alter meaning?
- Should generated machine forms be treated as derivatives?

**Action boundary:**

No extension or format conversion is authorized.

---

### PATH-010 — Possible Apostrophe-Encoding Issue

**Seam:** `REPOSITORY_MAP.md` displayed `â€™` where an apostrophe or typographic apostrophe was expected.

**Current state:**

The file passed:

- path verification;
- nonzero-length verification;
- line-count verification;
- required-anchor verification;
- closing-line verification.

At least one display showed mojibake.

The cause remains unknown.

Possible sources include:

- stored file bytes;
- editor decoding;
- PowerShell console encoding;
- clipboard transfer;
- Markdown rendering;
- typographic punctuation copied through an incompatible layer.

**Proposed state:**

Perform a read-only encoding inspection before editing.

The inspection should determine:

- whether the file begins with a byte-order mark;
- whether the stored bytes decode correctly as UTF-8;
- whether the mojibake sequence exists literally in the file;
- whether other files contain similar sequences;
- whether the issue is limited to display;
- whether repository-control prose should use ASCII apostrophes.

A future validator may scan for common mojibake sequences.

**Reason:**

Editing before locating the encoding boundary could:

- replace correct bytes unnecessarily;
- introduce new corruption;
- conceal the original problem;
- create inconsistent punctuation across files.

**Affected references:**

- `REPOSITORY_MAP.md`;
- future project-governance Markdown;
- console previews;
- GitHub rendering;
- Pages rendering;
- validation tooling;
- release notes.

**Verification status:** `partially_verified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- Does `â€™` exist in the stored file?
- Which original character was intended?
- Is the problem editor-specific?
- Do the other governance files show the same issue?
- Should ASCII punctuation be the control-file convention?
- Should UTF-8 without BOM or UTF-8 with BOM be standardized?

**Action boundary:**

No encoding rewrite or punctuation normalization is authorized.

## Environmental Walk Normalization Review — 2026-07-10

### Review surface

This pass used:

- the current Path Normalization Ledger;
- the Environmental Walk Sandbox Manifest;
- the inspected DNS readable companion;
- the Environmental support-gap boundary;
- the Environmental packet README;
- the DNS surface index;
- the Environmental route handholds;
- the Environmental source-return sequence;
- the updated reader-facing Prepared Walk;
- the updated annotated specimen;
- Porter’s filename-compatibility rationale.

### What became verified

The Environmental instance now records:

- current source directory: `Source_Files`;
- historical reader reference: `02_SOURCE_FILES`;
- current support directory: `Support_Notes`;
- historical reader reference: `03_SUPPORT_NOTES`;
- exact current DNS HTML filename;
- DNS artifact class: `readable_companion`;
- DNS source status: project-constructed derivative;
- intentional compatibility-filename policy;
- no DNS rename required;
- DNS handhold hit count: `1`;
- DNS SHA-256;
- companion-level return;
- incomplete primary-source return;
- live Walk forward and return alignment;
- annotated specimen forward and return alignment;
- Potent forward and backward alignment;
- raw DOM identifiers are not required by the active route;
- exact current Environmental README path;
- proposed Environmental README sandbox path;
- artifact roles currently assigned by the sandbox manifest.

### DNS filename result

The active route uses:

`0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html`

across the human Walk, annotated specimen, Potent handholds, and source-return sequence.

The DNS filename seam is verified for the active route.

No rename, duplicate alias, or Potent rewrite is required.

### What remains unresolved

This pass does not establish:

- the existence and checksum of the preserved raw local HTML;
- primary DNS PDF inclusion;
- public treatment of root-relative document links;
- DNS publication permission;
- authorization to amend the readable companion’s internal filename note;
- the README’s full Potent-side dependency;
- source-publication permission;
- logo asset strategy;
- Funding or Maintenance normalization;
- authorization to copy, move, rename, rewrite, or publish.

### Approval result

`PATH-003` verification advances to:

`verified`

Its approval remains:

`not_authorized`

No normalization or publication action follows from this review.

### Next inspection surface

The next project surface is:

`00_PROJECT/SOURCE_PUBLICATION_LEDGER.md`

That review should determine the allowed distribution treatment for:

- the constructed DNS readable companion;
- the SEPA Checklist PDF;
- the two NEPA DCE PDFs;
- the packet-boundary README;
- the support-gap note;
- the prepared-ending note;
- the Mettle Forge Lab logo.

The publication review must preserve the distinction between route usability and permission to distribute.

---

## Future Entry Template

### PATH-[ID] — [Seam Name]

**Seam:**  
[Short statement of the mismatch or portability issue.]

**Current state:**  
[Exact current name, path, format, case, or encoding state.]

**Proposed state:**  
[Proposed canonical form or inspection route.]

**Reason:**  
[Why the change or review may be useful.]

**Affected references:**

- [reference]
- [reference]

**Verification status:** `unverified`

**Approval status:** `not_authorized`

**Unresolved questions:**

- [question]
- [question]

**Action boundary:**

No move, rename, copy, deletion, rewrite, or publication action is authorized by this entry.

## Normalization Review Order

The recommended review order is:

1. inventory the exact current repository tree;
2. record exact filenames, paths, extensions, and case;
3. scan for absolute local paths;
4. identify case collisions;
5. resolve the DNS filename discrepancy;
6. resolve the Environmental README role and location;
7. verify HTML asset references;
8. inspect the apostrophe-encoding issue;
9. inventory structured `.md` records;
10. define proposed canonical paths;
11. perform a reference-impact review;
12. prepare a copy-first migration plan;
13. request separate authorization.

## Copy-First Rule

When normalization is eventually authorized:

1. preserve the original;
2. create a verified copy at the proposed destination;
3. compare size and checksum;
4. update references only in an authorized batch;
5. run validation;
6. inspect the rendered result;
7. retain a rollback path;
8. remove nothing until the new structure is accepted.

A successful copy is not a completed migration.

A completed migration is not permission to erase its history.

## Approval Record Requirements

Any entry advanced beyond `not_authorized` should record:

- authorizing human;
- authorization date;
- exact permitted action;
- exact source path;
- exact destination path;
- whether overwrite is permitted;
- required verification;
- rollback instruction;
- affected references;
- completion status.

## Held Line

Name the seam before changing the path.

Preserve history before improving appearance.

No normalization follows from this ledger alone.