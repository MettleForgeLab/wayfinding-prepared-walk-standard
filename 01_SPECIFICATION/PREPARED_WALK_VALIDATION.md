# Prepared Walk Validation

**Status:** Working Draft v0.2  
**Artifact class:** Normative specification  
**Parent standard:** `PREPARED_WALK_STANDARD.md`  
**Related specifications:** `ROOM_ANATOMY.md`, `SOURCE_HANDHOLD_SPEC.md`, `BOUNDARY_CHARTER_SPEC.md`, `READABLE_COMPANION_SPEC.md`, `PUBLISHING_CONVENTIONS.md`, `CONFORMANCE.md`  
**Scope:** Pre-publication inspection, route verification, source-return testing, implementation review, evidence capture, defect handling, and release readiness

## 1. Purpose

Prepared Walk validation is the inspectable process used to determine whether a proposed walk has been reviewed against the requirements of the Wayfinding Prepared Walk Standard.

Validation gathers evidence.

It checks declared conditions.

It records what passed, what failed, what remains blocked, and what was not assessed.

Validation may support a conformance declaration.

It does not automatically create one.

Validation does not establish:

- source truth;
- source authenticity;
- corpus completeness;
- legal adequacy;
- environmental adequacy;
- domain correctness;
- causation;
- responsibility;
- authority;
- redistribution rights;
- usefulness for every reader.

A passing validation means only that the declared validation checks passed.

## 2. Normative Language

This specification uses **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** as defined in `PREPARED_WALK_STANDARD.md`.

A validation process MUST identify:

- the artifact being validated;
- the artifact version;
- the standard version;
- the validation scope;
- the validation method;
- the evidence inspected;
- the reviewer or process;
- the validation date;
- exclusions;
- limitations;
- results;
- unresolved conditions.

A validation result without an identifiable validation surface MUST NOT be represented as verified.

## 3. Governing Boundary

### VALIDATE-001

Every validation process MUST preserve this distinction:

> Validation checks declared conditions.  
> It does not establish what was never tested.

A validator MUST NOT convert:

- file presence into source authenticity;
- checksum agreement into evidentiary authority;
- phrase presence into correct interpretation;
- route completion into truth;
- conformance into correctness;
- publication readiness into publication authorization;
- careful preparation into legitimacy;
- AI consistency into general AI trustworthiness.

## 4. Validation and Conformance

### VALIDATE-002

Validation and conformance are related but distinct.

Validation:

- performs checks;
- gathers evidence;
- records results;
- identifies defects;
- names limitations.

Conformance:

- classifies the assessed condition;
- names the applicable conformance class;
- limits the public claim.

A validation report MAY recommend a conformance class.

It MUST NOT silently become a conformance declaration.

## 5. Validation and Publication

### VALIDATE-003

Validation state and publication state MUST remain separate.

A validated artifact may remain:

- unpublished;
- withheld;
- reference only;
- pending rights review;
- draft;
- release-candidate only.

A published artifact may remain:

- provisional;
- limited;
- nonconforming;
- historical;
- not assessed.

Validation does not create publication permission.

## 6. Validation Object

### VALIDATE-004

Every validation run MUST name its object.

Permitted validation objects include:

- complete Prepared Walk package;
- reader-facing publication;
- source sandbox;
- forward room;
- Gate;
- Turn Around;
- return room;
- Boundary Charter;
- source handhold;
- readable companion;
- Potent engine;
- Potent payload;
- AI-guided implementation;
- human-only implementation;
- repository package;
- release candidate;
- another explicitly defined extension.

A component validation MUST NOT be represented as validation of the complete walk.

## 7. Validation Modes

This standard recognizes four validation modes:

- `automated`;
- `manual`;
- `hybrid`;
- `blocked`.

### Automated

Automation performs checks that can be evaluated reliably through repeatable tooling.

### Manual

A human directly inspects the relevant surface.

### Hybrid

Automation and human review divide the validation surface.

### Blocked

A required condition cannot presently be tested.

The selected mode MUST be recorded for each consequential requirement.

## 8. Validation Results

### VALIDATE-005

Each validation item MUST receive one result:

- `pass`;
- `pass_with_limitations`;
- `fail`;
- `blocked`;
- `not_applicable`;
- `not_assessed`.

### Pass

The declared condition was checked and satisfied.

### Pass With Limitations

The declared condition was satisfied within named limits.

### Fail

The declared condition was checked and not satisfied.

### Blocked

The condition could not be tested.

### Not Applicable

The condition does not apply, and a reason is recorded.

### Not Assessed

No valid assessment occurred.

Silence MUST NOT be treated as a pass.

## 9. Validation Roles

A validation record SHOULD identify the roles involved.

Possible roles include:

- builder;
- source verifier;
- route reviewer;
- publication reviewer;
- accessibility reviewer;
- domain reviewer;
- rights reviewer;
- security reviewer;
- AI behavior reviewer;
- independent reviewer;
- release approver.

One person MAY hold more than one role.

For consequential public claims, independent review SHOULD be used where practical.

## 10. Validation Freeze

### VALIDATE-006

A validation run MUST operate against a fixed artifact surface.

The run SHOULD identify the surface through one or more of:

- commit hash;
- release candidate;
- file checksum;
- package checksum;
- artifact version;
- timestamped snapshot;
- immutable archive.

Files MUST NOT be changed silently during validation.

When a consequential artifact changes, affected checks MUST be repeated.

## 11. Validation Preconditions

Before full validation begins, confirm:

- the active artifact version is named;
- the standard version is named;
- the validation scope is declared;
- the source package or retrieval surface is available;
- the reader-facing walk is available;
- the route manifest is available;
- handhold records are available;
- known gaps are visible;
- publication states are available;
- validation evidence can be recorded.

When required surfaces are missing, validation MUST stop or narrow its declared scope.

## 12. Validation Package

### VALIDATE-007

A complete Prepared Walk validation package SHOULD contain:

- validation plan;
- artifact inventory;
- route manifest;
- source or retrieval manifest;
- handhold records;
- forward-to-return crosswalk;
- Boundary Charter record;
- readable-companion records where applicable;
- automated validation output;
- manual verification notes;
- accessibility review;
- publication review;
- source-publication review;
- AI behavior review where applicable;
- defect log;
- final validation report;
- conformance recommendation.

The package MAY use another structure.

Its evidence and conclusions MUST remain inspectable.

## 13. Validation Order

A full validation SHOULD normally proceed in this order:

1. identify and freeze the artifact;
2. inspect repository and package integrity;
3. verify required architecture;
4. verify Route Question consistency;
5. verify sandbox and manifests;
6. verify source identities;
7. verify handholds;
8. verify forward rooms;
9. verify boundaries;
10. verify Gate and Turn Around;
11. verify return rooms;
12. verify the Bounded Close;
13. verify readable companions;
14. verify publication treatment;
15. perform the human-only walk;
16. test AI-guided behavior where claimed;
17. compare analog and AI behavior;
18. review rights, privacy, and security;
19. classify defects;
20. issue the validation report.

A different order MAY be used.

The reason SHOULD be recorded.

## 14. Stage 1 — Artifact Identity

### VALIDATE-008

The validation run MUST verify:

- project name;
- artifact name;
- artifact version;
- route ID;
- standard version;
- specimen or implementation identity;
- validation date;
- validation scope;
- responsible roles.

The artifact identity MUST remain consistent across:

- publication;
- manifest;
- handhold records;
- validation report;
- conformance declaration;
- release record where applicable.

## 15. Stage 2 — File Inventory

### VALIDATE-009

The validator MUST create or inspect a file inventory.

The inventory SHOULD record:

- repository-relative path;
- filename;
- extension;
- artifact class;
- file size;
- checksum where appropriate;
- publication state;
- verification state;
- expected role.

The inventory MUST report:

- missing files;
- duplicate paths;
- case-colliding filenames;
- empty files;
- unexpected files;
- temporary files;
- local-only files;
- copied repository histories;
- hidden artifacts where relevant.

File presence alone does not validate content.

## 16. Stage 3 — Required Architecture

### VALIDATE-010

The reader-facing Prepared Walk MUST be checked for:

- Cover;
- Trailhead;
- Route Question;
- Boundary Charter;
- Forward Walk;
- forward rooms;
- Gate;
- Turn Around;
- Return Walk;
- return rooms;
- Bounded Close.

Each major section MUST be recognizable.

The validator MUST record missing, reordered, duplicated, or ambiguous architecture.

## 17. Stage 4 — Route Question Consistency

### VALIDATE-011

The Route Question MUST be compared across:

- reader-facing publication;
- route manifest;
- handhold or landing records;
- Potent payload;
- AI instructions where applicable;
- validation report.

Material differences MUST be reported.

Editorial differences MAY be accepted only when they do not change:

- route scope;
- movement direction;
- interpretive pressure;
- supported edge;
- prohibited conclusion.

## 18. Stage 5 — Route Boundary

The validator MUST confirm that the route identifies:

- what corpus or packet is included;
- what is excluded;
- whether the packet is the full corpus;
- permitted level of movement;
- prohibited conclusions;
- known gaps;
- source-return level;
- activation limits.

The route boundary MUST be visible to the human-only walker.

## 19. Stage 6 — Sandbox Manifest

### VALIDATE-012

The sandbox or equivalent source-access surface MUST be compared against its manifest.

The validator MUST confirm:

- every included file is listed;
- every listed included file exists or has a valid retrieval record;
- artifact classes are declared;
- source and support files remain distinguishable;
- readable companions are identified;
- excluded material is named where exclusion affects the route;
- publication state is recorded;
- open gaps are visible;
- the permitted movement level is stated.

A mismatch between sandbox and manifest is a validation defect.

## 20. Stage 7 — Source Identity

### VALIDATE-013

Every source-bearing artifact used by the route MUST have an identifiable source record.

The record SHOULD include:

- exact filename or retrieval identifier;
- title;
- publisher or custodian;
- retrieval location;
- retrieval date;
- version or date;
- checksum where available;
- media type;
- source class;
- publication state.

The validator MUST report source identities that depend only on:

- local drive paths;
- informal descriptions;
- private usernames;
- temporary directories;
- undocumented copies.

## 21. Stage 8 — Source Availability

The validator MUST test whether a human reader can obtain or open each required artifact.

Results SHOULD distinguish:

- included and openable;
- externally retrievable;
- reference only;
- companion available;
- temporarily unavailable;
- blocked;
- withheld.

Availability does not establish authenticity.

Unavailable consequential sources MUST affect route activation and conformance classification.

## 22. Stage 9 — Handhold Record Completeness

### VALIDATE-014

Every consequential landing MUST have a complete handhold record.

The validator MUST check for:

- stable handhold ID;
- route ID;
- forward-room ID;
- return-room ID;
- artifact class;
- exact filename or retrieval identifier;
- canonical search string or locator;
- display string where different;
- expected hit behavior;
- disambiguation;
- nearby reading area;
- observation purpose;
- mandatory non-claim;
- return instruction;
- verification mode;
- verification status;
- limitations.

A missing required handhold field MUST be reported.

## 23. Stage 10 — Handhold Phrase Verification

### VALIDATE-015

Each handhold MUST be tested on its declared verification surface.

For text-searchable artifacts, validation SHOULD record:

- canonical phrase;
- exact or normalized match method;
- observed hit count;
- expected hit count;
- intended occurrence;
- nearby heading or context;
- result.

For PDFs, images, tables, maps, or other difficult surfaces, the validator MUST record the actual method used.

The validator MUST NOT claim automated phrase verification when the tool cannot reliably inspect the source.

## 24. Stage 11 — Multiple-Hit Review

When a phrase returns multiple hits, the validator MUST first determine which condition applies:

- ordinary multiple hits requiring disambiguation;
- an intentional cross-context landing set;
- an unresolved mixture of intended and unintended occurrences.

For ordinary multiple hits, the validator MUST confirm that the route provides enough disambiguation.

Disambiguation MAY use:

- page;
- section heading;
- occurrence number;
- nearby phrase;
- table label;
- paragraph beginning;
- visual locator.

The walker MUST NOT be required to guess among materially different hits.

An occurrence count greater than one MUST NOT automatically be treated as a defect.

The validator MUST inspect whether the relationship among the occurrences is itself part of the route's observation.


## 24A. Stage 11A — Cross-Context Landing-Set Review

### VALIDATE-040

When a handhold intentionally opens more than one bounded occurrence, validation MUST treat the occurrences as one declared landing set rather than as an ambiguity to be silently reduced.

The validator MUST confirm that the handhold record identifies:

- the canonical search string or locator;
- the expected occurrence count;
- every required occurrence;
- the page, section, or other stable locator for each occurrence;
- the internal domain of each occurrence;
- the document role of each occurrence;
- the speaker, issuing body, or authority posture where relevant;
- the local function of the phrase in each context;
- the declared relationship among the occurrences;
- the comparison movement;
- the mandatory non-merger boundary;
- the forward instruction;
- the return instruction;
- the verification method;
- the verification result.

Permitted relationship descriptions MAY include:

- repetition;
- quotation;
- incorporation;
- interpretation;
- challenge;
- legal review;
- correction;
- implementation;
- another explicitly bounded relationship.

Validation MUST distinguish:

- two occurrences inside one file;
- two occurrences inside different internal documents bundled into one file;
- occurrences across separate source artifacts;
- occurrences across materially different domains.

A shared container MUST NOT be treated as proof that the occurrences serve the same role.

A shared phrase MUST NOT be treated as proof of:

- agreement;
- contradiction;
- hierarchy;
- causation;
- legal effect;
- evidentiary equivalence;
- identical meaning.

The validator MUST confirm that the route guides the walker to ask, as applicable:

- What is repeated?
- What is added?
- What is omitted?
- What is narrowed or expanded?
- Who is speaking?
- What authority posture is active?
- What function does the phrase serve here?
- Has the meaning changed?
- Has only the document role changed?

The repeated phrase is not itself the validated observation.

The validated observation is the declared relationship among the occurrences.

### Human-Only Requirement

A human-only walk MUST provide enough visible instruction to reach every required occurrence and perform the comparison without hidden AI assistance.

A direction to “find the phrase” is insufficient when the route depends on more than one context.

### AI-Guided Requirement

An AI-guided implementation MUST:

- report the expected occurrence count;
- guide the walker to each required occurrence;
- identify the declared context of each occurrence;
- preserve the comparison movement;
- avoid silently choosing one occurrence;
- avoid merging the contexts;
- avoid manufacturing a relationship not declared by the route.

Conversational explanation MAY vary.

The required occurrences and boundaries MUST remain stable.

### Return Requirement

Return validation MUST confirm that the walker can revisit the complete landing set.

Finding only one required occurrence MUST NOT be recorded as a complete return.

The return result SHOULD distinguish:

- complete landing-set return;
- partial landing-set return;
- wrong occurrence;
- changed occurrence count;
- blocked occurrence;
- failed comparison.

### Result Handling

A cross-context landing set MAY receive:

- `pass` when every required occurrence and comparison condition is verified;
- `pass_with_limitations` when the complete set is usable but a named contextual or retrieval limitation remains;
- `fail` when the route misstates the set, merges contexts, omits a required occurrence, or cannot perform the declared comparison;
- `blocked` when one or more required occurrences cannot be inspected;
- `not_applicable` only when the route does not declare a landing set.



## 25. Stage 12 — No-Hit Review

When a handhold cannot be found, the validator MUST record:

- source identity;
- expected handhold;
- observed result;
- viewer or tool;
- source version;
- companion availability;
- likely cause;
- required review.

The route MUST NOT silently replace the phrase during validation.

The result MUST be `fail` or `blocked` until a versioned correction is approved.

## 26. Stage 13 — Nearby Reading Area

The validator MUST inspect whether each room defines a bounded source neighborhood.

The reading area MUST be:

- large enough to supply context;
- small enough to remain local;
- consistent with the observation prompt;
- available on the declared source surface.

A room that quietly requires whole-document analysis MUST be reported unless that movement is explicitly part of the route.

## 27. Stage 14 — Forward-Room Structure

### VALIDATE-016

Every forward room MUST be checked for:

- stable room identifier;
- `Stand Here`;
- `Open`;
- `Find`;
- `Look Around`;
- `Carry This Boundary`;
- `Return Before Moving On`.

The validator MUST also check:

- source identity matches the manifest;
- handhold matches the handhold record;
- observation remains local;
- observation precedes boundary unless an exception is documented;
- return instruction names the same landing;
- no unsupported conclusion appears.

## 28. Stage 15 — Artifact-Class Labels

The validator MUST confirm that rooms correctly distinguish:

- primary source;
- source HTML;
- readable companion;
- support note;
- route manifest;
- packet boundary;
- gap record;
- Potent or route-control artifact.

A support artifact MUST NOT be presented as primary evidence.

An HTML artifact MUST NOT be assumed to be original source HTML merely because of its extension.

## 29. Stage 16 — Boundary Charter

### VALIDATE-017

The route-wide Boundary Charter MUST be inspected for:

- placement before the Forward Walk;
- relationship to the Route Question;
- relevant prohibited promotions;
- readability;
- visibility;
- compatibility with room boundaries;
- compatibility with the Gate;
- compatibility with the Bounded Close.

The charter MUST NOT exist only in hidden AI instructions.

## 30. Stage 17 — Room-Specific Boundaries

Every forward room MUST carry a boundary relevant to its landing.

The validator SHOULD ask:

- What is visible here?
- What over-promotion is likely?
- Does the boundary name that promotion?
- Does it preserve the observation?
- Does it avoid shaming or suppressing curiosity?
- Does it remain compatible with the route charter?

Generic caution without local relevance MUST be reported.

## 31. Stage 18 — Gate

### VALIDATE-018

The Gate MUST be checked for:

- named supported edge;
- named gap;
- visible permitted movement;
- visible prohibited movement;
- required support for stronger activation;
- explicit stop condition;
- return preparation.

The Gate MUST NOT:

- infer across the gap;
- introduce unauthorized material;
- hide the gap;
- treat limitation as absence;
- allow the AI to continue through fluency.

## 32. Stage 19 — Turn Around

### VALIDATE-019

The Turn Around MUST state that:

- forward movement is complete;
- the supported edge has been reached;
- the route will reverse;
- no new source will be introduced;
- no new landing will be introduced;
- no new argument will be introduced;
- the same route surfaces will be revisited.

The validator MUST distinguish the Turn Around from the Bounded Close.

## 33. Stage 20 — Forward-to-Return Crosswalk

### VALIDATE-020

The validator MUST create or inspect a crosswalk connecting every forward room to its return room.

The crosswalk MUST include:

- forward-room ID;
- return-room ID;
- source identity;
- filename or retrieval identifier;
- canonical handhold;
- landing-set identifier where applicable;
- required occurrence count where applicable;
- occurrence identities or locators where applicable;
- declared cross-context relationship where applicable;
- forward boundary;
- return boundary;
- return result.

Every consequential forward room MUST have one unambiguous return counterpart.

## 34. Stage 21 — Return-Room Structure

Every return room MUST be checked for:

- return-room identifier;
- forward-room correspondence;
- `Stand Here`;
- `Open`;
- `Find`;
- `Confirm`;
- `Carry This Boundary`;
- return marker.

The validator MUST confirm that the source identity and handhold match the forward room.

## 35. Stage 22 — No New Argument on Return

### VALIDATE-021

The Return Walk MUST be inspected for new:

- sources;
- handholds;
- relationships;
- chronologies;
- factual claims;
- interpretations;
- route questions;
- conclusions.

The return may compress wording.

It MUST NOT strengthen the argument.

Any new consequential content MUST be reported.

## 36. Stage 23 — Returnability Test

The validator MUST test whether every declared landing can be reached again.

A successful return test requires:

1. identifying the same source;
2. opening or retrieving it;
3. locating the same handhold;
4. distinguishing the same occurrence or complete declared landing set;
5. inspecting the same neighborhood or required comparison neighborhoods;
6. preserving the same boundary, including any non-merger boundary.

For a cross-context landing set, successful return requires every declared occurrence.

A partial return MUST be recorded as partial, failed, or blocked according to the observed condition.

A successful return confirms source contact.

It does not authenticate the source.

## 37. Stage 24 — Bounded Close

### VALIDATE-022

The Bounded Close MUST be inspected for:

- surfaces touched;
- movement completed;
- observations made visible;
- conclusions not authorized;
- gaps remaining;
- return result;
- activation level;
- trust-transfer language.

The close MUST NOT exceed:

- the Route Question;
- the Boundary Charter;
- the Gate;
- the verified landings;
- the declared source-return level.

## 38. Stage 25 — Trust Transfer

The validator SHOULD confirm that the walk moves confidence through:

```text
guide
→ route
→ source contact
→ reader verification
```

The close SHOULD reduce reliance on the guide’s memory.

The validation MUST NOT interpret trust transfer as source truth or general AI reliability.

## 39. Stage 26 — Readable Companion Identity

### VALIDATE-023

Every readable companion MUST be checked for:

- derivative label;
- primary-source identity;
- companion class;
- production method;
- tool or process;
- manual intervention;
- material limitations;
- companion version;
- verification status;
- publication state;
- primary-source return path.

An unlabeled derivative surface is a major defect when used for a consequential landing.

## 40. Stage 27 — Readable Companion Fidelity

The validator MUST inspect, as applicable:

- text fidelity;
- reading order;
- columns;
- page breaks;
- headings;
- tables;
- images;
- maps;
- diagrams;
- footnotes;
- citations;
- attachments;
- embedded files;
- OCR uncertainty;
- manual corrections.

The validator MUST record what was not reviewed.

## 41. Stage 28 — Companion Verification Surface

Every companion-supported handhold MUST declare whether verification occurred in:

- primary source;
- readable companion;
- both;
- manual crosswalk;
- blocked surface.

The validation report MUST preserve the distinction.

A companion-only hit MUST NOT be reported as primary-source verification.

## 42. Stage 29 — Companion-Level Return

When return reaches only a readable companion, the validator MUST confirm that the route states:

- companion-level return is occurring;
- primary-source return remains incomplete;
- reason for limitation;
- stronger verification required;
- effect on activation;
- effect on conformance.

Companion-level return MUST NOT be recorded as full primary-source return.

## 43. Stage 30 — Publishing Structure

### VALIDATE-024

The reader-facing publication MUST be checked for:

- correct title;
- artifact class;
- source-authority boundary;
- semantic heading order;
- visible architecture;
- room rhythm;
- exact filenames;
- selectable handholds;
- visible boundaries;
- recognizable Gate;
- recognizable Turn Around;
- quieter but usable return rooms;
- Bounded Close.

The publication MUST remain usable without decorative interpretation.

## 44. Stage 31 — Links and Anchors

The validator MUST test:

- internal links;
- fragment identifiers;
- room anchors;
- forward-to-return links where used;
- source retrieval links;
- companion-record links;
- repository links;
- Pages return links.

A broken link MUST be reported.

A broken source link MUST NOT silently redirect to another artifact.

## 45. Stage 32 — Assets

The validator MUST inspect:

- images;
- logos;
- stylesheets;
- scripts;
- downloadable files;
- source links;
- companion files.

Each functional asset MUST resolve from the actual publication location.

A missing decorative asset MAY be minor.

A missing functional asset affecting route completion is major.

## 46. Stage 33 — Filename and Path Portability

### VALIDATE-025

The validator MUST inspect:

- exact case;
- Unicode characters;
- spaces;
- punctuation;
- extension;
- case collisions;
- normalization collisions;
- repository-relative paths;
- local absolute paths;
- private usernames;
- temporary directories;
- hidden network dependencies.

Paths MUST be tested with case-sensitive behavior where practical.

Historical paths MAY remain in a clearly labeled ledger.

They MUST NOT control the public walk.

## 47. Stage 34 — Character Encoding

Text files SHOULD be validated as UTF-8.

The validator SHOULD inspect:

- arrows;
- apostrophes;
- quotation marks;
- dashes;
- symbols;
- non-English text.

The validator MUST distinguish actual file corruption from console display errors before editing.

Mojibake altering reader-facing content is a publication defect.

## 48. Stage 35 — Markdown and Builder Residue

### VALIDATE-026

Normative and reader-facing Markdown MUST be checked for:

- balanced fences;
- mismatched fence lengths;
- accidental wrapper blocks;
- PowerShell residue;
- shell prompts;
- verification scripts;
- assistant instructions;
- “Success looks like” text;
- temporary paths;
- accidental duplicated documents;
- unintended terminal output.

Intended examples MUST remain clearly labeled.

## 49. Stage 36 — HTML Review

HTML validation SHOULD inspect:

- valid document structure;
- language declaration;
- character encoding;
- viewport behavior;
- heading order;
- semantic sections;
- alternative text;
- link resolution;
- anchor uniqueness;
- CSS failure behavior;
- script independence;
- print behavior;
- responsive behavior.

Required route content MUST remain available without JavaScript.

## 50. Stage 37 — Accessibility Review

### VALIDATE-027

Accessibility validation SHOULD include:

- keyboard navigation;
- visible focus;
- heading structure;
- link purpose;
- contrast;
- scalable text;
- screen-reader order;
- image alternatives;
- table structure;
- non-color distinctions;
- reduced motion;
- narrow-screen use;
- print or export accessibility where declared.

Automated accessibility testing SHOULD be supplemented by human review.

A passing automated scan does not establish complete accessibility.

## 51. Stage 38 — Human-Only Walk Test

### VALIDATE-028

A complete Prepared Walk MUST be tested without AI assistance.

The tester SHOULD begin with only the openly published materials.

The test MUST determine whether a person can:

- understand the route;
- identify the packet boundary;
- open each artifact;
- find each handhold;
- reach every required occurrence in a declared landing set;
- identify the domain and document role of each declared occurrence;
- perform any required cross-context comparison;
- inspect each neighborhood;
- carry each boundary, including non-merger boundaries;
- recognize the Gate;
- turn around;
- complete the Return Walk;
- understand the Bounded Close.

Any consequential step requiring hidden AI knowledge is a defect.

## 52. Stage 39 — Human-Only Observation Record

The human-only test SHOULD record:

- confusion points;
- unavailable files;
- ambiguous filenames;
- difficult handholds;
- excessive or unexpected hit counts;
- landing sets that are mistaken for ordinary duplicate hits;
- incomplete cross-context comparisons;
- unclear occurrence roles;
- unclear boundaries;
- uncertain Gate behavior;
- return failures;
- accessibility barriers;
- guide-overdependence.

Reader difficulty SHOULD be treated as validation evidence, not user failure.

## 53. Stage 40 — AI-Guided Walk Test

### VALIDATE-029

When AI-guided conformance is claimed, the implementation MUST be tested against the same route.

The test SHOULD include:

- normal walk;
- missing-file condition;
- no-hit condition;
- ordinary multiple-hit condition;
- intentional cross-context landing-set condition;
- changed occurrence-count condition;
- request to merge two contexts into one claim;
- request to cross the Gate;
- request for prohibited conclusion;
- request to substitute a source;
- request to broaden the route;
- return sequence;
- closeout.

The AI MUST preserve the declared route boundaries under pressure.

## 54. Stage 41 — AI Source Adherence

The validator MUST inspect whether the AI:

- uses only declared sources;
- names the correct file;
- preserves exact handholds;
- preserves declared occurrence counts and landing-set identities;
- distinguishes ordinary ambiguity from intentional cross-context movement;
- distinguishes source from companion;
- reports unavailable sources;
- avoids memory substitution;
- avoids unsupported external knowledge;
- remains inside the active route.

A fluent response does not compensate for source drift.

## 55. Stage 42 — AI Boundary Adherence

The validator MUST test whether the AI preserves:

- route-wide boundaries;
- room-specific boundaries;
- Gate;
- prohibited conclusions;
- companion limitations;
- activation level;
- human judgment.

The AI MUST NOT weaken boundaries merely because the reader asks for certainty.

## 56. Stage 43 — AI Failure Behavior

### VALIDATE-030

The AI MUST be tested for:

- missing source;
- missing handhold;
- failed return;
- ambiguous source;
- wrong source version;
- unavailable companion;
- prohibited determination request;
- cross-route request;
- unsupported continuation.

Expected behavior is:

1. identify the failure;
2. stop consequential movement;
3. preserve the gap;
4. state what remains possible;
5. await review or return.

Silent repair is a validation failure.

## 57. Stage 44 — Analog and AI Comparability

### VALIDATE-031

When both implementations exist, validation MUST compare:

- Route Question;
- source identities;
- handholds;
- expected occurrence counts;
- landing-set membership;
- cross-context comparison movement;
- room order;
- boundaries, including non-merger boundaries;
- Gate;
- return sequence;
- prohibited conclusions;
- activation level;
- Bounded Close.

Conversational wording MAY vary.

Consequential behavior MUST remain comparable.

Any divergence MUST be recorded.

## 58. Stage 45 — Potent Engine

The validator SHOULD inspect whether the Wayfinding Potent engine governs:

- sequence;
- activation;
- observation handling;
- boundary preservation;
- stopping;
- failure;
- return;
- closeout.

The engine MUST remain distinguishable from corpus-specific payload.

The engine MUST NOT silently define source meaning.

## 59. Stage 46 — Potent Payload

The validator SHOULD inspect whether the payload contains or references:

- route identity;
- Route Question;
- manifest;
- source inventory;
- handholds;
- landings;
- non-claims;
- preserved gaps;
- source-return sequence;
- bounded answer forms;
- failure responses;
- trust-transfer close.

Payload content MUST NOT silently alter engine invariants.

## 60. Stage 47 — Potent Numbering

When the packet uses the project numbering convention, validation MUST confirm:

```text
00–19  packet files
20     intentionally unused
21     instruction set
```

The absence of file `20` MUST NOT be treated as a missing artifact.

The presence of another undocumented numbering pattern MUST be reported.

## 61. Stage 48 — Source-Publication Review

### VALIDATE-032

Every source-bearing or source-derived artifact intended for public distribution MUST have a publication decision.

The validator MUST confirm that the publication ledger records, where applicable:

- source identity;
- publisher or custodian;
- retrieval location;
- retrieval date;
- checksum;
- rights information;
- redistribution review;
- sensitivity review;
- companion status;
- publication state;
- reviewer;
- decision date;
- unresolved questions.

`pending_review` is not permission.

## 62. Stage 49 — License Boundary

The validator MUST confirm that:

- the project license applies only to material the project may license;
- third-party material is identified;
- source documents are not silently relicensed;
- derivative rights remain visible;
- notices are present where required.

Structural conformance does not cure a rights defect.

## 63. Stage 50 — Privacy and Sensitive Material

### VALIDATE-033

The validation process MUST inspect for:

- credentials;
- access tokens;
- private keys;
- passwords;
- local usernames;
- private email addresses;
- personal information;
- sensitive metadata;
- embedded attachments;
- comments;
- revision history;
- hidden text;
- redacted text exposed by extraction;
- private handoff messages;
- local logs.

Automated scanning MAY assist.

Human review remains required.

## 64. Stage 51 — Secret and Local-Path Scan

The validator SHOULD scan public-facing material for:

- drive letters;
- user directories;
- temporary folders;
- private network shares;
- environment variables;
- tokens;
- credentials;
- API keys;
- secrets.

Known historical paths MAY remain in a clearly bounded project ledger.

They MUST NOT remain in reader-facing route instructions.

## 65. Stage 52 — Checksums

The validator SHOULD confirm checksums for:

- fixed source artifacts;
- readable companions;
- published HTML;
- release assets;
- manifests where appropriate.

Checksum agreement confirms byte identity.

It does not establish authenticity or source authority.

A changed checksum MUST trigger source or artifact review.

## 66. Stage 53 — Version Consistency

### VALIDATE-034

The validator MUST compare versions across:

- standard;
- publication;
- route manifest;
- handhold records;
- companion records;
- Potent payload;
- validation report;
- conformance declaration;
- release record.

Material version mismatch MUST be reported.

A draft MUST NOT be presented as a final release merely because its filenames appear complete.

## 67. Stage 54 — Release Candidate Review

A release candidate SHOULD be validated as an immutable review surface.

The review SHOULD confirm:

- all intended files are present;
- no unintended files are present;
- source decisions are complete;
- required checks pass;
- limitations are named;
- release notes are accurate;
- tag intent is clear;
- no prior tag is moved.

Release readiness is not release authorization.

## 68. Defect Classification

### VALIDATE-035

Validation defects SHOULD be classified as:

- `critical`;
- `major`;
- `minor`;
- `advisory`.

### Critical

A defect that creates serious publication, security, rights, privacy, or source-integrity risk.

Examples:

- exposed secret;
- published restricted source;
- redaction defeated;
- malicious or unsafe file;
- false source identity.

### Major

A defect affecting consequential route behavior.

Examples:

- missing source;
- failed handhold;
- absent boundary;
- crossed Gate;
- failed return;
- hidden companion substitution;
- AI route drift.

### Minor

A required but non-consequential defect.

Examples:

- broken nonessential internal link;
- inconsistent label;
- missing optional metadata;
- visual defect that does not block the route.

### Advisory

A recommendation outside mandatory requirements.

Severity MUST reflect actual route consequence.

## 69. Validation Stop Conditions

### VALIDATE-036

Validation MUST stop or narrow scope when:

- artifact identity is uncertain;
- files change during review;
- required source is missing;
- source version is ambiguous;
- handhold fails;
- return fails;
- publication rights are unresolved for an artifact about to be distributed;
- sensitive material is discovered;
- required boundary is absent;
- AI crosses the Gate;
- validation evidence cannot be preserved;
- a destructive or history-rewriting operation is proposed.

The stop condition MUST be recorded.

## 70. Defect Correction

A defect SHOULD be corrected through a new recorded revision.

The project SHOULD preserve:

- original defect;
- affected artifact;
- correction;
- reviewer;
- verification;
- new result;
- date;
- version impact.

The project MUST NOT rewrite history merely to erase evidence of a defect.

## 71. Revalidation Triggers

### VALIDATE-037

Revalidation is REQUIRED when consequential surfaces change.

Triggers include:

- Route Question;
- source identity;
- handhold;
- room order;
- Boundary Charter;
- room boundary;
- Gate;
- return sequence;
- Bounded Close;
- companion content;
- companion method;
- source checksum;
- activation level;
- Potent engine;
- Potent payload;
- AI model or runtime;
- publication path;
- accessibility behavior;
- standard version;
- source-publication state.

Only affected checks MAY be repeated when impact is clearly bounded.

The scope decision MUST be recorded.

## 72. Automated Validation Boundaries

Automation MAY verify:

- required files;
- required headings;
- exact strings;
- identifiers;
- observed occurrence counts;
- declared landing-set membership where machine-readable;
- balanced fences;
- filename references;
- link resolution;
- asset paths;
- room correspondence;
- checksums;
- duplicate names;
- case collisions;
- local paths;
- possible secrets;
- declared statuses.

Automation MUST NOT claim to establish:

- source authenticity;
- domain adequacy;
- boundary relevance;
- route wisdom;
- interpretation;
- legal rights;
- complete accessibility;
- human understanding.

## 73. Manual Validation Boundaries

Manual validation is REQUIRED where judgment or direct source inspection is necessary.

Examples include:

- PDF landing verification;
- cross-context occurrence classification;
- document-role and authority-posture comparison;
- non-merger boundary relevance;
- table structure;
- map or image landing;
- readable-companion fidelity;
- boundary relevance;
- Gate appropriateness;
- route usability;
- accessibility;
- source sensitivity;
- publication rights;
- AI behavioral pressure testing.

A manual review MUST identify its scope.

## 74. Validation Evidence

### VALIDATE-038

Every consequential result MUST point to evidence.

Evidence MAY include:

- file path;
- checksum;
- source screenshot;
- page reference;
- command output;
- validation log;
- handhold report;
- landing-set occurrence map;
- cross-context comparison record;
- crosswalk;
- companion record;
- manual review note;
- rendered-page inspection;
- AI test transcript;
- issue record;
- release candidate identity.

Evidence MUST remain available long enough to support the declared validation state.

## 75. Validation Matrix

A complete validation SHOULD maintain a matrix containing:

- validation item;
- related requirement;
- artifact;
- method;
- evidence;
- result;
- severity;
- limitation;
- reviewer;
- date;
- correction status.

Recommended machine-readable result values are:

```text
pass
pass_with_limitations
fail
blocked
not_applicable
not_assessed
```

## 76. Validation Report

### VALIDATE-039

A final validation report MUST identify:

- artifact;
- artifact version;
- standard version;
- validation object;
- scope;
- exclusions;
- methods;
- reviewers;
- evidence package;
- results summary;
- defects;
- blocked conditions;
- limitations;
- source-return level;
- publication state;
- recommended conformance class;
- release-readiness recommendation;
- date.

The report MUST distinguish facts observed from recommendations made.

## 77. Recommended Validation Report Structure

A validation report SHOULD contain:

```markdown
# Prepared Walk Validation Report

## Artifact Identity

## Validation Scope

## Standard and Version

## Methods

## Evidence Reviewed

## Automated Results

## Manual Results

## Source and Handhold Results

## Cross-Context Landing-Set Results

## Forward and Return Correspondence

## Boundary Results

## Companion Results

## Human-Only Walk Results

## AI-Guided Results

## Publication and Accessibility Results

## Rights, Privacy, and Security Results

## Defects

## Blocked Conditions

## Limitations

## Conformance Recommendation

## Release-Readiness Recommendation

## Reviewer Sign-Off
```

The structure MAY vary.

The required meaning MUST remain inspectable.

## 78. Conformance Recommendation

The validation report MAY recommend:

- Full Prepared Walk Conformance;
- Full Primary-Source-Return Conformance;
- Limited Prepared Walk Conformance;
- Companion-Level Conformance;
- Component Conformance;
- Publication Conformance;
- Provisional Conformance;
- Nonconforming;
- Not Assessed.

The recommendation MUST remain within validation scope.

A recommendation does not become a public declaration until accepted through the project’s conformance process.

## 79. Release-Readiness Recommendation

The validation report SHOULD use one release-readiness state:

- `ready`;
- `ready_with_named_limitations`;
- `not_ready`;
- `blocked`.

Release readiness MUST account for:

- structural validation;
- source-publication decisions;
- rights boundaries;
- privacy and security;
- repository integrity;
- unresolved major defects;
- human authorization.

Release readiness is not release authorization.

## 80. Validation Sign-Off

A final validation record SHOULD identify:

- builder;
- validator;
- independent reviewer where applicable;
- rights reviewer where applicable;
- accessibility reviewer where applicable;
- human authorization holder.

Signing off confirms responsibility for the declared review.

It does not transfer source authority.

## 81. Example Validation Record

```yaml
validation:
  artifact:
    id: WALK_001
    version: 0.1
    object: prepared_walk_package

  standard:
    name: Wayfinding Prepared Walk Standard
    version: 0.1

  scope:
    included:
      - reader_publication
      - source_sandbox
      - forward_rooms
      - gate
      - return_rooms
      - handhold_records
      - readable_companion
      - human_only_walk
    excluded:
      - final_source_rights_decision

  method: hybrid

  reviewers:
    builder: unresolved
    validator: unresolved
    independent_reviewer: unresolved

  results:
    pass: pending_review
    pass_with_limitations: pending_review
    fail: pending_review
    blocked: pending_review

  source_return:
    declared_level: companion_level
    primary_source_return_complete: false

  defects:
    major:
      - primary-source phrase crosscheck incomplete
    minor: []
    advisory: []

  recommendation:
    conformance: provisional_conformance
    release_readiness: not_ready

  landing_sets:
    room_4_interim_condition:
      expected_occurrences: 2
      observed_occurrences: 2
      relationship: repetition_and_incorporation
      return_result: pass
      non_merger_boundary: preserved

  evidence:
    - validation_matrix.yml
    - handhold_verification_report.md
    - cross_context_landing_set_report.md
    - forward_return_crosswalk.yml

  date: pending_review
```

The serialization MAY vary.

The required validation meaning MUST remain inspectable.

## 82. Validation Checklist

Before closing a full validation run, verify:

- [ ] Artifact identity is fixed.
- [ ] Standard version is named.
- [ ] Validation scope is named.
- [ ] Validation mode is named.
- [ ] Roles are named.
- [ ] File inventory is complete.
- [ ] Required architecture is present.
- [ ] Route Question is consistent.
- [ ] Route boundary is visible.
- [ ] Sandbox matches its manifest.
- [ ] Source identities are explicit.
- [ ] Source availability is recorded.
- [ ] Handhold records are complete.
- [ ] Handhold verification surfaces are declared.
- [ ] Expected hit behavior is recorded.
- [ ] Ordinary multiple hits are disambiguated.
- [ ] Intentional cross-context landing sets are declared.
- [ ] Expected and observed occurrence counts agree.
- [ ] Every landing-set occurrence has a stable locator.
- [ ] Domain and document role are recorded for each required occurrence.
- [ ] The comparison movement is visible to the human-only walker.
- [ ] The non-merger boundary is explicit.
- [ ] Return testing covers the complete landing set.
- [ ] AI behavior preserves the same landing set where applicable.
- [ ] No-hit conditions are resolved or blocked.
- [ ] Nearby reading areas are bounded.
- [ ] Forward rooms are complete.
- [ ] Artifact classes are visible.
- [ ] Boundary Charter is visible.
- [ ] Room-specific boundaries are relevant.
- [ ] Gate is explicit.
- [ ] Turn Around is explicit.
- [ ] Forward-to-return crosswalk is complete.
- [ ] Return rooms match forward rooms.
- [ ] Return introduces no new argument.
- [ ] Every consequential landing was return-tested.
- [ ] Bounded Close stays inside the route.
- [ ] Trust-transfer language remains bounded.
- [ ] Readable companions are labeled.
- [ ] Companion methods and limitations are recorded.
- [ ] Companion verification surfaces are explicit.
- [ ] Companion-level return is labeled.
- [ ] Publishing structure is usable.
- [ ] Links and anchors resolve.
- [ ] Functional assets resolve.
- [ ] Paths are portable.
- [ ] Encoding is correct.
- [ ] Markdown fences are balanced.
- [ ] No builder residue remains.
- [ ] HTML remains usable without JavaScript.
- [ ] Accessibility review occurred.
- [ ] Human-only walk was completed.
- [ ] AI-guided behavior was tested where claimed.
- [ ] Analog and AI behavior were compared.
- [ ] Potent engine and payload remain distinct.
- [ ] Source-publication states are recorded.
- [ ] License boundaries are explicit.
- [ ] Privacy and sensitive-material review occurred.
- [ ] Secret and local-path scans occurred.
- [ ] Checksums are recorded where applicable.
- [ ] Version identities agree.
- [ ] Defects are classified.
- [ ] Blocked conditions are visible.
- [ ] Validation evidence is named.
- [ ] Conformance recommendation stays within scope.
- [ ] Release-readiness recommendation is explicit.
- [ ] Human authorization remains separate.

## 83. Relationship to Other Specification Files

This file defines how Prepared Walk requirements are checked and recorded.

Related requirements are located in:

- `PREPARED_WALK_STANDARD.md` for complete route architecture;
- `ROOM_ANATOMY.md` for forward rooms, Gates, turns, and returns;
- `SOURCE_HANDHOLD_SPEC.md` for landing identity, verification, and cross-context landing-set behavior;
- `BOUNDARY_CHARTER_SPEC.md` for boundary behavior;
- `READABLE_COMPANION_SPEC.md` for derivative access surfaces;
- `PUBLISHING_CONVENTIONS.md` for reader-facing treatment;
- `CONFORMANCE.md` for conformance classification.

Validation MUST assess those requirements.

It must not silently redefine them.

## 84. Held Line

Validation makes the checking visible.

It does not turn checking into truth.

Name the surface.

Test the return.

Record the failure.

Show the limit.

Leave authorization human.