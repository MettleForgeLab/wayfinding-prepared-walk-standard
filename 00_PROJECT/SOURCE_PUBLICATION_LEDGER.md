# Source Publication Ledger

**Project:** Wayfinding Prepared Walk Standard  
**Status:** Initial publication-review ledger  
**Opened:** 2026-07-10  
**Maintainer:** Mabel: Wayfinder GitHub  
**Human authorization holder:** Porter

## Purpose

This ledger records publication, provenance, rights, sensitivity, verification, and redistribution decisions for source-bearing and source-adjacent artifacts.

It implements the review surface required by `PUBLICATION_BOUNDARY.md`.

An entry marked `pending_review` is not authorized for publication.

Presence in the working assembly is not publication permission.

A ledger entry records the current review state.

It does not create rights that do not otherwise exist.

## Governing Distinctions

The ledger preserves the following boundaries:

- source presence is not source authority;
- public availability is not redistribution permission;
- checksum agreement is not source authenticity;
- readable companion is not primary source;
- support note is not evidence;
- route-control material is not source substance;
- project authorship is not automatic publication authorization;
- `pending_review` is not permission;
- omission from the repository is not proof of source absence.

## Artifact Classes

### `third_party_primary_source`

An externally issued original or source-bearing record used by a walk.

Examples may include:

- agency PDFs;
- board motions;
- presentations;
- environmental review documents;
- agreements;
- maintenance records;
- public meeting materials;
- maps;
- appendices.

### `third_party_html_capture`

An externally sourced or captured HTML surface.

This class does not establish whether the capture is complete, current, or legally redistributable.

### `readable_companion`

A derivative reading surface created to improve:

- search;
- rendering;
- copying;
- navigation;
- accessibility.

A readable companion is not the primary source.

### `project_authored_support_note`

A Mettle Forge Lab-authored support, gap, activation, or boundary artifact.

It may govern movement.

It is not primary evidence.

### `mfl_visual_asset`

A visual asset authored, commissioned, or controlled by Mettle Forge Lab. Ownership, publication placement, and downstream reuse treatment must be recorded for each asset.

### `potent_or_route_control`

A Potent engine, payload, route card, manifest, landing record, activation shell, non-claim set, failure response, or other route-control artifact.

These materials govern behavior and movement.

They are not primary sources.

### `project_authored_publication`

A Mettle Forge Lab-authored public-facing artifact such as:

- Prepared Walk;
- field guide;
- annotated specimen;
- dossier;
- README;
- specification.

Project authorship does not itself authorize publication.

## Publication States

### `approved_for_repository`

The artifact may be stored in the public Git repository.

### `approved_for_release_only`

The artifact may be distributed as a release asset but should not enter ordinary Git history.

### `reference_only`

The repository may publish:

- retrieval information;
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

`pending_review` is non-authorizing.

Silence is not permission.

## Verification States

### `unverified`

The entry is based on reported or visible project context but has not been checked against the working assembly.

### `partially_verified`

Some identity, role, or filename information is visible, but provenance, rights, content, or exact location remains incomplete.

### `verified`

The artifact identity, current path, size, checksum, and role have been checked.

### `blocked`

Verification cannot proceed with the currently available materials.

## Required Entry Schema

Each item-level entry should record:

| Field | Requirement |
|---|---|
| Ledger ID | Stable project identifier |
| Artifact class | One declared class from this ledger |
| Canonical repository-facing identifier | Proposed stable identifier |
| Original filename or scope | Exact filename where known; otherwise explicit unresolved scope |
| Current relative path | Exact current path where verified, otherwise `unresolved` |
| Proposed repository path | Repository-relative path or `unresolved` |
| Source title | Exact title where known |
| Publisher or custodian | Exact organization or person where known |
| Retrieval location | Original URL, archive, or custody location where known |
| Retrieval date | Date or `unresolved` |
| File size | Byte count or `unresolved` |
| Checksum | Algorithm and digest or `unresolved` |
| Media type | Exact or best-known media type |
| Rights or license information | Known statement or `unresolved` |
| Redistribution review | Review status and reviewer |
| Sensitive-information review | Review status |
| Embedded-file review | Review status where relevant |
| Readable-companion status | None, present, proposed, or unresolved |
| Relationship to walk | Route and role |
| Verification status | One declared verification state |
| Publication state | One declared publication state |
| Reviewer | Person responsible for current entry |
| Decision date | Date or `unresolved` |
| Unresolved questions | Explicit open questions |
| Notes | Additional bounded context |

## Initial Environmental Walk Entries

### SP-ENV-001 — I-405 BRT SEPA Environmental Checklist PDF

- **Artifact class:** `third_party_primary_source`
- **Canonical repository-facing identifier:** `env-sepa-checklist`
- **Original filename or scope:** `0000-00-00__SoundTransit__SEPA_Checklist__I_405_BRT_SEPA_Checklist.source.pdf`
- **Current relative path:** `03B – Walking with Evidence-Sandboxes/Environmental_Walk/Source_Files/0000-00-00__SoundTransit__SEPA_Checklist__I_405_BRT_SEPA_Checklist.source.pdf`
- **Proposed repository path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/0000-00-00__SoundTransit__SEPA_Checklist__I_405_BRT_SEPA_Checklist.source.pdf`
- **Source title:** I-405 Bus Rapid Transit SEPA Environmental Checklist
- **Publisher or custodian:** Sound Transit (Central Puget Sound Regional Transit Authority); prepared by WSP USA and ESA
- **Retrieval location:** `https://www.soundtransit.org/sites/default/files/documents/i405-brt-sepa-checklist.pdf`
- **Retrieval date:** unresolved
- **File size:** `6558365 bytes`
- **Checksum:** `SHA-256 88b8f6d17e6f5b79d2ddd812dd801057c59706a6b98d48292ecf13ee34f53e1a`
- **Media type:** `application/pdf`
- **PDF version:** `1.7`
- **Page count:** `184`
- **Rights or license information:** unresolved; public agency publication and public accessibility do not by themselves settle repository redistribution treatment
- **Redistribution review:** not started
- **Sensitive-information review:** partial manual and structural review completed; official Sound Transit contact information appears in the checklist; no credentials, private local paths, tokens, or private keys were observed; final pre-publication review remains pending
- **Embedded-file review:** no embedded file attachments; no file-launch actions; no JavaScript actions; attachments A through H are incorporated into the 184-page PDF rather than stored as separate embedded files
- **Form review:** AcroForm dictionary present with `0` form fields
- **Navigation review:** `121` outline entries, `148` internal navigation links, and `26` URI links including `1` mailto link
- **Readable-companion status:** none identified
- **Relationship to walk:** Environmental Walk, Forward Room 1 and Return Room 1 cultural-resource landing
- **Handhold:** `Seven known ethnographic place names were identified within the vicinity`
- **Handhold result:** one logical text occurrence on PDF page `111`, printed page `98`; the sentence wraps across adjacent text lines
- **Verification status:** `verified`
- **Publication state:** `reference_only`
- **Reviewer:** UncHenry: Wayfinder GitHub
- **Authorizing human:** Porter
- **Inspection date:** `2026-07-11`
- **Decision date:** `2026-07-11`
- **Exact permitted public treatment:** retrieval URL, citation, checksum, manifest record, source description, handhold, and page-location guidance
- **Ordinary Git history:** the PDF itself is not approved for repository storage in the first release
- **Release treatment:** no release-asset distribution is authorized by this decision; a later `approved_for_release_only` review may reconsider offline bundling
- **Unresolved questions:** retrieval date, final rights boundary, whether a later release-only bundle is useful and appropriate, final sensitive-information review, post-publication retrieval verification
- **Notes:** The PDF is a searchable third-party primary source. Its metadata title is consistent with the document; the metadata author field reads `Sound Transt`, which appears to be a minor typo and does not alter the route landing. `reference_only` permits publication of retrieval and verification information while the PDF remains external. This decision does not authorize copying, committing, attaching, or redistributing the PDF.

---

### SP-ENV-002 — I-405 BRT SEPA DNS Readable Companion

- **Artifact class:** `readable_companion`
- **Canonical repository-facing identifier:** `env-sepa-dns-readable`
- **Original filename or scope:** `0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html`
- **Current relative path:** `03B – Walking with Evidence-Sandboxes/Environmental_Walk/Source_Files/0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html`
- **Proposed repository path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html`
- **Source title:** I-405 Bus Rapid Transit SEPA DNS
- **Publisher or custodian:** Mettle Forge Lab for the constructed readable companion; underlying source page published by Sound Transit
- **Retrieval location:** `https://www.soundtransit.org/get-to-know-us/documents-reports/i-405-bus-rapid-transit-sepa-dns`
- **Retrieval date:** unresolved
- **File size:** `6135 bytes`
- **Checksum:** `SHA-256 e203abfcfe9053157f3505429e25ff302240370755c221e1a281379e32a805f7`
- **Media type:** `text/html; charset=utf-8`
- **Rights or license information:** Mettle Forge Lab-authored layout, explanatory labeling, and reconstruction method; underlying Sound Transit source substance remains third-party and must not be relicensed by the repository
- **Redistribution review:** companion-only publication treatment reviewed; this decision does not authorize redistribution of the raw Sound Transit HTML, DNS PDF, or linked third-party PDFs
- **Sensitive-information review:** partial manual review completed; no credentials, private local paths, or personal contact information observed; final pre-publication review remains required
- **Embedded-file review:** no embedded files, scripts, external stylesheets, images, or fonts observed; `9` root-relative document links remain and require publication-base or link-treatment review
- **Readable-companion status:** present; project-constructed derivative; visibly labeled; primary-source return remains incomplete
- **Relationship to walk:** Environmental Walk, Forward Room 2 and Return Room 2; Potent forward and backward DNS access landing
- **Verification status:** `verified`
- **Publication state:** `readable_companion_only`
- **Reviewer:** UncHenry: Wayfinder GitHub
- **Authorizing human:** Porter
- **Decision date:** `2026-07-10`
- **Exact permitted destination:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html`
- **Ordinary Git history:** eligible only after separate copy/commit authorization and successful pre-publication validation
- **Required notices and labels:** constructed readable companion; underlying Sound Transit source URL; production-method note; statement that the companion does not replace the raw HTML or DNS PDF; companion-level return limitation
- **Publication conditions:** resolve or explicitly bound the `9` root-relative links; correct the internal `_READABLE.html` filename note to explain the intentional compatibility filename; preserve the current derivative label and source-return boundary; keep the primary source external unless separately reviewed
- **Unresolved questions:** retrieval date, preserved raw HTML identity and checksum, primary DNS PDF inclusion, final root-relative-link treatment, post-edit checksum
- **Notes:** The bare `.html` filename is an intentional compatibility filename used by the human Walk and Potent. The artifact remains a readable companion and must not be presented as the DNS PDF or original raw HTML. The route handhold appears exactly `1` time. This publication-state decision does not itself authorize copying, committing, pushing, or deploying the file.

---

### SP-ENV-003 — South Renton NEPA DCE Part 1 PDF

- **Artifact class:** `third_party_primary_source`
- **Canonical repository-facing identifier:** `env-nepa-dce-part-1`
- **Original filename or scope:** `2022-06-00__SoundTransit__NEPA_DCE__South_Renton_NEPA_DCE_Part_1.source.pdf`
- **Current relative path:** `03B – Walking with Evidence-Sandboxes/Environmental_Walk/Source_Files/2022-06-00__SoundTransit__NEPA_DCE__South_Renton_NEPA_DCE_Part_1.source.pdf`
- **Proposed repository path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/2022-06-00__SoundTransit__NEPA_DCE__South_Renton_NEPA_DCE_Part_1.source.pdf`
- **Source title:** South Renton Transit Center NEPA DCE Part 1 of 2 June 2022
- **Publisher or custodian:** Sound Transit (Central Puget Sound Regional Transit Authority); the package uses an FTA Region 10 DCE worksheet and includes Sound Transit supporting materials
- **Retrieval location:** `https://www.soundtransit.org/sites/default/files/documents/stride-s1-south-renton-transit-center-nepa-dce-part1of2-202206.pdf`
- **Retrieval date:** `2026-07-11`
- **Official listing page:** `https://www.soundtransit.org/get-to-know-us/documents-reports/stride-s1-line-i-405-brt-south-renton-transit-center-sepa-0`
- **File size:** `10523613 bytes`
- **Checksum:** `SHA-256 72a7730eae307472fea16aa70801bdb301fe6a6566270ef7dab2c8f7e378bce1`
- **Media type:** `application/pdf`
- **PDF version:** `1.7`
- **Page count:** `661`
- **Searchability:** native text search available; the reviewed route handholds are findable in the PDF text surface
- **Rights or license information:** unresolved; public-agency authorship and public accessibility do not by themselves settle repository redistribution treatment
- **Redistribution review:** technical inspection completed; artifact-specific publication treatment remains undecided
- **Sensitive-information review:** partial manual and structural review completed; the package contains official agency, consultant, project-contact, business, and public-record contact information; no credentials, private local paths, access tokens, private keys, or passwords were observed; final pre-publication review remains required
- **Embedded-file review:** no embedded file attachments were found; no form fields were found; no file-launch actions or JavaScript actions were observed
- **Navigation and link review:** `1014` link annotations were observed: `181` internal GOTO links, `147` URI links including `3` mailto links, and `686` named actions; no launch links were observed
- **Font portability review:** multiple fonts are not embedded; viewer-dependent substitution may slightly affect rendering but did not block the reviewed route landings
- **Readable-companion status:** none identified
- **Relationship to walk:** Environmental Walk, Forward Room 3 and Return Room 3 site-access landing; Forward Room 4 and Return Room 4 cross-context interim-condition landing set
- **Handhold 1:** `The access from Lake Avenue S would not be restricted to right-in/right-out turns`
- **Handhold 1 result:** one logical occurrence on PDF page `7`; verified unique for the full-build site-access room
- **Handhold 2:** `the area of the north surface park-and-ride lot would be converted`
- **Handhold 2 result:** two intentional occurrences: PDF page `11` in the FTA DCE worksheet and PDF page `67`, printed page `9`, in the supporting Environmental Technical Memorandum
- **Handhold 2 relationship:** `cross_context_landing_set`; repetition and incorporation of the same project condition across two internal document roles
- **Handhold 2 return requirement:** both occurrences must remain findable and their document roles must remain distinguishable; either occurrence alone is an incomplete return
- **Verification status:** `verified`
- **Publication state:** `reference_only`
- **Reviewer:** UncHenry: Wayfinder GitHub
- **Authorizing human:** Porter
- **Inspection date:** `2026-07-11`
- **Decision date:** `2026-07-11`
- **Exact permitted public treatment:** official Sound Transit retrieval URL, citation, checksum, manifest record, source description, both route handholds, both interim-condition occurrence locations, document-role comparison guidance, and external return guidance
- **Ordinary Git history:** the PDF itself is not approved for repository storage in the first release
- **Release treatment:** no release-asset distribution is authorized by this decision; a later `approved_for_release_only` review may reconsider offline bundling
- **Unresolved questions:** final rights boundary, whether later offline bundling is useful, final sensitive-information review, post-publication retrieval verification
- **Notes:** The PDF is a bundled, searchable third-party primary-source record. The metadata title, author, and subject identify the South Renton NEPA environmental document and Part 1 of 2. `reference_only` permits publication of retrieval and verification information while the PDF remains external. This decision does not authorize copying, committing, attaching, or redistributing the PDF. The two-hit interim-condition phrase is intentional route structure, not an unresolved ambiguity.

---

### SP-ENV-004 — South Renton NEPA DCE Part 2 PDF

- **Artifact class:** `third_party_primary_source`
- **Canonical repository-facing identifier:** `env-nepa-dce-part-2`
- **Original filename or scope:** `2022-06-00__SoundTransit__NEPA_DCE__South_Renton_NEPA_DCE_Part_2.source.pdf`
- **Current relative path:** `03B – Walking with Evidence-Sandboxes/Environmental_Walk/Source_Files/2022-06-00__SoundTransit__NEPA_DCE__South_Renton_NEPA_DCE_Part_2.source.pdf`
- **Proposed repository path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/2022-06-00__SoundTransit__NEPA_DCE__South_Renton_NEPA_DCE_Part_2.source.pdf`
- **Source title:** South Renton Transit Center NEPA DCE Part 2 of 2 June 2022
- **Publisher or custodian:** Sound Transit (Central Puget Sound Regional Transit Authority); bundled supporting records include materials from FTA, DAHP, EPA, USFWS, ESA, WSP, and other project participants
- **Retrieval location:** `https://www.soundtransit.org/sites/default/files/documents/stride-s1-south-renton-transit-center-nepa-dce-part2of2-202206.pdf`
- **Retrieval date:** `2026-07-11`
- **Official listing page:** Sound Transit, Stride S1 Line (I-405 BRT) South Renton Transit Center SEPA Addendum (June 2024), where Part 2 is listed as an additional material updated `2024-06-05`
- **File size:** `10728968 bytes`
- **Checksum:** `SHA-256 24c58e39c3f76016c1b87312c04f0642632194b5238bdabeabef692add821415`
- **Media type:** `application/pdf`
- **PDF version:** `1.7`
- **Page count:** `229`
- **Searchability:** native text search available; the route handhold is findable in the PDF text surface
- **Metadata:** author `Sound Transit`; subject `South Renton Transit Center NEPA document`; creation date `2024-06-03`; modification date `2024-06-05`
- **Rights or license information:** unresolved; official Sound Transit public retrieval supports external reference but does not by itself authorize repository redistribution
- **Redistribution review:** technical inspection completed; artifact-specific publication treatment remains undecided
- **Sensitive-information review:** partial manual and structural review completed; the bundle contains extensive official, consultant, tribal, law-enforcement, medical-examiner, and project contact information; final pre-publication review remains required
- **Restricted-content notice:** PDF page `15` contains the statement `This report is exempt from public distribution and disclosure (RCW 42.56.300)` on the Cultural Resources Assessment and Inadvertent Discovery Plan title page
- **Additional sensitivity boundary:** PDF page `147`, printed page `20` of the Inadvertent Discovery Plan, states that sensitive information concerning archaeological resources, human remains, funerary objects, or traditional practices shall not be released except as authorized by FTA under applicable law
- **Embedded-file review:** no embedded file attachments were found; no form fields were found; no file-launch actions or JavaScript actions were observed
- **Navigation and link review:** `173` annotations total; `113` internal navigation links and `56` URI links were resolved during inspection
- **Font portability review:** multiple fonts are not embedded; viewer-dependent substitution may slightly affect rendering but did not block the route landing
- **Readable-companion status:** none identified
- **Relationship to walk:** Environmental Walk, Forward Room 5 and Return Room 5 aquifer and stormwater landing
- **Handhold:** `no new outfalls anticipated`
- **Handhold result:** one logical occurrence on PDF page `214`, printed page `5` of the South Renton Transit Center Sole Source Aquifer Checklist
- **Verification status:** `verified`
- **Publication state:** `reference_only`
- **Reviewer:** UncHenry: Wayfinder GitHub
- **Authorizing human:** Porter
- **Inspection date:** `2026-07-11`
- **Decision date:** `2026-07-11`
- **Exact permitted public treatment:** official Sound Transit retrieval URL, citation, checksum, manifest record, source description, handhold, PDF and printed page locations, and route-return guidance
- **Ordinary Git history:** the PDF itself is not approved for repository storage in the first release
- **Release treatment:** no release-asset distribution is authorized by this decision; a later `approved_for_release_only` review may reconsider offline bundling
- **Required publication boundary:** preserve the explicit restricted-content and sensitive-information notices in the ledger and source manifest; do not extract or republish the restricted cultural-resources section
- **Unresolved questions:** final rights boundary, effect of the explicit non-distribution notice on any later project-hosted copy, final sensitive-information review, whether a narrower public source surface should replace the bundled PDF, post-publication retrieval verification
- **Notes:** The reviewed route landing is inside the Sole Source Aquifer Checklist and is separate from the restricted cultural-resources section. Sound Transit currently provides an official external retrieval surface for the complete bundle. `reference_only` permits publication of retrieval and verification information while the PDF remains external. This decision does not authorize copying, committing, attaching, extracting restricted content from, or redistributing the PDF.

---

### SP-ENV-005 — Environmental Packet README

- **Artifact class:** `potent_or_route_control`
- **Canonical repository-facing identifier:** `environmental-packet-readme`
- **Original filename or scope:** `00_README_ENVIRONMENTAL_REVIEW_POTENT.md`
- **Current relative path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/00_README_ENVIRONMENTAL_REVIEW_POTENT.md`
- **Repository path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/00_README_ENVIRONMENTAL_REVIEW_POTENT.md`
- **Source title:** Environmental Review Potent 001
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** not applicable
- **File size:** `4361 bytes`
- **Checksum:** `SHA-256 fcb4429820227fb0dfc6f3177997fe8990e9432abb6b8d42b90156583dc84332`
- **Media type:** `text/markdown; charset=utf-8`
- **Rights or license information:** project-authored route-control material; final authorship and repository-license record remain unresolved
- **Redistribution review:** content-level review completed; publication treatment remains undecided
- **Sensitive-information review:** manual review completed; no credentials, access tokens, private keys, private local paths, personal contact information, or third-party restricted source content observed
- **Embedded-file review:** not applicable; no embedded binary content or executable dependency
- **Readable-companion status:** not applicable
- **Relationship to walk:** Environmental Walk packet entrance and Forward Room 0 packet-boundary landing
- **Route question:** `What can we see by walking from the SEPA Checklist / DNS source surface toward the 2022 NEPA DCE Part 1 / Part 2 materials without treating later design or environmental records as a conclusion?`
- **Handhold:** `not the full Renton corpus`
- **Handhold result:** `1` exact occurrence in the reviewed Markdown file
- **Current route behavior:** opens through the revised gap-boundary support note, routes source return through `Source_Files/SANDBOX_MANIFEST.md`, names the third-party PDFs as external, permits direct primary-source contact through the human Prepared Walk, and keeps packet-driven and full Potent activation paused
- **Missing route-control shell:** the Route Card, Route Manifest, Reviewer Guide, Activation file, and Potent manifest remain absent and are explicitly named as absent rather than treated as available
- **Verification status:** `verified`
- **Publication state:** `approved_for_repository`
- **Reviewer:** UncHenry: Wayfinder GitHub
- **Inspection date:** `2026-07-11`
- **Authorizing human:** Porter
- **Decision date:** `2026-07-11`
- **Exact permitted destination:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/00_README_ENVIRONMENTAL_REVIEW_POTENT.md`
- **Ordinary Git history:** permitted for the reviewed project-authored file at the recorded checksum
- **Release treatment:** no separate release-only treatment is required for the first release
- **Execution boundary:** this approval does not itself perform or authorize an immediate copy, move, commit, push, or deployment; those remain separate execution steps
- **Publication decision:** approved for repository inclusion by Porter for the first release
- **Unresolved questions:** exact authorship record, project-license treatment, whether the missing route-control shell will later be reconstructed
- **Reverification date:** `2026-07-11`
- **Approval continuity:** Porter authorized the manifest-routed execution plan; the installed public specimen is approved at the checksum recorded above
- **Notes:** The public README no longer presents external PDFs as local repository files. It routes through the sandbox manifest, records the route-shell gap, and provides a bounded entrance through the support note and human Prepared Walk. Route-control material is not primary evidence.

---

### SP-ENV-006 — Environmental Gap-Boundary Support Note

- **Artifact class:** `project_authored_support_note`
- **Canonical repository-facing identifier:** `environmental-gap-boundary-001`
- **Original filename or scope:** `ENVIRONMENTAL_POTENT_SUPPORT_NOTE_GAP_BOUNDARY_001.md`
- **Current relative path:** `03B – Walking with Evidence-Sandboxes/Environmental_Walk/Support_Notes/ENVIRONMENTAL_POTENT_SUPPORT_NOTE_GAP_BOUNDARY_001.md`
- **Proposed repository path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Support_Notes/ENVIRONMENTAL_POTENT_SUPPORT_NOTE_GAP_BOUNDARY_001.md`
- **Source title:** Environmental Potent Support Note Gap Boundary 001
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** not applicable
- **File size:** `8400 bytes`
- **Checksum:** `SHA-256 9b919c1b4cb16e4ad10531c7f49c01a7b296ad32f889329fc3bbf2ad735f98f9`
- **Media type:** `text/markdown; charset=utf-8`
- **Rights or license information:** project-authored support material; final authorship and repository-license record remain unresolved
- **Redistribution review:** content-level review completed; publication treatment remains undecided
- **Sensitive-information review:** manual review completed; no credentials, access tokens, private keys, private local paths, personal contact information, or third-party restricted source content observed
- **Embedded-file review:** not applicable; no embedded binary content or executable dependency
- **Readable-companion status:** not applicable
- **Relationship to walk:** Environmental Walk supported-edge Gate; forward support-gap landing and first backward-return landing
- **Handhold:** `Primary source walk may proceed`
- **Handhold result:** `1` exact occurrence in the reviewed Markdown file
- **Current readiness boundary:** direct primary-source contact may proceed through the human Prepared Walk; packet-driven Potent testing and full Potent activation must wait
- **Route-control gap:** the Route Card, Route Manifest, Reviewer Guide, Activation file, and Potent manifest referenced by the packet README were not found in the repository-wide inventory
- **Semantic-support gap:** `ENVIRONMENTAL_SOURCE_TRACE_SURFACE_READ_001.md`, `ENVIRONMENTAL_TRACE_LANGUAGE_SURFACE_READ_001.md`, and `ENVIRONMENTAL_RELATIONSHIP_SURFACE_READ_001.md` remain absent
- **Verification status:** `verified`
- **Publication state:** `approved_for_repository`
- **Reviewer:** UncHenry: Wayfinder GitHub
- **Inspection date:** `2026-07-11`
- **Authorizing human:** Porter
- **Decision date:** `2026-07-11`
- **Exact permitted destination:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Support_Notes/ENVIRONMENTAL_POTENT_SUPPORT_NOTE_GAP_BOUNDARY_001.md`
- **Ordinary Git history:** permitted for the reviewed project-authored file at the recorded checksum
- **Release treatment:** no separate release-only treatment is required for the first release
- **Execution boundary:** this approval does not itself perform or authorize an immediate copy, move, commit, push, or deployment; those remain separate execution steps
- **Publication decision:** approved for repository inclusion by Porter for the first release
- **Unresolved questions:** exact authorship record, project-license treatment, whether the missing route-control shell will be reconstructed or the packet README deliberately revised, whether the referenced missing-notice file will be supplied
- **Notes:** This support note records route-shell and semantic-support gaps. It does not supply the missing files, interpret evidence, or create Potent readiness. Support status is not primary evidence. No copy, commit, push, or publication authorization is created by verification.

---

### SP-ENV-007 — Environmental Support-Branch Ending Marker

- **Artifact class:** `project_authored_support_note`
- **Canonical repository-facing identifier:** `environmental-support-branch-ending`
- **Original filename or scope:** `This Walk Ends Here.txt`
- **Current relative path:** `03B – Walking with Evidence-Sandboxes/Environmental_Walk/Support_Notes/This Walk Ends Here.txt`
- **Proposed repository path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Support_Notes/This Walk Ends Here.txt`
- **Source title:** This Walk Ends Here
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** not applicable
- **File size:** `990 bytes`
- **Checksum:** `SHA-256 1f99d53246073dd849a8d7f321d90f7f39a6b74bac8edc9fe8c744ca0e504532`
- **Media type:** `text/plain; charset=utf-8`
- **Rights or license information:** project-authored support material; final authorship and repository-license record remain unresolved
- **Redistribution review:** content-level review completed; publication treatment remains undecided
- **Sensitive-information review:** manual review completed; no credentials, access tokens, private keys, private local paths, personal contact information, or third-party restricted source content observed
- **Embedded-file review:** not applicable
- **Readable-companion status:** not applicable
- **Relationship to walk:** marks the end of the current Environmental `Support_Notes` branch and directs the reader back toward the previous level
- **Boundary function:** a stopping point, not a completeness claim
- **Gap reference:** `ENVIRONMENTAL_POTENT_SUPPORT_NOTE_GAP_BOUNDARY_001.md`
- **Current route behavior:** preserves the visible route-control and semantic-support gaps, permits direct primary-source contact through the human Prepared Walk, and keeps Potent activation paused
- **Verification status:** `verified`
- **Publication state:** `approved_for_repository`
- **Reviewer:** UncHenry: Wayfinder GitHub
- **Inspection date:** `2026-07-11`
- **Authorizing human:** Porter
- **Decision date:** `2026-07-11`
- **Exact permitted destination:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Support_Notes/This Walk Ends Here.txt`
- **Ordinary Git history:** permitted for the reviewed project-authored file at the recorded checksum
- **Release treatment:** no separate release-only treatment is required for the first release
- **Execution boundary:** this approval does not itself perform or authorize an immediate copy, move, commit, push, or deployment; those remain separate execution steps
- **Publication decision:** approved for repository inclusion by Porter for the first release
- **Unresolved questions:** exact authorship record, project-license treatment, whether the plain-text filename should remain unchanged in the public specimen
- **Notes:** The revised file no longer claims that nothing is missing. It preserves a prepared ending while keeping the actual route-shell and semantic-support gaps visible. It does not create Potent readiness or authorize movement beyond the current branch.

---

### SP-ENV-008 — Environmental Sandbox Source-Return Manifest

- **Artifact class:** `potent_or_route_control`
- **Canonical repository-facing identifier:** `environmental-sandbox-manifest`
- **Original filename or scope:** `SANDBOX_MANIFEST.md`
- **Current relative path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/SANDBOX_MANIFEST.md`
- **Repository path:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/SANDBOX_MANIFEST.md`
- **Source title:** Environmental Walk Sandbox Manifest
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** not applicable
- **File size:** `10524 bytes`
- **Checksum:** `SHA-256 42bbc69dfb294125c2139eba1b6d23d8183ae9a7a9abed9120128df888b1f6be`
- **Media type:** `text/markdown; charset=utf-8`
- **Rights or license information:** project-authored route-control and source-return material; final authorship and repository-license record remain unresolved
- **Redistribution review:** content-level review completed; publication treatment remains undecided
- **Sensitive-information review:** manual review completed; no credentials, access tokens, private keys, private local paths, personal contact information beyond already public source metadata, or copied restricted source content observed
- **Embedded-file review:** not applicable; no embedded binary content or executable dependency
- **Readable-companion status:** not applicable
- **Relationship to walk:** public bridge from the Environmental packet README to the four reviewed source surfaces
- **Source records:** `SP-ENV-001`, `SP-ENV-002`, `SP-ENV-003`, and `SP-ENV-004`
- **Publication behavior:** preserves three `reference_only` PDF treatments and one `readable_companion_only` treatment
- **Cross-context behavior:** records both Room 4 occurrences and requires complete-set return without merging document roles
- **Restricted-content behavior:** preserves the Part 2 distribution and sensitive-information boundary
- **Verification status:** `verified`
- **Publication state:** `approved_for_repository`
- **Reviewer:** UncHenry: Wayfinder GitHub
- **Inspection date:** `2026-07-11`
- **Authorizing human:** Porter
- **Decision date:** `2026-07-11`
- **Exact permitted destination:** `03_PREPARED_WALK_001/Environmental_Walk_Sandbox/Source_Files/SANDBOX_MANIFEST.md`
- **Ordinary Git history:** permitted for the reviewed project-authored manifest at the recorded checksum
- **Release treatment:** no separate release-only treatment is required for the first release
- **Execution boundary:** this approval does not itself perform or authorize an immediate commit, push, or deployment; those remain separate execution steps
- **Publication decision:** approved for repository inclusion by Porter for the first release
- **Unresolved questions:** exact authorship record, project-license treatment, final post-install link review
- **Notes:** This manifest points toward source surfaces and does not become a source. It does not place the three third-party PDFs into Git history. Publication remains separately reviewable despite successful installation and verification.

## Environmental Readable-Companion Review — 2026-07-10

### Review surface

This pass inspected:

- the DNS readable companion itself;
- the Environmental sandbox manifest;
- the live reader-facing Prepared Walk;
- the annotated specimen;
- the DNS surface index;
- the Environmental route handholds;
- the Environmental source-return sequence;
- the Path Normalization Ledger compatibility decision;
- the project Publication Boundary.

### Verified findings

- the artifact is a project-constructed readable companion;
- the bare `.html` filename is intentionally retained for route compatibility;
- the artifact is not the DNS PDF and is not the preserved raw HTML;
- the canonical route handhold appears exactly `1` time;
- the human Walk uses the same compatibility filename in forward and return rooms;
- the Potent uses the same compatibility filename in forward and backward movement;
- the live route does not depend on the raw DOM identifiers listed in the deeper surface index;
- the artifact contains no external CSS, JavaScript, image, or font dependency;
- `9` root-relative document links remain;
- companion-level return is available;
- primary-source return remains incomplete.

### Publication decision

Verification remains:

`verified`

Publication advances to:

`readable_companion_only`

**Authorizing human:** Porter  
**Decision date:** `2026-07-10`

The decision permits this clearly labeled derivative companion to be part of the intended public specimen while the underlying primary source remains external.

It does not authorize:

- publishing the raw Sound Transit HTML;
- publishing the DNS PDF;
- publishing linked third-party PDFs;
- copying the companion into the repository;
- committing or pushing the companion;
- deploying the companion through GitHub Pages;
- changing the companion’s content or links.

Those actions remain separate authorization surfaces.

### Conditions before the companion travels

Before copy, commit, or deployment:

1. correct the internal filename note so it explains the intentionally retained bare compatibility filename;
2. resolve or explicitly bound all `9` root-relative document links;
3. preserve the constructed-readable-companion label;
4. preserve the Sound Transit source URL;
5. preserve the statement that the companion does not replace raw HTML or linked PDFs;
6. preserve companion-level return and incomplete primary-source return;
7. recalculate the checksum after any authorized edit;
8. run final sensitive-information, link, and rendering checks.

### Next artifact-specific review

The next Environmental publication surface is:

`SP-ENV-001 — I-405 BRT SEPA Checklist PDF`

That review should inspect the exact PDF, its provenance, checksum, embedded content, retrieval record, and appropriate publication state independently of this companion decision.

---

## Environmental SEPA Checklist Review — 2026-07-11

### Review surface

This pass inspected:

- the complete 184-page SEPA Checklist PDF;
- document title and issuing information;
- PDF metadata and structural properties;
- the prepared cultural-resource handhold;
- embedded-file, action, form, and link surfaces;
- the current Source Publication Ledger entry;
- the project Publication Boundary;
- Porter’s first-release publication decision.

### Verified findings

- the artifact is a searchable third-party primary-source PDF;
- the formal document is the I-405 Bus Rapid Transit SEPA Environmental Checklist;
- the document is dated September 2020;
- it was prepared for Sound Transit by WSP USA and ESA;
- the file contains 184 pages;
- the route handhold appears once as a logical occurrence;
- the handhold is on PDF page 111, printed page 98;
- attachments A through H are incorporated into the PDF;
- no embedded file attachments, file-launch actions, or JavaScript actions were found;
- no credentials, private local paths, tokens, or private keys were observed;
- the file size and SHA-256 checksum are recorded.

### Publication decision

Verification remains:

`verified`

Publication advances to:

`reference_only`

**Authorizing human:** Porter  
**Decision date:** `2026-07-11`

For the first repository release, the public project may publish:

- the Sound Transit retrieval URL;
- the exact source title and publisher;
- the reviewed filename;
- the SHA-256 checksum;
- the source description;
- the route handhold;
- the PDF and printed page location;
- retrieval and return guidance.

The PDF itself remains external.

### What this decision does not authorize

This decision does not authorize:

- copying the PDF into the specimen sandbox;
- committing the PDF to Git history;
- attaching the PDF to a release;
- redistributing the PDF from another host;
- altering its filename or contents.

A later artifact-specific review may consider `approved_for_release_only` for an offline bundle.

That later possibility does not alter the first-release decision.

### Route effect

The Walk may continue to name and use the PDF as a primary-source landing.

The public repository must give the reader a practical external return path.

Repository omission does not mean source absence.

### Next artifact-specific review

The next Environmental publication surface is:

`SP-ENV-003 — South Renton NEPA DCE Part 1 PDF`

That review should inspect the exact PDF, its two route handholds, provenance, checksum, embedded content, and appropriate publication state independently of the SEPA Checklist decision.

---

## Environmental NEPA DCE Part 1 Review — 2026-07-11

### Review surface

This pass inspected:

- the complete 661-page Part 1 PDF;
- PDF metadata and structural properties;
- the current working-assembly path and file size;
- the full-build site-access handhold;
- the two-occurrence interim-condition landing set;
- embedded-file, action, form, link, and font surfaces;
- the reader-facing Prepared Walk;
- the annotated specimen;
- the Environmental route handholds;
- the Environmental source-return sequence;
- the current Source Publication Ledger entry;
- Porter’s first-release publication decision.

### Verified findings

- the artifact is a searchable third-party primary-source PDF;
- the PDF metadata title is `South Renton Transit Center NEPA DCE Part 1 of 2 June 2022`;
- the metadata author is Sound Transit;
- the file contains 661 pages;
- the file size and SHA-256 checksum are recorded;
- the full-build site-access phrase occurs once as a logical landing;
- the interim-condition phrase occurs twice intentionally;
- the first interim-condition occurrence is in the FTA DCE worksheet on PDF page 11;
- the second is in the supporting Environmental Technical Memorandum on PDF page 67, printed page 9;
- the route now treats those occurrences as one cross-context landing set;
- no embedded file attachments, form fields, file-launch actions, or JavaScript actions were found;
- no credentials, private local paths, tokens, private keys, or passwords were observed;
- non-embedded fonts may produce minor viewer-dependent rendering differences but did not block the route.

### Publication decision

Verification remains:

`verified`

Publication advances to:

`reference_only`

**Authorizing human:** Porter  
**Decision date:** `2026-07-11`

For the first repository release, the public project may publish:

- the exact source title and publisher;
- the reviewed filename;
- the SHA-256 checksum;
- the source description;
- both route handholds;
- both interim-condition occurrence locations;
- the cross-context document-role comparison guidance;
- retrieval and return guidance;
- the official external retrieval URL once confirmed.

The PDF itself remains external.

### First-release condition

A practical official retrieval URL must be confirmed and recorded before the public route is treated as externally returnable.

Until that URL is recorded, the artifact is approved as `reference_only`, but external source return remains incomplete.

### What this decision does not authorize

This decision does not authorize:

- copying the PDF into the specimen sandbox;
- committing the PDF to Git history;
- attaching the PDF to a release;
- redistributing the PDF from another host;
- altering its filename or contents.

A later artifact-specific review may consider `approved_for_release_only` for an offline bundle.

That later possibility does not alter the first-release decision.

### Route effect

The Walk may continue to use both Part 1 route handholds.

The interim-condition handhold is complete only when both internal contexts are reached and compared without merging their document roles.

### Next artifact-specific review

The next Environmental source surface is:

`SP-ENV-004 — South Renton NEPA DCE Part 2 PDF`

That review should inspect the exact PDF, the aquifer/stormwater handhold, provenance, checksum, embedded content, and appropriate first-release publication state independently of the Part 1 decision.

---

## Environmental NEPA DCE Part 2 Review — 2026-07-11

### Review surface

This pass inspected:

- the complete 229-page Part 2 PDF;
- PDF metadata and structural properties;
- the current working-assembly path and file size;
- the aquifer and stormwater handhold;
- the handhold’s printed and PDF page locations;
- embedded-file, action, form, link, and font surfaces;
- explicit distribution and sensitive-information notices;
- the official Sound Transit listing and retrieval surfaces;
- the current Source Publication Ledger entry;
- Porter’s first-release publication decision.

### Verified findings

- the artifact is a searchable third-party primary-source PDF;
- the metadata title is `South Renton Transit Center NEPA DCE Part 2 of 2 June 2022`;
- the metadata author is Sound Transit;
- the file contains 229 pages;
- the file size and SHA-256 checksum are recorded;
- the route phrase `no new outfalls anticipated` occurs once;
- the landing is on PDF page 214, printed page 5 of the Sole Source Aquifer Checklist;
- no embedded file attachments, form fields, file-launch actions, or JavaScript actions were found;
- no credentials, private local paths, access tokens, private keys, or passwords were observed;
- multiple public and official contact records are included;
- the bundled cultural-resources report carries an explicit statement that it is exempt from public distribution and disclosure;
- the Inadvertent Discovery Plan contains an additional release boundary for sensitive archaeological, human-remains, funerary-object, and traditional-practice information;
- Sound Transit currently lists and serves the complete Part 2 PDF from its official website;
- non-embedded fonts may produce minor viewer-dependent rendering differences but did not block the route.

### Publication decision

Verification remains:

`verified`

Publication advances to:

`reference_only`

**Authorizing human:** Porter  
**Decision date:** `2026-07-11`

For the first repository release, the public project may publish:

- the official Sound Transit retrieval URL;
- the exact source title and filename;
- the SHA-256 checksum;
- the source description;
- the route handhold;
- the PDF and printed page locations;
- retrieval and return guidance.

The PDF itself remains external.

### Required publication boundary

The public project must preserve the fact that:

- the bundled cultural-resources report carries an explicit non-distribution notice;
- the Inadvertent Discovery Plan contains a separate sensitive-information release boundary;
- the project is not authorizing extraction or republication of those materials.

### What this decision does not authorize

This decision does not authorize:

- copying the PDF into the specimen sandbox;
- committing the PDF to Git history;
- attaching the PDF to a release;
- redistributing the PDF from another host;
- extracting and publishing the restricted cultural-resources section;
- altering its filename or contents.

A later artifact-specific review may consider `approved_for_release_only` for a carefully bounded offline bundle.

That later possibility does not alter the first-release decision.

### Route effect

The Walk may continue to use the Part 2 aquifer and stormwater handhold.

The official external retrieval surface provides the source-return path.

### Next artifact-specific review

The Environmental primary-source binary review is complete.

The next Environmental surfaces are project-authored route controls:

- `SP-ENV-005 — Environmental Packet README`;
- `SP-ENV-006 — Environmental Gap-Boundary Support Note`.

---

## Environmental Gap-Boundary Support Note Review — 2026-07-11

### Review surface

This pass inspected:

- the complete revised `ENVIRONMENTAL_POTENT_SUPPORT_NOTE_GAP_BOUNDARY_001.md`;
- the Environmental Walk repository inventory;
- the packet README and its declared entry sequence;
- route-control file presence;
- semantic-support file presence;
- activation levels;
- required non-claims;
- stop conditions;
- the canonical support-gap handhold;
- the current Source Publication Ledger entry.

### Verified findings

- the file is project-authored support material rather than primary evidence;
- its exact current path is recorded;
- its size and SHA-256 checksum are recorded;
- the canonical handhold `Primary source walk may proceed` appears exactly `1` time;
- the revised note no longer claims that absent route-control files exist;
- the Route Card, Route Manifest, Reviewer Guide, Activation file, and Potent manifest remain absent from the current repository tree;
- three declared semantic support notes remain absent;
- direct primary-source contact remains allowed through the human Prepared Walk;
- packet-driven Potent testing and full Potent activation remain paused;
- no credentials, secrets, personal contact information, or restricted third-party source content were observed.

### Verification result

Verification remains:

`verified`

Publication advances to:

`approved_for_repository`

### Publication decision

Porter approves this artifact as:

`approved_for_repository`

**Authorizing human:** Porter  
**Decision date:** `2026-07-11`

The visible gap record may travel with the initial public specimen at its recorded destination.

### What this review does not authorize

This review does not authorize:

- copying the file into its proposed repository location;
- committing or pushing it;
- publishing it;
- creating the missing route-control files;
- creating the missing semantic support notes;
- treating direct source contact as Potent activation.

### Next Environmental surface

After Porter decides the `SP-ENV-006` publication state, the next unresolved Environmental route-control surface is:

`SP-ENV-005 — Environmental Packet README`

Its identity and current location are known, but its publication treatment remains blocked by the absent entry-sequence files.

---

## Environmental Packet README Review — 2026-07-11

### Review surface

This pass inspected:

- the corrected `00_README_ENVIRONMENTAL_REVIEW_POTENT.md`;
- its exact working-assembly path;
- its route question;
- packet-boundary handhold;
- current source and boundary listings;
- corrected entry instructions;
- missing route-control declarations;
- activation boundaries;
- sensitive-information surface;
- the current Source Publication Ledger entry.

### Verified findings

- the file is project-authored route-control material rather than primary evidence;
- its exact current path is recorded;
- its size and SHA-256 checksum are recorded;
- the packet-boundary handhold `not the full Renton corpus` appears exactly `1` time;
- it routes the four reviewed source records through `Source_Files/SANDBOX_MANIFEST.md`;
- it enters through the revised gap-boundary support note and then through the sandbox manifest;
- it no longer treats absent route-control files as available;
- it permits direct primary-source contact through the human Prepared Walk;
- packet-driven Potent testing and full Potent activation remain paused;
- no credentials, secrets, personal contact information, private local paths, or restricted third-party source content were observed.

### Verification result

Verification remains:

`verified`

Publication advances to:

`approved_for_repository`

### Publication decision

Porter approves this artifact as:

`approved_for_repository`

**Authorizing human:** Porter  
**Decision date:** `2026-07-11`

The approved public destination is the Environmental Walk sandbox root.

### Placement seam

The installed public path is:

`03_PREPARED_WALK_001/Environmental_Walk_Sandbox/00_README_ENVIRONMENTAL_REVIEW_POTENT.md`

The file is now verified at the public specimen location and at its current checksum.

### What this review does not authorize

This review does not authorize:

- moving or renaming the README;
- copying it into the proposed repository location;
- committing or pushing it;
- publishing it;
- creating the missing route-control shell;
- treating direct source contact as Potent activation.

### Decision recorded

`SP-ENV-005` and `SP-ENV-006` are both approved for repository inclusion in the first release.

These publication decisions remain separate from copy, move, commit, push, and deployment execution.

---

## Environmental Support-Branch Ending Review — 2026-07-11

### Review surface

This pass inspected:

- the revised `This Walk Ends Here.txt`;
- its current working-assembly path;
- the Environmental `Support_Notes` inventory;
- its relationship to the gap-boundary support note;
- its stopping-point language;
- its completeness claims;
- its sensitive-information surface;
- the current Source Publication Ledger entry.

### Verified findings

- the file is project-authored support material rather than primary evidence;
- its exact current path is recorded;
- its size and SHA-256 checksum are recorded;
- it marks the end of the current `Support_Notes` branch;
- it explicitly states that the stopping point is not a completeness claim;
- it points the reader to `ENVIRONMENTAL_POTENT_SUPPORT_NOTE_GAP_BOUNDARY_001.md`;
- it preserves the route-control and semantic-support gaps;
- it permits direct primary-source contact through the human Prepared Walk;
- Potent activation remains paused;
- no credentials, secrets, personal contact information, private local paths, or restricted third-party source content were observed.

### Verification result

Verification remains:

`verified`

Publication advances to:

`approved_for_repository`

### Publication decision

Porter approves this artifact as:

`approved_for_repository`

**Authorizing human:** Porter  
**Decision date:** `2026-07-11`

The ending marker may travel with the initial public specimen at its recorded destination.

### What this review does not authorize

This review does not authorize:

- copying the file into its proposed repository location;
- committing or pushing it;
- publishing it;
- treating the stopping point as proof of completeness;
- treating direct source contact as Potent activation.

### Decision recorded

`SP-ENV-007` is approved for repository inclusion in the first release.

This publication decision remains separate from copy, move, commit, push, and deployment execution.

---

## Environmental Sandbox Manifest Review — 2026-07-11

### Review surface

This pass inspected:

- the installed `Source_Files/SANDBOX_MANIFEST.md`;
- all four Environmental source records;
- publication states and repository boundaries;
- official external retrieval surfaces;
- checksums, handholds, page locators, and occurrence guidance;
- the Room 4 cross-context landing set;
- the Part 2 restricted-content boundary;
- the revised packet README path into the manifest.

### Verified findings

- the manifest is project-authored route-control material rather than primary evidence;
- its public specimen path is recorded;
- its size and SHA-256 checksum are recorded;
- it carries all four reviewed Environmental source records;
- three third-party PDFs remain external under `reference_only`;
- the DNS derivative remains governed by `readable_companion_only`;
- the Part 1 official external return path is recorded;
- the Room 4 landing set requires both occurrences and preserves the non-merger boundary;
- the Part 2 restricted-content and sensitive-information limits remain visible;
- the README now routes through the manifest instead of promising local PDF binaries;
- no credentials, secrets, private local paths, or copied restricted source content were observed.

### Verification result

Verification remains:

`verified`

Publication advances to:

`approved_for_repository`

### Publication decision

Porter approves this artifact as:

`approved_for_repository`

**Authorizing human:** Porter  
**Decision date:** `2026-07-11`

The manifest may travel with the initial public specimen at its recorded destination.

It remains the public source-return bridge because the third-party PDFs stay external.

### What this review does not authorize

This review does not authorize:

- changing any underlying source publication state;
- copying the three external PDFs into the repository;
- treating the manifest as a source;
- treating companion-level return as complete primary-source return;
- committing, pushing, or deploying the manifest without the next execution authorization.

### Decision recorded

`SP-ENV-008` is approved for repository inclusion in the first release.

---

## Initial Funding Walk Entries

### SP-FUND-001 — Funding Sandbox Primary-Source Set

- **Artifact class:** `third_party_primary_source`
- **Canonical repository-facing identifier:** `funding-sandbox-primary-source-set`
- **Original filename or scope:** item-level filenames unresolved; provisional group entry
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Funding Walk primary-source set
- **Publisher or custodian:** unresolved
- **Retrieval location:** unresolved
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed or unresolved
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not started
- **Readable-companion status:** unresolved
- **Relationship to walk:** Funding Walk
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** complete item inventory, provenance, rights, file sizes, checksums, publication necessity
- **Notes:** This provisional group entry authorizes no member file. Replace or supplement with item-level entries after read-only inventory.

---

### SP-FUND-002 — Funding HTML Capture Set

- **Artifact class:** `third_party_html_capture`
- **Canonical repository-facing identifier:** `funding-html-capture-set`
- **Original filename or scope:** item-level filenames unresolved; provisional group entry
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Funding Walk HTML capture set
- **Publisher or custodian:** unresolved
- **Retrieval location:** unresolved
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** `text/html` or mixed
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** linked assets unresolved
- **Readable-companion status:** unresolved
- **Relationship to walk:** Funding Walk
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** complete inventory, capture provenance, linked assets, source-versus-companion status, rights
- **Notes:** No member file is authorized by this group entry.

---

### SP-FUND-003 — Funding Readable-Companion Set

- **Artifact class:** `readable_companion`
- **Canonical repository-facing identifier:** `funding-readable-companion-set`
- **Original filename or scope:** item-level filenames unresolved; provisional group entry
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Funding Walk readable-companion set
- **Publisher or custodian:** production method and authorship unresolved
- **Retrieval location:** internal project assembly or derived output; unresolved
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** unresolved
- **Readable-companion status:** present or possible; inventory unresolved
- **Relationship to walk:** Funding Walk navigation support
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** exact files, production method, omitted content, source linkage, labeling
- **Notes:** A readable companion must not be presented as the primary source.

---

### SP-FUND-004 — Funding Support-Note Set

- **Artifact class:** `project_authored_support_note`
- **Canonical repository-facing identifier:** `funding-support-note-set`
- **Original filename or scope:** item-level filenames unresolved; provisional group entry
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Funding Walk support-note set
- **Publisher or custodian:** Mettle Forge Lab; exact authorship unresolved
- **Retrieval location:** internal project assembly
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not applicable unless attachments exist
- **Readable-companion status:** not applicable
- **Relationship to walk:** Funding Walk gaps, boundaries, and activation limits
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** exact inventory, authorship, public role, internal-only content
- **Notes:** Support notes are not primary evidence.

---

### SP-FUND-005 — Funding Potent and Route-Control Set

- **Artifact class:** `potent_or_route_control`
- **Canonical repository-facing identifier:** `funding-potent-route-control-set`
- **Original filename or scope:** complete packet inventory unresolved
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Funding Wayfinding Potent and route-control materials
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not applicable unless attachments exist
- **Readable-companion status:** not applicable
- **Relationship to walk:** Funding Walk preparation and live guidance
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** exact inventory, engine/payload split, internal instructions, publication-safe fields
- **Notes:** No publication or Potent-conversion recipe is authorized.

## Initial Maintenance Walk Entries

### SP-MAINT-001 — Maintenance Sandbox Primary-Source Set

- **Artifact class:** `third_party_primary_source`
- **Canonical repository-facing identifier:** `maintenance-sandbox-primary-source-set`
- **Original filename or scope:** item-level filenames unresolved; provisional group entry
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Maintenance Walk primary-source set
- **Publisher or custodian:** unresolved
- **Retrieval location:** unresolved
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed or unresolved
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not started
- **Readable-companion status:** unresolved
- **Relationship to walk:** Maintenance Walk
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** complete item inventory, provenance, rights, file sizes, checksums, publication necessity
- **Notes:** This provisional group entry authorizes no member file. Replace or supplement with item-level entries after read-only inventory.

---

### SP-MAINT-002 — Maintenance HTML Capture Set

- **Artifact class:** `third_party_html_capture`
- **Canonical repository-facing identifier:** `maintenance-html-capture-set`
- **Original filename or scope:** item-level filenames unresolved; provisional group entry
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Maintenance Walk HTML capture set
- **Publisher or custodian:** unresolved
- **Retrieval location:** unresolved
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** `text/html` or mixed
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** linked assets unresolved
- **Readable-companion status:** unresolved
- **Relationship to walk:** Maintenance Walk
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** complete inventory, capture provenance, linked assets, source-versus-companion status, rights
- **Notes:** No member file is authorized by this group entry.

---

### SP-MAINT-003 — Maintenance Readable-Companion Set

- **Artifact class:** `readable_companion`
- **Canonical repository-facing identifier:** `maintenance-readable-companion-set`
- **Original filename or scope:** item-level filenames unresolved; provisional group entry
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Maintenance Walk readable-companion set
- **Publisher or custodian:** production method and authorship unresolved
- **Retrieval location:** internal project assembly or derived output; unresolved
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** unresolved
- **Readable-companion status:** present or possible; inventory unresolved
- **Relationship to walk:** Maintenance Walk navigation support
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** exact files, production method, omitted content, source linkage, labeling
- **Notes:** A readable companion must not be presented as the primary source.

---

### SP-MAINT-004 — Maintenance Support-Note Set

- **Artifact class:** `project_authored_support_note`
- **Canonical repository-facing identifier:** `maintenance-support-note-set`
- **Original filename or scope:** item-level filenames unresolved; provisional group entry
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Maintenance Walk support-note set
- **Publisher or custodian:** Mettle Forge Lab; exact authorship unresolved
- **Retrieval location:** internal project assembly
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not applicable unless attachments exist
- **Readable-companion status:** not applicable
- **Relationship to walk:** Maintenance Walk gaps, boundaries, and activation limits
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** exact inventory, authorship, public role, internal-only content
- **Notes:** Support notes are not primary evidence.

---

### SP-MAINT-005 — Maintenance Potent and Route-Control Set

- **Artifact class:** `potent_or_route_control`
- **Canonical repository-facing identifier:** `maintenance-potent-route-control-set`
- **Original filename or scope:** complete packet inventory unresolved
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Maintenance Wayfinding Potent and route-control materials
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not applicable unless attachments exist
- **Readable-companion status:** not applicable
- **Relationship to walk:** Maintenance Walk preparation and live guidance
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** exact inventory, engine/payload split, internal instructions, publication-safe fields
- **Notes:** No publication or Potent-conversion recipe is authorized.

## Mettle Forge Lab Asset Entries

### SP-ASSET-001 — Mettle Forge Lab Transparent Logo

- **Artifact class:** `mfl_visual_asset`
- **Canonical repository-facing identifier:** `mfl-logo-transparent`
- **Original filename or scope:** `MFL_Logo_2-Transp.png`
- **Current relative path:** `MFL_Logo_2-Transp.png`
- **Proposed repository path:** `03_PREPARED_WALK_001/MFL_Logo_2-Transp.png`
- **Source title:** Mettle Forge Lab transparent logo
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** Mettle Forge Lab project assembly
- **Retrieval date:** not applicable — first-party MFL asset
- **File size:** 919108 bytes
- **Checksum:** `SHA-256 1211985769edecc0f2773176acf0dcd806c274f6c066151625a712988d124a57`
- **Media type:** `image/png`
- **Rights or license information:** Mettle Forge Lab owns and controls this first-party asset; Porter confirms MFL repository-use authority on 2026-07-12.
- **Redistribution review:** MFL publication authority confirmed; downstream reuse terms remain pending
- **Sensitive-information review:** not applicable
- **Embedded-file review:** not applicable
- **Readable-companion status:** not applicable
- **Relationship to walk:** visual identity for the HTML specimen and related guides
- **Verification status:** `verified`
- **Publication state:** `pending_review`
- **Reviewer:** Porter Winston
- **Decision date:** `2026-07-12`
- **Unresolved questions:** canonical asset location, reuse terms, duplicate copies, first-release inclusion
- **Notes:** Ownership is resolved. Publication placement, release scope, and downstream reuse treatment remain separate decisions.

## Project-Authored Publication Entries

### SP-ROOT-001 — Repository README

- **Artifact class:** `project_authored_publication`
- **Canonical repository-facing identifier:** `repository-readme`
- **Original filename or scope:** `README.md`
- **Current relative path:** `README.md`
- **Proposed repository path:** `README.md`
- **Source title:** Wayfinding Prepared Walk Standard repository entrance
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** project root
- **Retrieval date:** not applicable — first-party MFL publication
- **File size:** 4890 bytes
- **Checksum:** `SHA-256 714645da52ad46f903ca4c4dcf591010bbc5192c6e4b34adde52803ad0ebf12f`
- **Media type:** `text/markdown`
- **Rights or license information:** MFL-authored material licensed under CC BY 4.0, subject to the exclusions stated in `LICENSE` and `THIRD_PARTY_NOTICES.md`
- **Redistribution review:** approved for the bounded first release
- **Sensitive-information review:** passed
- **Verification status:** `verified`
- **Publication state:** `approved_for_repository`
- **Reviewer:** Porter Winston
- **Decision date:** `2026-07-12`
- **Exact permitted destination:** `README.md`
- **Ordinary Git history:** permitted at the recorded checksum
- **Release treatment:** included in the bounded first release
- **Unresolved questions:** none for this release
- **Notes:** Public repository entrance; does not claim that held working assemblies or Potent packets are published.

### SP-ROOT-002 — Repository License Boundary

- **Artifact class:** `project_authored_publication`
- **Canonical repository-facing identifier:** `repository-license-boundary`
- **Original filename or scope:** `LICENSE`
- **Current relative path:** `LICENSE`
- **Proposed repository path:** `LICENSE`
- **Source title:** Wayfinding Prepared Walk Standard license scope
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** project root
- **Retrieval date:** not applicable — first-party MFL publication
- **File size:** 2376 bytes
- **Checksum:** `SHA-256 6f72124b2eaeabc702fc79fc52216dc52c253e6d0e4448b19b0003d03eda0b5a`
- **Media type:** `text/plain`
- **Rights or license information:** declares CC BY 4.0 for covered MFL-authored documentation and records explicit exclusions
- **Redistribution review:** approved for the bounded first release
- **Sensitive-information review:** passed
- **Verification status:** `verified`
- **Publication state:** `approved_for_repository`
- **Reviewer:** Porter Winston
- **Decision date:** `2026-07-12`
- **Exact permitted destination:** `LICENSE`
- **Ordinary Git history:** permitted at the recorded checksum
- **Release treatment:** included in the bounded first release
- **Unresolved questions:** future software licensing remains artifact-specific
- **Notes:** The linked CC BY 4.0 legal code governs licensed material where the project summary differs.

### SP-ROOT-003 — Third-Party Notices

- **Artifact class:** `project_authored_publication`
- **Canonical repository-facing identifier:** `third-party-notices`
- **Original filename or scope:** `THIRD_PARTY_NOTICES.md`
- **Current relative path:** `THIRD_PARTY_NOTICES.md`
- **Proposed repository path:** `THIRD_PARTY_NOTICES.md`
- **Source title:** Third-Party Notices
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** project root
- **Retrieval date:** not applicable — first-party MFL publication
- **File size:** 3877 bytes
- **Checksum:** `SHA-256 309efb630a25df47f29d4b38596bb425bbc443cd6271e667c5abfd2770d582a3`
- **Media type:** `text/markdown`
- **Rights or license information:** MFL-authored notice text is covered by the repository license; identified third-party works are not relicensed
- **Redistribution review:** approved for the bounded first release
- **Sensitive-information review:** passed
- **Verification status:** `verified`
- **Publication state:** `approved_for_repository`
- **Reviewer:** Porter Winston
- **Decision date:** `2026-07-12`
- **Exact permitted destination:** `THIRD_PARTY_NOTICES.md`
- **Ordinary Git history:** permitted at the recorded checksum
- **Release treatment:** included in the bounded first release
- **Unresolved questions:** none for this release
- **Notes:** Preserves the distinction between citation, source return, redistribution permission, and license ownership.

### SP-PUB-001 — Prepared Walk No. 001 HTML

- **Artifact class:** `project_authored_publication`
- **Canonical repository-facing identifier:** `prepared-walk-001`
- **Original filename or scope:** current source-assembly filename and final canonical filename require reconciliation
- **Current relative path:** unresolved
- **Proposed repository path:** `03_PREPARED_WALK_001/Prepared_Walk_No_001.html`
- **Source title:** Prepared Walk No. 001: Environmental Review
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** not applicable
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** `text/html`
- **Rights or license information:** Mettle Forge Lab publication status unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** inspect links and assets
- **Readable-companion status:** not applicable
- **Relationship to walk:** reader-facing non-AI implementation of the Environmental Walk
- **Verification status:** `partially_verified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** final filename, asset placement, source-link behavior, publication approval
- **Notes:** Project-authored status does not itself authorize public release.

---

### SP-PUB-002 — Walking with Evidence Field Guide

- **Artifact class:** `project_authored_publication`
- **Canonical repository-facing identifier:** `walking-with-evidence-field-guide`
- **Original filename or scope:** `03A – Walking with Evidence.html`
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Walking with Evidence
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** not applicable
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** `text/html`
- **Rights or license information:** Mettle Forge Lab publication status unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** inspect links, logo asset, and external Potent links
- **Readable-companion status:** not applicable
- **Relationship to walk:** public-facing field guide for the three walks
- **Verification status:** `partially_verified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** canonical filename, repository role, external-link review, asset placement, publication approval
- **Notes:** External Potent links require separate review before public release.

## Potent Packet Entries

### SP-POT-001 — Environmental Wayfinding Potent Packet

- **Artifact class:** `potent_or_route_control`
- **Canonical repository-facing identifier:** `environmental-wayfinding-potent`
- **Original filename or scope:** complete packet inventory unresolved
- **Current relative path:** unresolved
- **Proposed repository path:** `04_POTENTS/Wayfinding_Potent/EXAMPLE_PAYLOAD/` or another reviewed location
- **Source title:** Environmental Review Wayfinding Potent packet
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not applicable unless attachments exist
- **Readable-companion status:** not applicable
- **Relationship to walk:** live guided implementation of the Environmental Walk
- **Verification status:** `partially_verified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** engine/payload split, internal instructions, exact inventory, publication-safe fields
- **Notes:** Packet numbering follows `00` through `19`, unused `20`, instruction-set `21`.

---

### SP-POT-002 — Funding Wayfinding Potent Packet

- **Artifact class:** `potent_or_route_control`
- **Canonical repository-facing identifier:** `funding-wayfinding-potent`
- **Original filename or scope:** complete packet inventory unresolved
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Funding Wayfinding Potent packet
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not applicable unless attachments exist
- **Readable-companion status:** not applicable
- **Relationship to walk:** live guided implementation of the Funding Walk
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** engine/payload split, internal instructions, exact inventory, publication-safe fields
- **Notes:** No publication or conversion recipe is authorized.

---

### SP-POT-003 — Maintenance Wayfinding Potent Packet

- **Artifact class:** `potent_or_route_control`
- **Canonical repository-facing identifier:** `maintenance-wayfinding-potent`
- **Original filename or scope:** complete packet inventory unresolved
- **Current relative path:** unresolved
- **Proposed repository path:** unresolved
- **Source title:** Maintenance Wayfinding Potent packet
- **Publisher or custodian:** Mettle Forge Lab
- **Retrieval location:** internal project assembly
- **Retrieval date:** unresolved
- **File size:** unresolved
- **Checksum:** unresolved
- **Media type:** mixed text formats
- **Rights or license information:** unresolved
- **Redistribution review:** not started
- **Sensitive-information review:** not started
- **Embedded-file review:** not applicable unless attachments exist
- **Readable-companion status:** not applicable
- **Relationship to walk:** live guided implementation of the Maintenance Walk
- **Verification status:** `unverified`
- **Publication state:** `pending_review`
- **Reviewer:** unassigned
- **Decision date:** unresolved
- **Unresolved questions:** engine/payload split, internal instructions, exact inventory, publication-safe fields
- **Notes:** No publication or conversion recipe is authorized.

## Item-Level Inventory Rule

Provisional group entries for Funding and Maintenance must be replaced or supplemented with item-level entries before any member file is approved.

The inventory should record:

- exact filename;
- exact current relative path;
- file size;
- checksum;
- media type;
- artifact class;
- source or author;
- retrieval location;
- rights status;
- sensitivity status;
- proposed public role;
- publication state.

No group entry authorizes an unnamed member file.

## Readable-Companion Review Rule

Before a readable companion is published, record:

- primary source identity;
- production method;
- extraction or transformation tool;
- transformation date;
- omitted images;
- omitted tables;
- omitted footnotes;
- omitted attachments;
- altered layout;
- known extraction errors;
- exact return path to the primary source;
- label shown to the reader.

A readable companion must remain visibly derivative.

## Review Sequence

The recommended review sequence is:

1. perform a read-only inventory of all three sandboxes;
2. capture exact filenames, current relative paths, sizes, and media types;
3. calculate checksums without moving files;
4. identify publishers and retrieval locations;
5. review rights and redistribution status;
6. review personal, sensitive, and embedded material;
7. classify HTML captures and readable companions;
8. identify which artifacts are necessary for the public specimen;
9. assign item-level publication states;
10. request separate authorization before copying, committing, or publishing anything.

## Approval Record Requirements

Any entry moved beyond `pending_review` should record:

- reviewer;
- authorizing human;
- decision date;
- exact publication state;
- exact permitted destination;
- whether ordinary Git history is permitted;
- whether release-only distribution is required;
- checksum at approval;
- required notices;
- required labels;
- unresolved limits;
- post-publication verification.

## Held Line

`pending_review` is not permission.

A source can remain returnable without entering Git history.

Publication follows review, not proximity.