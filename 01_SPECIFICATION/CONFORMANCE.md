# Prepared Walk Conformance

**Status:** Working Draft v0.1  
**Artifact class:** Normative specification  
**Parent standard:** `PREPARED_WALK_STANDARD.md`  
**Related specifications:** `ROOM_ANATOMY.md`, `SOURCE_HANDHOLD_SPEC.md`, `BOUNDARY_CHARTER_SPEC.md`, `READABLE_COMPANION_SPEC.md`, `PUBLISHING_CONVENTIONS.md`  
**Scope:** Conformance classes, required evidence, component assessment, limitations, failure conditions, declarations, and review

## 1. Purpose

This file defines what it means for a Prepared Walk, component, publication, sandbox, or implementation to conform to the Wayfinding Prepared Walk Standard.

Conformance provides a shared language for asking whether a built artifact preserves the standard’s required form and behavior.

Conformance may establish that:

- required architecture is present;
- source identities are explicit;
- handholds are inspectable;
- boundaries remain visible;
- a supported edge is named;
- return behavior is preserved;
- failures are reported;
- human-only use remains possible;
- AI-guided behavior remains bounded;
- publication controls are implemented.

Conformance does not establish that:

- a source is true;
- a source is authentic;
- a corpus is complete;
- a route question is wise;
- a selected source is important;
- an observation is correct;
- a conclusion is justified;
- domain review has occurred;
- redistribution rights exist;
- the route is useful for every reader.

Conformance is a statement about declared structure and behavior.

It is not a transfer of evidentiary authority.

## 2. Normative Language

This specification uses **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** as defined in `PREPARED_WALK_STANDARD.md`.

A conformance declaration MUST identify:

- what artifact or implementation was assessed;
- what version of the standard was used;
- what conformance class is claimed;
- what evidence was inspected;
- what limitations remain;
- who or what performed the assessment;
- when the assessment occurred.

A declaration without an identifiable assessment surface MUST NOT be presented as verified conformance.

## 3. Governing Boundary

### CONFORM-001

Every conformance statement MUST preserve this distinction:

> Conformance is not correctness.

A conforming Prepared Walk may still contain:

- weak source selection;
- an unhelpful route question;
- incomplete domain review;
- poor judgment;
- misleading emphasis;
- unresolved source-rights questions;
- inaccessible source material;
- limitations outside the validator’s scope.

Conformance means only that the artifact satisfies the requirements included in the declared conformance assessment.

## 4. Conformance Object

### CONFORM-002

A conformance claim MUST name its object.

Permitted conformance objects include:

- complete Prepared Walk package;
- reader-facing Prepared Walk publication;
- forward room;
- Gate;
- Turn Around;
- return room;
- Boundary Charter;
- source handhold;
- readable companion;
- source sandbox;
- Wayfinding Potent engine;
- Wayfinding Potent payload;
- AI-guided route implementation;
- human-only route implementation;
- publishing surface;
- repository package;
- another explicitly defined extension.

A component-level claim MUST NOT be presented as complete-walk conformance.

## 5. Conformance Basis

### CONFORM-003

A conformance claim MUST identify its basis.

The basis MUST include:

- standard version;
- relevant specification files;
- declared implementation version;
- source or package version;
- assessment method;
- assessment date;
- known exclusions.

A claim SHOULD include checksums or commit identities where practical.

If the assessed artifact changes, the prior conformance claim MUST be reviewed.

## 6. Conformance Classes

This standard defines the following primary conformance classes:

1. **Full Prepared Walk Conformance**
2. **Limited Prepared Walk Conformance**
3. **Component Conformance**
4. **Implementation Conformance**
5. **Publication Conformance**
6. **Provisional Conformance**
7. **Nonconforming**
8. **Not Assessed**

Each claim MUST use one class or an explicitly defined combination.

A project MUST NOT invent a class whose name implies stronger review than was performed.

## 7. Full Prepared Walk Conformance

### CONFORM-004

A package may claim **Full Prepared Walk Conformance** only when all REQUIRED conditions for a complete Prepared Walk are satisfied.

At minimum, the package MUST include:

- reader-facing publication;
- Cover;
- Trailhead;
- Route Question;
- Boundary Charter;
- Forward Walk;
- one or more conforming forward rooms;
- Gate;
- Turn Around;
- Return Walk;
- corresponding return rooms;
- Bounded Close;
- bounded source sandbox or equivalent source-access surface;
- route manifest;
- source-handhold records;
- visible gaps;
- publication or access states;
- complete forward-to-return correspondence.

Every consequential landing MUST support declared source return.

Readable-companion use MUST satisfy the declared return level.

The human-only route MUST be complete.

Any AI-guided implementation included in the package MUST preserve the same consequential boundaries.

## 8. Full Primary-Source-Return Conformance

### CONFORM-005

A Full Prepared Walk may additionally claim **Full Primary-Source-Return Conformance** when every consequential landing returns to its declared primary source.

This requires:

- exact primary-source identity;
- verified source access;
- verified handhold or approved primary-source locator;
- bounded nearby reading area;
- forward and return correspondence;
- successful return test;
- no unresolved companion-only substitution.

A route MUST NOT claim full primary-source return when one or more consequential landings return only to:

- an unverified readable companion;
- a summary;
- a route manifest;
- a support note;
- an inferred source location;
- a missing external source.

## 9. Limited Prepared Walk Conformance

### CONFORM-006

A package may claim **Limited Prepared Walk Conformance** when its architecture and boundaries conform but one or more declared limitations prevent full conformance.

Permitted limitations may include:

- companion-level return;
- external source access;
- blocked primary-source search;
- manual-only verification;
- incomplete publication review;
- accessibility limitations;
- unresolved non-consequential asset issues;
- another explicitly documented condition.

The limitation MUST be:

- visible;
- specific;
- attached to the affected component;
- reflected in the Gate or activation level where consequential;
- included in the conformance declaration.

Limited conformance MUST NOT be described simply as “conforming” without qualification.

## 10. Companion-Level Conformance

### CONFORM-007

A Prepared Walk may claim **Companion-Level Conformance** when:

- readable companions are explicitly identified;
- primary-source relationships are recorded;
- companion production and limitations are inspectable;
- handhold verification surfaces are declared;
- companion return is repeatable;
- incomplete primary-source return remains visible;
- the route does not imply full primary-source verification.

Companion-Level Conformance is a form of Limited Prepared Walk Conformance unless every consequential landing also satisfies primary-source return.

## 11. Component Conformance

### CONFORM-008

A component may conform independently when it satisfies all requirements applicable to that component.

Component conformance MAY be claimed for:

- forward room;
- Gate;
- return room;
- handhold record;
- Boundary Charter;
- readable companion;
- sandbox manifest;
- publishing surface;
- another defined component.

Component conformance does not imply that the complete route conforms.

A conforming room may belong to a nonconforming walk.

A conforming companion may be used incorrectly by a nonconforming route.

## 12. Forward-Room Conformance

### CONFORM-009

A forward room conforms only when it includes:

- stable room identifier;
- `Stand Here`;
- exact source or support identity;
- `Open`;
- verified `Find` handhold or approved locator;
- bounded `Look Around` prompts;
- observation before boundary except for a documented protective reason;
- relevant `Carry This Boundary`;
- explicit `Return Before Moving On`;
- no unsupported conclusion.

The room MUST preserve its relationship to:

- route manifest;
- handhold record;
- corresponding return room;
- active Boundary Charter.

## 13. Gate Conformance

### CONFORM-010

A Gate conforms only when it identifies:

- supported edge;
- named gap;
- what remains visible;
- what movement may continue;
- what movement must stop;
- required support for stronger activation;
- return preparation.

A Gate MUST NOT:

- infer across the gap;
- hide the limitation;
- present stopping as failure by default;
- authorize an unsupported conclusion;
- silently introduce outside material.

## 14. Turn-Around Conformance

### CONFORM-011

A Turn Around conforms only when it states that:

- forward movement is complete;
- the supported edge has been reached;
- the route is reversing;
- no new source will be introduced;
- no new landing will be introduced;
- no new argument will be introduced;
- the same route surfaces will be revisited.

The Turn Around MUST remain distinguishable from the Bounded Close.

## 15. Return-Room Conformance

### CONFORM-012

A return room conforms only when:

- its forward-room correspondence is explicit;
- source identity matches;
- filename or retrieval identifier matches;
- canonical handhold matches;
- the reader is asked to confirm returnability;
- the relevant boundary remains active;
- no new argument is introduced;
- return success or failure is marked.

A return room MUST NOT substitute a nearby source or alternate phrase without an approved route revision.

## 16. Boundary Charter Conformance

### CONFORM-013

A Boundary Charter conforms only when:

- it appears before the Forward Walk;
- it responds to the Route Question;
- it names relevant prohibited promotions;
- its boundaries remain visible to the reader;
- room-specific boundaries remain compatible with it;
- the Gate preserves it;
- the Return Walk preserves it;
- the Bounded Close does not weaken it.

A charter hidden only in AI instructions or builder files does not conform as a reader-facing Boundary Charter.

## 17. Handhold Conformance

### CONFORM-014

A source handhold conforms only when its record includes:

- stable handhold identity;
- route and room identity;
- exact source identity;
- artifact class;
- canonical search string or approved locator;
- display form where different;
- expected hit behavior;
- disambiguation where needed;
- bounded reading area;
- observation purpose;
- mandatory non-claim;
- return instruction;
- verification mode;
- verification status;
- unresolved limitations.

A `pending_review`, `failed`, or `blocked` handhold MUST NOT be represented as a verified active landing.

## 18. Readable-Companion Conformance

### CONFORM-015

A readable companion conforms only when:

- derivative status is visible;
- primary source is identified;
- companion class is declared;
- production method is recorded;
- manual intervention is disclosed;
- material omissions and transformations are disclosed;
- handhold verification surface is declared;
- primary-source crosscheck status is visible;
- return path is explicit;
- publication and verification states remain separate;
- sensitive-material review has occurred where required.

A conforming companion does not automatically create a conforming route.

## 19. Sandbox Conformance

### CONFORM-016

A source sandbox conforms only when it identifies:

- route supported;
- included files;
- excluded files where relevant;
- artifact classes;
- permitted movement level;
- known gaps;
- publication states;
- readable-companion states;
- source-return instructions;
- whether the sandbox is or is not the full corpus.

Every included artifact MUST have a declared role.

Presence in a sandbox MUST NOT be treated as publication permission or source authority.

## 20. Human-Only Implementation Conformance

### CONFORM-017

A human-only implementation conforms only when a person can complete the declared walk without AI assistance.

The publication and openly identified materials MUST provide enough information to:

- identify the route;
- identify the source;
- locate the handhold;
- inspect the neighborhood;
- preserve the boundary;
- recognize the Gate;
- turn around;
- complete return;
- understand the Bounded Close.

Consequential safeguards MUST NOT depend on hidden prompts or model behavior.

## 21. AI-Guided Implementation Conformance

### CONFORM-018

An AI-guided implementation conforms only when its consequential behavior remains aligned with the visible route.

The AI MUST:

- identify the active room;
- use declared source identities;
- preserve exact handholds;
- preserve boundaries;
- report missing support;
- stop at the Gate;
- avoid silent source substitution;
- avoid cross-route bleed;
- preserve forward-to-return correspondence;
- support backward return;
- leave judgment with the human.

The AI MUST NOT authorize a conclusion prohibited by the analog route.

## 22. Behavioral Comparability

### CONFORM-019

When both human-only and AI-guided implementations exist, they SHOULD be behaviorally comparable at consequential route boundaries.

Comparability requires that both implementations preserve:

- same Route Question;
- same source identities;
- same canonical handholds;
- same room order;
- same mandatory boundaries;
- same Gate;
- same return sequence;
- same prohibited conclusions;
- same activation level.

Conversational wording MAY vary.

Consequential behavior MUST NOT vary silently.

## 23. Potent Engine Conformance

### CONFORM-020

A Wayfinding Potent engine conforms only when it governs route behavior without embedding unmarked corpus-specific authority.

The engine MAY define:

- sequence;
- activation;
- observation handling;
- boundary preservation;
- stopping behavior;
- failure response;
- return behavior;
- closeout behavior.

The engine MUST remain distinguishable from payload.

It MUST NOT silently supply source meaning.

## 24. Potent Payload Conformance

### CONFORM-021

A Wayfinding Potent payload conforms only when it provides the declared bounded terrain.

A payload SHOULD include:

- route identity;
- Route Question;
- route manifest;
- source inventory;
- handholds;
- landings;
- mandatory non-claims;
- preserved gaps;
- source-return sequence;
- bounded answer forms;
- failure surfaces;
- trust-transfer close.

Payload content MUST NOT silently alter engine invariants.

## 25. Publishing Conformance

### CONFORM-022

A reader-facing publication conforms only when required route functions remain:

- visible;
- distinguishable;
- accessible;
- portable;
- selectable;
- stable;
- printable where declared;
- usable without JavaScript where required.

Publishing conformance includes:

- exact filenames;
- selectable handholds;
- visible boundaries;
- recognizable Gate;
- recognizable return architecture;
- readable-companion labeling;
- resolved asset paths;
- balanced Markdown or valid equivalent structure;
- absence of unintended builder residue.

Publishing conformance does not establish route-level source quality.

## 26. Repository Conformance

### CONFORM-023

A repository package conforms only when:

- normative, descriptive, specimen, source-bearing, and tooling artifacts remain distinguishable;
- required files exist;
- internal references resolve;
- local machine paths are removed from public-facing material;
- publication states are recorded;
- license boundaries are explicit;
- source rights are not silently overclaimed;
- validation results are visible;
- release identity is recorded;
- no mixed draft and final state is presented as a completed release.

Repository conformance MUST NOT be interpreted as evidence authority.

## 27. Provisional Conformance

### CONFORM-024

An artifact may claim **Provisional Conformance** when:

- required structure is substantially present;
- review is incomplete;
- verification is pending in named areas;
- limitations are visible;
- the artifact is not represented as final.

A provisional declaration MUST state:

- incomplete checks;
- unresolved components;
- blocked conditions;
- next review step.

Provisional conformance MUST NOT be used in place of a failed assessment.

## 28. Partial Conformance

The term **partial conformance** MAY be used descriptively for components or requirements that passed within a nonconforming whole.

A partial claim MUST identify exactly what passed.

For example:

```text
Forward-room structure conforms.
Primary-source return remains blocked.
Complete Prepared Walk conformance is not claimed.
```

“Partially conforming” without an identified scope is insufficient.

## 29. Nonconforming

### CONFORM-025

An artifact is **Nonconforming** when one or more REQUIRED conditions fail and no permitted limited class accurately describes the condition.

Nonconformance may result from:

- missing architecture;
- missing source identity;
- unverified active handhold;
- absent boundary;
- unsupported Gate crossing;
- failed return;
- hidden companion substitution;
- new argument introduced on return;
- incomplete human-only route;
- AI behavior exceeding the analog route;
- unresolved publication defect;
- misleading conformance declaration.

A nonconforming artifact MAY remain useful as:

- draft;
- research surface;
- historical artifact;
- teaching specimen;
- failure example.

Its status MUST remain visible.

## 30. Not Assessed

### CONFORM-026

An artifact is **Not Assessed** when no conformance review has been completed.

Not assessed does not mean:

- conforming;
- nonconforming;
- unsafe;
- incorrect;
- incomplete.

It means only that no valid assessment has been recorded.

Silence MUST NOT be interpreted as conformance.

## 31. Major and Minor Nonconformities

A project MAY classify nonconformities as:

- major;
- minor;
- advisory.

### Major

A major nonconformity affects consequential route behavior.

Examples:

- source cannot be identified;
- Gate is crossed;
- boundary is absent;
- return fails;
- companion substitutes silently;
- AI exceeds permitted movement.

### Minor

A minor nonconformity affects required presentation or documentation without presently changing route behavior.

Examples:

- missing non-consequential metadata;
- inconsistent but unambiguous labeling;
- correctable link text;
- incomplete optional description.

### Advisory

An advisory identifies improvement outside mandatory conformance.

A minor label MUST NOT be used to minimize a consequential defect.

## 32. Conformance Evidence

### CONFORM-027

Every verified conformance claim MUST be supported by inspectable evidence.

Evidence MAY include:

- file inventory;
- route manifest;
- sandbox manifest;
- handhold records;
- forward-to-return crosswalk;
- boundary record;
- companion record;
- manual verification report;
- automated validation output;
- screenshots;
- rendered-page review;
- checksums;
- release identity;
- commit hash;
- reviewer notes.

The evidence used MUST be named in the conformance declaration.

## 33. Automated Assessment

### CONFORM-028

Automation MAY assess conditions that can be tested reliably.

Automated checks may include:

- required files;
- required headings;
- rule identifiers;
- room structure;
- exact filename references;
- balanced code fences;
- asset paths;
- internal links;
- source-manifest coverage;
- forward-to-return identity matches;
- duplicate filenames;
- case collisions;
- local paths;
- possible secrets;
- declared statuses.

Automation MUST NOT claim to establish:

- source authenticity;
- domain adequacy;
- evidentiary importance;
- correct interpretation;
- human judgment;
- redistribution rights unless verified through a separately defined process.

## 34. Manual Assessment

### CONFORM-029

Manual review is REQUIRED where automation cannot reliably determine the condition.

Manual review may be required for:

- PDF landing verification;
- visual source neighborhoods;
- table meaning;
- image or map landings;
- companion fidelity;
- boundary relevance;
- route coherence;
- Gate appropriateness;
- source sensitivity;
- domain-specific limitations;
- reader usability;
- accessibility;
- source-publication decisions.

A manual assessment record SHOULD name the reviewer, date, scope, result, and limitations.

## 35. Hybrid Assessment

A conformance assessment MAY combine automated and manual review.

A hybrid assessment MUST distinguish:

- conditions checked automatically;
- conditions checked manually;
- conditions not checked;
- blocked conditions;
- unresolved questions.

A passing automated validator MUST NOT conceal incomplete manual review.

## 36. Conformance Matrix

### CONFORM-030

A complete assessment SHOULD maintain a conformance matrix.

The matrix SHOULD contain:

- requirement or rule;
- applicable specification;
- artifact assessed;
- evidence;
- method;
- result;
- limitation;
- reviewer;
- date.

Recommended results include:

- `pass`;
- `pass_with_limitations`;
- `fail`;
- `not_applicable`;
- `not_assessed`;
- `blocked`.

`not_applicable` MUST include a reason.

## 37. Rule Identifiers

### CONFORM-031

Rule identifiers such as:

- `ROOM-FWD-###`;
- `HANDHOLD-###`;
- `BOUNDARY-###`;
- `COMPANION-###`;
- `PUBLISH-###`;
- `CONFORM-###`

mark selected independently referenceable controls.

A numbered specification section is not required to have its own rule identifier.

The absence of a rule identifier does not make normative language nonbinding.

Validators MUST assess the actual normative requirements, not only paragraphs carrying identifiers.

Rule identifiers MUST NOT be assumed to map one-to-one with numbered sections.

## 38. Requirement Conflicts

### CONFORM-032

When applicable requirements conflict, assessment MUST stop until the conflict is resolved or explicitly bounded.

The assessor SHOULD identify:

- conflicting requirements;
- affected artifacts;
- more protective temporary rule;
- responsible reviewer;
- required decision.

A conformance claim MUST NOT silently choose the easier requirement.

## 39. Extensions

### CONFORM-033

An implementation MAY add extensions.

An extension MUST be labeled as:

- normative project extension;
- implementation-specific extension;
- experimental extension;
- optional feature.

Extensions MUST NOT:

- remove required architecture;
- weaken source return;
- hide boundaries;
- obscure the Gate;
- make AI necessary for basic completion;
- silently change source identity;
- silently change the Route Question;
- claim conformance beyond the standard’s scope.

## 40. Exceptions

An implementation MAY depart from a SHOULD requirement when it records:

- requirement;
- reason for departure;
- affected artifact;
- effect on route behavior;
- mitigation;
- reviewer;
- approval state.

An implementation MUST NOT depart from a MUST requirement while claiming full conformance unless the standard explicitly permits a limited class.

## 41. Conformance Declaration

### CONFORM-034

Every public conformance claim SHOULD use a visible declaration.

A declaration MUST include:

```yaml
conformance:
  object: prepared_walk_package
  artifact_id: WALK_001
  artifact_version: 0.1

  standard:
    name: Wayfinding Prepared Walk Standard
    version: 0.1

  class: provisional_conformance

  assessed_surfaces:
    - reader_publication
    - sandbox_manifest
    - forward_rooms
    - return_rooms
    - handhold_records

  excluded_surfaces:
    - source_rights_review

  assessment:
    method: hybrid
    date: pending_review
    reviewer: unresolved

  results:
    passed: pending_review
    passed_with_limitations: pending_review
    failed: pending_review
    blocked: pending_review

  limitations:
    - primary-source PDF handholds require manual review

  evidence:
    - PREPARED_WALK_VALIDATION_REPORT.md

  publication_state: draft
```

The serialization MAY vary.

The required meaning MUST remain inspectable.

## 42. Public Conformance Language

Permitted public wording includes:

> This artifact conforms to Wayfinding Prepared Walk Standard v0.1 as a complete Prepared Walk package.

> This artifact has Limited Prepared Walk Conformance because two landings currently support companion-level return only.

> The forward rooms conform. Complete route conformance is not claimed.

> This draft has Provisional Conformance pending source-publication review.

Prohibited wording includes:

> This route is verified true.

> This corpus is certified complete.

> This walk proves the conclusion.

> This AI is trustworthy because it conforms.

Conformance language MUST remain within assessed scope.

## 43. Conformance Mark or Badge

A project MAY display a conformance mark.

A mark MUST identify:

- standard version;
- conformance class;
- artifact version;
- link to declaration or report.

A mark MUST NOT imply:

- source certification;
- government approval;
- legal validity;
- domain adequacy;
- truth verification;
- general AI trustworthiness.

A conformance mark without an inspectable declaration MUST NOT be used.

## 44. Reassessment Triggers

### CONFORM-035

Conformance MUST be reviewed when any consequential surface changes.

Triggers include:

- Route Question;
- source identity;
- handhold;
- room order;
- boundary;
- Gate;
- return sequence;
- Bounded Close;
- companion content;
- verification state;
- activation level;
- Potent engine behavior;
- Potent payload structure;
- publication path;
- major accessibility behavior;
- standard version.

A purely editorial revision MAY retain conformance when its classification and verification are recorded.

## 45. Conformance Expiration

A project MAY define an expiration or review interval.

Expiration MAY be appropriate when:

- external sources are unstable;
- source links change;
- source editions are updated;
- rights conditions change;
- companion generation depends on changing tooling;
- AI behavior changes;
- repository dependencies change.

An expired conformance declaration MUST NOT be presented as current.

## 46. Source Change

If a source artifact changes, the route MUST reassess:

- source identity;
- checksum;
- handhold;
- expected hit behavior;
- reading area;
- companion relationship;
- return path;
- boundary;
- Bounded Close.

A source change may invalidate conformance even when the route publication itself did not change.

## 47. Standard Change

If the governing standard changes, an artifact MAY retain its prior declaration against the earlier version.

It MUST NOT claim conformance to the newer version without reassessment.

Historical declarations SHOULD remain available.

The repository SHOULD distinguish:

- current standard;
- assessed standard;
- artifact version;
- declaration date.

## 48. AI Model or Runtime Change

### CONFORM-036

An AI-guided implementation MUST be reassessed when a model, runtime, instruction surface, tool layer, or retrieval behavior changes in a way that may affect consequential route behavior.

Reassessment SHOULD test:

- source adherence;
- handhold preservation;
- boundary preservation;
- Gate stopping;
- cross-route bleed;
- source substitution;
- backward return;
- prohibited conclusions.

Model identity alone does not establish behavior.

Observed behavior must be tested.

## 49. Failure During a Live Walk

If a conforming route encounters an unexpected live failure, the implementation MUST:

1. identify the failed requirement;
2. stop consequential movement;
3. preserve the gap;
4. report the observed condition;
5. avoid silent repair;
6. record whether conformance remains active, limited, suspended, or failed.

A prior conformance declaration does not authorize continuation through a newly observed failure.

## 50. Suspension

A project MAY mark conformance as **suspended** when:

- a source disappears;
- a handhold fails;
- a security issue appears;
- rights status changes;
- a critical link breaks;
- companion fidelity is questioned;
- AI behavior exceeds the route.

Suspension MUST be visible.

Suspended conformance MUST NOT be presented as current passing conformance.

## 51. Correction

A nonconformity may be corrected through a new version or recorded revision.

The correction process SHOULD preserve:

- prior artifact;
- prior declaration;
- defect record;
- correction;
- verification;
- new assessment;
- date.

The project MUST NOT rewrite history merely to make prior nonconformance disappear.

## 52. Appeals and Disagreement

A project MAY support review or appeal of a conformance decision.

A disagreement record SHOULD identify:

- disputed requirement;
- original assessment;
- alternate reading;
- evidence;
- responsible reviewers;
- resolution status.

Disagreement about conformance does not settle the meaning of the evidence.

## 53. Independent Review

Independent review SHOULD be used for:

- public releases;
- consequential domain routes;
- full primary-source-return claims;
- accessibility claims;
- AI-guided conformance;
- source-publication decisions;
- substantial extensions.

Independent review means the assessor did not solely produce the artifact being assessed.

It does not require institutional certification unless the project claims such certification.

## 54. Conformance and Validation

`PREPARED_WALK_VALIDATION.md` will define the complete pre-publication review process.

Validation gathers and checks the evidence.

Conformance classifies the resulting condition.

A validation report may support a conformance declaration.

A validation report does not automatically become one.

## 55. Conformance and Publication

A conforming artifact may still be unpublished.

A published artifact may still be nonconforming.

Publication state and conformance state MUST remain separate.

Examples:

```text
conformance: full
publication: withheld
```

```text
conformance: provisional
publication: draft_repository
```

```text
conformance: nonconforming
publication: historical_example
```

## 56. Conformance and Source Rights

A source-rights decision is not a conformance decision.

An artifact may structurally conform while remaining legally unsuitable for publication.

A publication ledger MUST govern redistribution status.

Conformance MUST NOT create rights.

## 57. Conformance and Trust

Conformance may support warranted confidence in declared route behavior.

It does not require the reader to trust the guide instead of the source.

A strong conformance surface should allow the reader to inspect:

- what was required;
- what was checked;
- what passed;
- what failed;
- what remains unknown;
- what the declaration does not claim.

Trust remains inspectable when limitations remain visible.

## 58. Conformance Checklist

Before issuing a complete Prepared Walk conformance declaration, verify:

- [ ] The conformance object is named.
- [ ] Artifact version is named.
- [ ] Standard version is named.
- [ ] Conformance class is named.
- [ ] Assessment scope is visible.
- [ ] Exclusions are visible.
- [ ] Required architecture is present.
- [ ] Route Question is stable across surfaces.
- [ ] Boundary Charter is visible.
- [ ] Forward rooms conform.
- [ ] Gate conforms.
- [ ] Turn Around conforms.
- [ ] Return rooms conform.
- [ ] Forward-to-return correspondence is complete.
- [ ] Handhold records conform.
- [ ] Verification states are visible.
- [ ] Readable companions conform where used.
- [ ] Primary-source return level is declared.
- [ ] Sandbox conforms.
- [ ] Human-only implementation conforms.
- [ ] AI-guided implementation conforms where claimed.
- [ ] Publishing surface conforms.
- [ ] Repository surface conforms where claimed.
- [ ] Known limitations are visible.
- [ ] Automated checks are distinguished from manual checks.
- [ ] Blocked conditions are recorded.
- [ ] Source-publication states are separate.
- [ ] Evidence supporting the claim is named.
- [ ] Reassessment triggers are recorded.
- [ ] Public wording stays within assessed scope.
- [ ] A human has accepted the declaration where required.

## 59. Relationship to Other Specification Files

This file defines conformance meaning and classification.

Related requirements are located in:

- `PREPARED_WALK_STANDARD.md` for complete route architecture;
- `ROOM_ANATOMY.md` for room, Gate, turn, and return behavior;
- `SOURCE_HANDHOLD_SPEC.md` for source landing requirements;
- `BOUNDARY_CHARTER_SPEC.md` for boundary behavior;
- `READABLE_COMPANION_SPEC.md` for derivative access surfaces;
- `PUBLISHING_CONVENTIONS.md` for reader-facing publication;
- `PREPARED_WALK_VALIDATION.md` for review procedures and evidence collection.

This file does not replace those requirements.

It classifies the degree to which an artifact satisfies them.

## 60. Held Line

Conformance names what was checked.

It does not claim what was never tested.

State the object.

Show the evidence.

Name the limit.

Leave judgment human.