# Prepared Walk Readable Companion Specification

**Status:** Working Draft v0.1  
**Artifact class:** Normative specification  
**Parent standard:** `PREPARED_WALK_STANDARD.md`  
**Related specifications:** `SOURCE_HANDHOLD_SPEC.md`, `ROOM_ANATOMY.md`, `BOUNDARY_CHARTER_SPEC.md`  
**Scope:** Derivative reading surfaces used to improve search, rendering, navigation, or accessibility while preserving return to a primary source

## 1. Purpose

A readable companion is a derivative surface created to make a source easier to search, read, render, navigate, or access.

A readable companion may help a reader:

- locate a landing phrase;
- inspect surrounding text;
- navigate a poorly rendered document;
- access extracted text;
- follow headings or sections;
- read material with assistive technology;
- identify tables, images, attachments, or other source regions;
- return to a difficult primary source.

A readable companion does not become the source.

It does not inherit the source's authority merely because it is easier to use.

Its purpose is to support source contact while keeping the distinction between derivative access and primary-source identity visible.

## 2. Normative Language

This specification uses **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** as defined in `PREPARED_WALK_STANDARD.md`.

A readable companion conforms only when its relationship to the primary source, production method, limitations, landing behavior, and return path remain inspectable.

Conformance does not establish:

- source authenticity;
- extraction accuracy;
- legal redistribution rights;
- completeness;
- domain adequacy;
- correct interpretation.

## 3. Definition

A **primary source** is the original or externally issued artifact to which the Prepared Walk ultimately returns.

A **readable companion** is a derivative artifact created to improve access to that primary source.

A **companion record** is the inspectable description of:

- which primary source the companion accompanies;
- how the companion was produced;
- what changed;
- what may be missing;
- how handholds behave;
- how the reader returns to the primary source.

A **companion landing** is a location reached within the readable companion.

A **primary-source landing** is the corresponding location in the primary source.

These landings may be related.

They MUST NOT be assumed to be identical without verification.

## 4. Governing Boundary

### COMPANION-001

Every readable companion MUST preserve this boundary:

> A readable companion supports access. It does not become the source.

The companion MUST NOT be presented as:

- the original record;
- a complete reproduction unless that condition has been verified;
- an authoritative replacement;
- a source-authentication mechanism;
- an interpretation;
- a conclusion;
- a neutral transformation merely because it was machine-generated.

## 5. When a Readable Companion May Be Used

### COMPANION-002

A Prepared Walk MAY use a readable companion when the primary source is difficult to:

- search;
- render;
- navigate;
- copy from;
- read with assistive technology;
- inspect because of layout;
- access because of unstable public interfaces;
- use consistently across devices or viewers.

A companion SHOULD NOT be created merely to make the source appear cleaner, simpler, or more persuasive.

The need for the companion SHOULD be recorded.

## 6. Required Primary-Source Relationship

### COMPANION-003

Every readable companion MUST identify one primary source or one explicitly bounded source set.

The relationship MUST include:

- exact primary-source filename or retrieval identifier;
- source title where available;
- original publisher or custodian where known;
- retrieval location where publication permits;
- retrieval date where known;
- checksum where available;
- companion filename;
- companion version or build identifier;
- production method;
- verification status;
- return instructions.

A companion without an identifiable primary source MUST NOT be used as a verified route landing.

## 7. Companion Classification

### COMPANION-004

Every readable companion MUST declare its companion class.

Permitted classes include:

- `text_extraction`;
- `ocr_transcription`;
- `reflowed_html`;
- `reflowed_markdown`;
- `plain_text_companion`;
- `table_transcription`;
- `image_description`;
- `accessibility_rendition`;
- `search_index_surface`;
- `combined_companion`;
- another explicitly defined derivative class.

File extension alone does not determine companion class.

An HTML file may be:

- an original source HTML artifact;
- a captured source page;
- a readable companion;
- an index surface;
- a project-authored route surface.

The class MUST be declared rather than inferred.

## 8. Visible Companion Notice

### COMPANION-005

Every reader-facing companion MUST include or travel with a visible companion notice.

The notice MUST state:

- that the artifact is derivative;
- the primary source it accompanies;
- the companion class;
- how it was produced;
- whether the companion has been verified;
- what material may be missing or altered;
- how to return to the primary source.

The notice SHOULD appear near the beginning of the companion or in an immediately adjacent manifest.

A notice hidden only in builder documentation is insufficient.

## 9. Minimum Companion Notice

A minimum visible notice SHOULD resemble:

```text
Readable Companion

This artifact is a derivative reading surface for:

[exact primary-source identity]

Companion class:
[declared class]

Produced by:
[method or tool]

Known limitations:
[list or “none presently recorded”]

Verification status:
[status]

This companion supports search and navigation.
It does not replace the primary source.

Return to source:
[exact instruction]
```

The wording MAY vary.

The required distinctions MUST remain visible.

## 10. Production Disclosure

### COMPANION-006

The companion record MUST describe how the derivative was produced.

The disclosure MUST identify, where applicable:

- software or tool;
- tool version;
- extraction method;
- OCR engine;
- conversion settings;
- manual editing;
- cleanup operations;
- normalization operations;
- page-range limits;
- excluded attachments;
- output encoding;
- production date;
- producer or responsible role.

Statements such as “converted,” “cleaned,” or “made readable” are not sufficient by themselves.

The transformation must remain inspectable enough to understand what may have changed.

## 11. Manual Intervention

### COMPANION-007

Any manual intervention affecting source text MUST be disclosed.

Manual intervention includes:

- correcting OCR;
- changing punctuation;
- joining broken lines;
- removing headers or footers;
- reconstructing paragraphs;
- renaming headings;
- rewriting tables;
- inserting missing text;
- removing repeated material;
- changing capitalization;
- modernizing spelling;
- adding explanatory labels.

A companion MUST NOT silently present edited text as direct source text.

Where corrections are made, the builder SHOULD preserve:

- the extracted form;
- the corrected form;
- the reason for correction;
- the reviewer;
- the verification state.

## 12. Text Fidelity

### COMPANION-008

A readable companion SHOULD preserve source wording as faithfully as its production method permits.

It MUST NOT silently:

- paraphrase source language;
- summarize paragraphs;
- improve grammar;
- replace technical terms;
- normalize disputed names;
- alter quoted language;
- collapse distinct passages;
- remove uncertainty markers;
- turn partial text into complete text.

Where exact fidelity cannot be maintained, the limitation MUST be stated.

## 13. Layout Changes

### COMPANION-009

The companion record MUST disclose material layout changes.

Relevant changes include:

- columns converted into linear text;
- page breaks removed;
- headings inferred;
- tables flattened;
- footnotes moved;
- sidebars inserted into body text;
- captions separated from images;
- lists reconstructed;
- reading order inferred;
- headers and footers removed;
- hyphenated words joined;
- line breaks normalized.

Readable order is not automatically source order.

If reading order was inferred, that fact MUST be visible.

## 14. Tables

### COMPANION-010

If the primary source contains tables, the companion record MUST state whether tables were:

- preserved structurally;
- converted to plain text;
- converted to Markdown;
- partially extracted;
- omitted;
- manually reconstructed;
- unreadable;
- verified.

A flattened table MUST NOT be presented as structurally identical to the source table.

A route landing that depends upon row, column, alignment, or visual comparison MUST return to the primary table unless equivalent structure has been verified.

## 15. Images, Maps, and Diagrams

### COMPANION-011

If the primary source contains images, maps, charts, diagrams, seals, stamps, handwritten marks, or visual annotations, the companion record MUST state whether they were:

- preserved;
- described;
- linked;
- omitted;
- partially represented;
- unreadable;
- not reviewed.

Extracted text does not preserve visual meaning by itself.

A route MUST NOT rely upon omitted visual material without a primary-source return.

## 16. Footnotes, Endnotes, and Citations

### COMPANION-012

The companion record MUST state how footnotes, endnotes, citations, and cross-references were handled.

It MUST identify whether they were:

- preserved in place;
- moved;
- renumbered;
- flattened;
- omitted;
- disconnected from their markers;
- not reviewed.

A landing dependent upon a footnote relationship MUST preserve a usable path between marker and note.

## 17. Attachments and Embedded Files

### COMPANION-013

The companion record MUST disclose whether the primary source contains:

- attachments;
- embedded files;
- portfolios;
- layers;
- linked exhibits;
- appendices;
- supplemental media.

It MUST state whether those materials were:

- included;
- extracted separately;
- omitted;
- inaccessible;
- not reviewed.

A companion representing only the main document MUST NOT imply that embedded or attached material was also represented.

## 18. Page and Section References

### COMPANION-014

When the companion changes pagination or section order, the route MUST preserve a cross-reference to the primary source where practical.

Cross-reference methods MAY include:

- original page number;
- printed page label;
- PDF page index;
- section heading;
- paragraph identifier;
- table label;
- anchor ID;
- source excerpt checksum;
- another stable locator.

Companion line numbers alone SHOULD NOT be the only return path unless they are generated reproducibly and linked to a stable version.

## 19. Canonical Source Identity

### COMPANION-015

The primary source remains the canonical evidentiary identity.

The companion MUST use a distinct filename or identifier.

The companion filename SHOULD visibly indicate derivative status.

Possible conventions include:

```text
source-name.readable.html
source-name.companion.md
source-name.extracted.txt
source-name.ocr.txt
source-name.table-companion.md
```

A project MAY use another naming convention.

The derivative status MUST remain obvious.

A companion MUST NOT reuse the exact filename of the primary source with only a different folder location if that could create identity confusion.

## 20. Companion Version Identity

### COMPANION-016

Every fixed companion SHOULD have:

- a version label or build identifier;
- a production date;
- a checksum;
- the checksum or version identity of the primary source used;
- a record of later revisions.

If the primary source changes, the companion MUST be reviewed again.

If the companion changes, handholds verified against it MUST be reviewed again.

## 21. Handhold Verification Surfaces

### COMPANION-017

Every handhold using a readable companion MUST declare where verification occurred.

Permitted verification surfaces are:

- `primary_source`;
- `readable_companion`;
- `both`;
- `manual_crosswalk`;
- `blocked`.

The route MUST NOT imply primary-source phrase verification when the phrase was verified only in the companion.

The handhold record SHOULD contain:

```yaml
verification_surface: readable_companion
primary_source_crosscheck: pending_review
```

or an equivalent explicit record.

## 22. Companion-Only Handholds

### COMPANION-018

A companion-only handhold MAY be used when the primary source is not reliably searchable.

The route MUST then state:

- that search occurs in the companion;
- why the companion is being used;
- whether the same language has been located in the primary source;
- how the reader returns to the primary source;
- what limitation remains.

A companion-only handhold MUST NOT be described as a verified primary-source handhold unless primary-source confirmation has occurred.

## 23. Dual Verification

### COMPANION-019

Where practical, important handholds SHOULD be verified in both:

1. the readable companion;
2. the primary source.

Dual verification SHOULD record:

- companion hit count;
- primary-source location;
- wording differences;
- layout differences;
- omissions;
- verifier;
- date;
- result.

Dual verification strengthens inspectability.

It does not establish source authenticity or correct interpretation.

## 24. Search Behavior

### COMPANION-020

The companion record MUST describe expected search behavior.

It SHOULD identify:

- canonical search string;
- expected hit count;
- case sensitivity;
- punctuation sensitivity;
- whitespace normalization;
- OCR uncertainty;
- hyphenation behavior;
- known duplicate passages;
- disambiguation instructions.

Search behavior in the companion MUST NOT be assumed to match search behavior in the primary source.

## 25. Quotation from a Companion

### COMPANION-021

A route MAY display source language located through a companion.

If the exact wording has not been confirmed in the primary source, the route MUST disclose that the wording is companion-derived.

An AI or guide MUST NOT state:

> The primary source says—

when the wording has only been observed in an unverified derivative surface.

Preferred bounded language includes:

> The readable companion presents the phrase—

or:

> This phrase was located in the readable companion and remains pending primary-source crosscheck.

## 26. Nearby Reading Area

### COMPANION-022

A companion landing MUST define a nearby reading area.

The route MUST state whether the local neighborhood corresponds to:

- a primary-source paragraph;
- a source page;
- a source section;
- a reconstructed text region;
- an inferred reading order;
- another bounded area.

If the companion has changed the reading order, the route MUST disclose that condition.

The reader SHOULD be given a practical way to inspect the corresponding primary-source neighborhood.

## 27. Return to Primary Source

### COMPANION-023

Every readable-companion landing MUST include a return path to the primary source.

The return path MUST identify:

- primary-source identity;
- retrieval or repository location;
- primary-source locator;
- expected confirmation;
- any known mismatch between companion and source.

The reader MUST be able to distinguish:

```text
return to companion
```

from:

```text
return to primary source
```

A return to the companion alone does not complete primary-source return unless the route's declared activation level explicitly permits companion-level return and preserves that limitation.

## 28. Companion-Level Return

A route MAY define a limited companion-level return when:

- the primary source cannot presently be searched;
- access is temporarily blocked;
- the primary source remains external;
- accessibility requires the companion;
- another documented condition applies.

The route MUST state:

- that return is occurring at the companion level;
- why primary-source return is incomplete;
- what stronger verification must wait;
- whether the walk remains active;
- whether the Gate has been reached.

Companion-level return MUST NOT be presented as full primary-source return.

## 29. Source Substitution Boundary

### COMPANION-024

A readable companion MUST NOT silently substitute for the primary source.

Substitution occurs when the guide, route, or AI:

- treats companion text as original text without disclosure;
- omits the primary-source identity;
- presents companion pagination as source pagination;
- implies omitted visuals are absent from the source;
- treats companion completeness as source completeness;
- continues after primary-source return has failed without naming the gap.

An approved companion pathway MUST be declared before the walk begins or introduced through an explicit Gate and route revision.

## 30. Human-Only Implementation

A person walking without AI MUST be able to determine:

- that the artifact is a companion;
- which primary source it accompanies;
- why it exists;
- what changed;
- what may be missing;
- where the handhold was verified;
- how to return to the primary source;
- whether return is complete or limited.

The companion notice and return instructions MUST remain visible without AI assistance.

The human-only walk MUST NOT depend upon hidden prompts to reveal derivative status.

## 31. AI-Guided Implementation

An AI companion MUST:

- identify when it is using a readable companion;
- name the primary source;
- preserve the companion classification;
- preserve known limitations;
- distinguish companion verification from primary-source verification;
- avoid silent substitution;
- disclose blocked primary-source return;
- stop when the permitted activation level is exceeded;
- preserve the same boundaries visible to the human-only walker.

An AI MUST NOT:

- call a companion the source;
- claim source quotation from unverified companion text;
- conceal OCR uncertainty;
- reconstruct missing content as though observed;
- infer omitted tables or images;
- treat cleaner formatting as stronger evidence;
- imply that companion search success authenticates the source;
- continue past a failed source-return condition.

## 32. Companion Failure Conditions

A readable companion fails route use when:

- its primary source cannot be identified;
- its derivative status is hidden;
- its production method is unknown;
- material omissions are undisclosed;
- its handhold does not match the recorded version;
- expected search behavior fails;
- the route cannot distinguish companion from source;
- its return path is absent;
- its primary-source relationship is materially ambiguous;
- it contains silent substantive editing;
- it creates a misleading reading order;
- it is used beyond its declared verification level;
- publication rights or sensitivity conditions prohibit its use.

A failure MUST be reported.

The route MUST stop or reduce its activation level.

It MUST NOT infer around the failure.

## 33. Verification Status

Each companion MUST carry one verification status:

- `verified`;
- `verified_with_limitations`;
- `pending_review`;
- `failed`;
- `blocked`.

`verified` means that the declared companion conditions were checked.

It does not mean every character was proven identical to the primary source unless that specific test was performed and recorded.

`verified_with_limitations` MUST identify the limitations.

`pending_review` is not approval.

`failed` and `blocked` companions MUST NOT be used as verified active landings.

## 34. Publication Status

A companion MUST also carry a publication state distinct from its verification status.

Permitted publication states may include:

- `approved_for_repository`;
- `approved_for_release_only`;
- `reference_only`;
- `withheld`;
- `pending_review`.

Verification does not create redistribution permission.

Publication permission does not establish fidelity.

These decisions MUST remain separate.

## 35. Rights and Provenance

A readable companion derived from a third-party source may itself carry rights restrictions.

Before publication, the project MUST review:

- rights in the primary source;
- rights in the derivative;
- redistribution status;
- attribution requirements;
- personal or sensitive information;
- embedded content;
- jurisdictional restrictions;
- source terms of use;
- whether external retrieval is safer than repository inclusion.

The project license MUST NOT silently relicense third-party source content or its derivative transcription.

## 36. Sensitive Material

A readable companion MUST NOT expose material that the primary source did not lawfully or intentionally make available.

Companion production SHOULD be reviewed for:

- hidden text;
- redacted text exposed through extraction;
- document metadata;
- personal information;
- private contact information;
- embedded attachments;
- comments;
- revision history;
- tracked changes;
- inaccessible layers;
- sensitive OCR output.

A companion MUST NOT defeat source redactions.

If extraction exposes apparently redacted material, publication MUST stop pending review.

## 37. Accessibility

A readable companion MAY serve as an accessibility rendition.

Accessibility companions SHOULD support:

- logical heading order;
- keyboard navigation;
- descriptive link text;
- image descriptions;
- table structure;
- sufficient contrast;
- scalable text;
- screen-reader compatibility;
- clear source-return instructions.

Accessibility improvement MUST NOT silently introduce interpretation.

Image descriptions and reconstructed table headings MUST be labeled as derivative contributions.

## 38. Companion Manifest Record

A builder SHOULD maintain a companion record such as:

```yaml
companion_id: WALK_001_COMPANION_01
route_id: WALK_001

primary_source:
  filename: example-source.pdf
  repository_path: Source_Files/example-source.pdf
  publisher: Example Agency
  retrieval_location: pending_review
  retrieval_date: pending_review
  checksum: pending_review

companion:
  filename: example-source.readable.html
  repository_path: Readable_Companions/example-source.readable.html
  class: reflowed_html
  version: 0.1
  checksum: pending_review
  produced_by: pending_review
  produced_on: pending_review

production:
  method: text extraction and HTML reflow
  tool: pending_review
  manual_intervention:
    - none presently recorded

representation:
  text_preserved: pending_review
  layout_changed: true
  tables:
    status: pending_review
  images:
    status: omitted
  footnotes:
    status: pending_review
  attachments:
    status: not_reviewed

handhold:
  canonical_search_string: exact landing phrase
  verification_surface: readable_companion
  expected_hit_count: 1
  primary_source_crosscheck: pending_review

return:
  primary_source_locator: page and section pending review
  status: companion_level_only

verification:
  status: pending_review
  reviewer: unresolved
  date: unresolved
  limitations:
    - primary-source phrase crosscheck not complete

publication:
  state: pending_review
  rights_review: unresolved
```

The serialization MAY vary.

The required relationship, limitations, and return conditions MUST remain inspectable.

## 39. Reader-Facing Companion Label

A reader-facing companion SHOULD include a short label such as:

```markdown
> **Readable companion — not the primary source**
>
> This file was created to support search and navigation.
> It accompanies `example-source.pdf`.
>
> Known limitations:
> - page layout changed;
> - images omitted;
> - tables not yet verified.
>
> Return to the primary source before carrying a source-level observation forward.
```

The label MAY be adapted to the medium.

Its boundary MUST remain equally clear.

## 40. Companion Validation Checklist

Before a companion is used in a published Prepared Walk, verify:

- [ ] The primary source is identified exactly.
- [ ] The companion is visibly labeled as derivative.
- [ ] Companion class is declared.
- [ ] Production method is recorded.
- [ ] Tool and version are recorded where available.
- [ ] Manual intervention is disclosed.
- [ ] Layout changes are disclosed.
- [ ] Table handling is recorded.
- [ ] Image, map, and diagram handling is recorded.
- [ ] Footnote and citation handling is recorded.
- [ ] Attachment and embedded-file handling is recorded.
- [ ] Source and companion filenames are distinct.
- [ ] Source and companion checksums are recorded where available.
- [ ] Companion version is identifiable.
- [ ] Handhold verification surface is declared.
- [ ] Expected hit behavior is recorded.
- [ ] Primary-source crosscheck status is visible.
- [ ] Nearby reading area is bounded.
- [ ] Return path to the primary source is explicit.
- [ ] Companion-level return is labeled where applicable.
- [ ] Source substitution does not occur.
- [ ] Human-only users can identify the companion boundary.
- [ ] AI-guided behavior preserves the same boundary.
- [ ] Sensitive-material review has occurred.
- [ ] Rights and publication status are recorded.
- [ ] Verification status is recorded.
- [ ] Known limitations remain visible.

## 41. Relationship to the Boundary Charter

A readable companion creates several predictable interpretive pressures.

The Prepared Walk SHOULD evaluate boundaries such as:

- readable access is not primary-source identity;
- extracted text is not complete source representation;
- search success is not source authenticity;
- companion pagination is not source pagination;
- omitted visual content is not absent source content;
- OCR confidence is not textual certainty;
- derivative clarity is not evidentiary strength.

These boundaries SHOULD appear where the companion is used, not only in internal documentation.

## 42. Relationship to Source Handholds

`SOURCE_HANDHOLD_SPEC.md` governs the route landing.

This specification governs the derivative surface through which that landing may be reached.

A handhold record using a companion MUST preserve:

- companion identity;
- primary-source identity;
- verification surface;
- search behavior;
- limitations;
- primary-source return status.

Neither specification replaces the other.

## 43. Relationship to Room Anatomy

When a room opens a readable companion:

### Stand Here

MUST identify the surface as a readable companion.

### Open

MUST name both the companion and its primary source relationship.

### Find

MUST state whether the phrase is searched in the companion, the primary source, or both.

### Look Around

MUST keep known transformation limits visible.

### Carry This Boundary

MUST preserve the distinction between readable access and primary-source identity.

### Return Before Moving On

MUST direct the reader toward the declared primary-source return or clearly identify companion-level return.

## 44. Relationship to Conformance

A Prepared Walk MAY conform while using readable companions.

Conformance requires that companion use be explicit, bounded, inspectable, and returnable at the declared level.

A walk MUST NOT receive full primary-source-return conformance when its consequential landings return only to unverified companion surfaces.

Partial or limited conformance SHOULD be available for honest companion-level implementations.

Detailed classifications will be defined in `CONFORMANCE.md`.

## 45. Companion Revisions

A companion revision requires route review when it changes:

- text content;
- reading order;
- headings;
- tables;
- images or descriptions;
- handhold position;
- hit count;
- source mapping;
- primary-source locator;
- omissions;
- verification status;
- publication state.

A purely cosmetic change MAY be treated as non-behavioral only when:

- text is unchanged;
- source mapping is unchanged;
- handholds are unchanged;
- return behavior is unchanged;
- the classification is recorded.

## 46. Held Line

A readable companion may clear the glass.

It does not become the landscape.

Name the derivative.

Preserve the source.

Return through both.