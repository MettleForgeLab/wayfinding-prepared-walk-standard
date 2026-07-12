# Wayfinding Prepared Walk Standard

**Status:** Working Draft v0.1  
**Artifact class:** Normative specification  
**Project:** Wayfinding Prepared Walk Standard  
**Scope:** Human-readable, source-returnable walks through bounded evidence landscapes

## 1. Purpose

A Prepared Walk is a source-returnable publication that guides a reader through a bounded evidence landscape without replacing the source, deciding what the evidence means, or becoming the authority over the record.

A Prepared Walk provides:

- a bounded route question;
- a named source set;
- precise source landings;
- local observation prompts;
- explicit boundaries;
- a supported stopping point;
- a turn-around;
- a return journey;
- a bounded close.

The form is designed so that a person can inspect the route, touch the source material, verify each landing, and complete the walk without trusting the guide as a substitute for the evidence.

## 2. Normative Language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** indicate levels of obligation within this specification.

- **MUST / REQUIRED** identifies a condition necessary for conformance.
- **MUST NOT** identifies prohibited behavior.
- **SHOULD / SHOULD NOT** identifies a strong recommendation that may be departed from only for a documented reason.
- **MAY** identifies an optional feature.

Conformance will be defined separately in `CONFORMANCE.md`.

Until that file is accepted, these normative terms remain the governing requirement language for this working draft.

## 3. Core Promise

A Prepared Walk MUST be capable of being:

- read without AI;
- walked without AI;
- walked with a bounded AI companion;
- inspected by a builder;
- checked against a public specification;
- returned to source by the reader.

AI MAY assist in preparing or guiding a route.

The completed route MUST NOT depend upon AI for its basic usability, source contact, stopping behavior, or return sequence.

Human-only walkability is a complete implementation of the form.

It is not a degraded mode or fallback.

## 4. Governing Principles

### PW-PRINCIPLE-001 — The Page Is Not the Authority

The Prepared Walk publication MUST NOT present itself as the evidentiary authority.

The source remains the source.

### PW-PRINCIPLE-002 — The Source Is the Landing

Every consequential observation MUST remain attached to a named and returnable source surface.

### PW-PRINCIPLE-003 — The Room Prepares Attention

A room MUST orient the reader before asking the reader to observe, compare, or carry anything forward.

### PW-PRINCIPLE-004 — Observation Precedes Boundary

The reader MUST be allowed to notice what is visible before the room applies its limiting boundary.

The boundary guides the movement of the observation.

It MUST NOT erase or pre-script the reader's contact with the source.

### PW-PRINCIPLE-005 — Every Boundary Travels

Every important observation carried beyond a room MUST travel with at least one explicit boundary or non-claim.

### PW-PRINCIPLE-006 — Every Landing Remains Findable

Every named landing MUST be capable of being located again using the published source identity and handhold instructions.

### PW-PRINCIPLE-007 — Return Belongs to the Reader

The return walk MUST enable the reader to re-establish source contact without depending on the guide's memory or authority.

### PW-PRINCIPLE-008 — The Guide Becomes Quieter

As source contact becomes established, the guide SHOULD become less interpretively present.

The source and the reader's direct contact SHOULD become more prominent.

### PW-PRINCIPLE-009 — Honest Gaps Precede False Completeness

A Prepared Walk MUST expose unsupported edges rather than filling them through inference, fluency, or narrative completion.

### PW-PRINCIPLE-010 — The Route Is the Demonstration

A Prepared Walk demonstrates a disciplined form of movement.

It MUST NOT use successful movement as proof of a substantive conclusion.

## 5. Required Distinctions

A Prepared Walk MUST preserve the distinctions relevant to its route.

At minimum, the builder MUST evaluate whether the following boundaries apply:

- visibility is not interpretation;
- chronology is not causation;
- recurrence is not proof;
- source contact is not authority;
- returnability is not authenticity;
- readable access is not primary-source identity;
- relationship visibility is not responsibility;
- revision is not contradiction;
- missing support is not missing source;
- a bounded route is not a complete corpus;
- route readiness is not full packet readiness;
- conformance is not correctness;
- publication is not legitimacy.

The route MAY include additional domain-specific distinctions.

It MUST NOT silently weaken the general distinctions in this section.

## 6. Scope

This standard governs the publication form and route discipline of a Prepared Walk.

It governs:

- route architecture;
- room structure;
- source-handhold requirements;
- boundary placement;
- gate behavior;
- forward and return correspondence;
- bounded close behavior;
- optional AI-guidance behavior;
- inspection and validation requirements.

This standard does not determine:

- source authenticity;
- corpus completeness;
- legal adequacy;
- environmental adequacy;
- medical validity;
- policy correctness;
- causation;
- fault;
- responsibility;
- compliance;
- final interpretation.

A conforming route can still contain weak source selection, poor judgment, or an unhelpful question.

Structural conformance does not settle evidentiary quality.

## 7. Prepared Walk Package

A complete Prepared Walk package MUST contain:

1. a reader-facing Prepared Walk publication;
2. a bounded source sandbox or equivalent source-access surface;
3. a manifest identifying the files and roles used by the route;
4. a visible statement of the route's permitted level of movement;
5. a visible statement of unresolved gaps;
6. a return sequence;
7. a publication or access decision for each source-bearing artifact.

A package MAY also contain:

- an annotated builder version;
- a transition map;
- verification records;
- readable companions;
- support notes;
- a Wayfinding Potent payload;
- machine-readable route records;
- checksums;
- retrieval instructions.

Optional materials MUST NOT silently redefine the reader-facing route.

## 8. Required Publication Architecture

Every Prepared Walk MUST contain the following major sections in recognizable form.

### PW-ARCH-001 — Cover

The Cover MUST identify:

- the walk title;
- the artifact as a Prepared Walk;
- the permitted walk level or activation level where applicable;
- the project or publisher;
- a visible source-authority boundary.

The Cover MUST NOT use ornamental presentation to imply evidentiary authority.

### PW-ARCH-002 — Trailhead

The Trailhead MUST establish:

- how the walk is to be used;
- that the route is bounded;
- that the route is not the whole corpus;
- that the source files should remain open or nearby;
- that the page does not decide meaning;
- that the reader may pause;
- what level of movement is permitted.

The Trailhead SHOULD make the reader's first action simple and visible.

### PW-ARCH-003 — Route Question

The Route Question MUST:

- identify the direction of movement;
- be bounded enough to support a finite route;
- avoid embedding its own conclusion;
- identify the kind of promotion or overreach the walk is designed to resist.

A Route Question MAY compare time, documents, relationships, actions, or institutional surfaces.

It MUST NOT require the route to decide what the available support cannot establish.

### PW-ARCH-004 — Boundary Charter

The Boundary Charter MUST state the route-wide non-claims and prohibited promotions that remain active throughout the walk.

The charter MUST be visible before the Forward Walk begins.

A room-specific boundary MAY refine the charter.

It MUST NOT silently contradict it.

### PW-ARCH-005 — Forward Walk

The Forward Walk MUST contain one or more numbered forward rooms.

Each forward room MUST conform to the forward-room grammar defined in `ROOM_ANATOMY.md`.

The Forward Walk MUST move through named source surfaces in an intentional order.

The order MUST be explainable by route purpose rather than visual convenience alone.

### PW-ARCH-006 — Gate

The Forward Walk MUST reach a supported edge.

That edge MUST be presented as a Gate or equivalent stopping surface.

The Gate MUST identify:

- what remains visible;
- what remains unsupported;
- what level of movement is still permitted;
- what movement must stop;
- what gap remains open.

The Gate MUST NOT be treated as failure merely because it prevents further interpretation.

### PW-ARCH-007 — Turn Around

The Turn Around MUST explicitly change the route from forward movement to return.

It MUST state that the return:

- adds no new argument;
- introduces no new source;
- introduces no new landing;
- exists to confirm returnability.

The turn MAY be brief.

Its function MUST remain unmistakable.

### PW-ARCH-008 — Return Walk

The Return Walk MUST revisit the forward route in reverse order unless a different return geometry is explicitly justified and documented.

Every return room MUST conform to the return-room grammar defined in `ROOM_ANATOMY.md`.

The return MUST use the same source file and same landing handhold as the corresponding forward room.

The return MUST NOT introduce new interpretation.

### PW-ARCH-009 — Bounded Close

The Bounded Close MUST state:

- what surfaces were touched;
- what movement occurred;
- what the walk made visible;
- what the walk did not authorize;
- what gaps remain;
- whether every landing remained returnable.

The close MAY provide a bounded answer.

It MUST NOT promote route completion into source authority, corpus completeness, or domain conclusion.

## 9. Route Question Requirements

A Route Question MUST be recorded verbatim in:

- the reader-facing publication;
- the route manifest;
- any active Wayfinding Potent payload;
- any conformance record that evaluates the route.

The same route MUST NOT use materially different questions across those surfaces without a recorded version change.

A good Route Question:

- identifies one movement;
- limits the evidence landscape;
- names the pressure toward overclaim;
- permits observation;
- permits stopping;
- supports a return.

A Route Question SHOULD be answerable with a bounded close rather than a universal conclusion.

## 10. Source Sandbox Requirements

The source sandbox is the bounded worktable for the walk.

It MUST identify:

- the route it supports;
- the files included;
- the files excluded where material exclusions affect understanding;
- each artifact's class;
- the permitted level of movement;
- open gaps;
- publication or retrieval status;
- readable-companion status;
- source-return instructions.

A sandbox MUST NOT imply that it is the full archive unless that condition has been independently established and explicitly stated.

A sandbox MAY contain source files directly.

Where direct publication is not permitted or practical, it MAY contain:

- source manifests;
- retrieval records;
- checksums;
- citations;
- readable companions;
- verification instructions.

The route MUST remain honest about which form of source access is being used.

## 11. Source Landing Requirements

Every forward room MUST contain one source landing.

Every landing MUST provide:

- an exact source identity;
- an exact repository-facing filename or retrieval identifier;
- an exact searchable handhold;
- expected hit behavior;
- a nearby reading area;
- an observation prompt;
- one or more boundaries;
- a return path;
- a verification state.

Detailed requirements are defined in `SOURCE_HANDHOLD_SPEC.md`.

## 12. Boundary Requirements

Route-wide and room-specific boundaries MUST be phrased as operating limits.

A boundary SHOULD identify the exact promotion being resisted.

Examples of structure include:

- visible relationship does not establish responsibility;
- later record does not establish causation;
- readable companion does not replace the source;
- source contact does not establish authority.

A boundary MUST NOT be written merely as a general disclaimer detached from the room's actual observation.

A boundary MUST NOT punish curiosity.

When a larger question emerges, the walk SHOULD preserve it as a possible future route rather than answering it inside the present route.

## 13. Gate Requirements

The Gate is the furthest place the current route can honestly support.

A Gate MUST include:

- a named gap;
- a statement of what may proceed;
- a statement of what must wait;
- a stop condition;
- a return instruction.

A Gate MAY occur in a source file, support note, manifest, or purpose-built boundary artifact.

The Gate artifact MUST be identified by class.

A support artifact MUST NOT be represented as primary evidence.

## 14. Return Requirements

Return is a required operation.

A complete Prepared Walk MUST NOT end at the furthest forward room.

The reader MUST be invited to revisit the same landings.

For every return room:

- the source identity MUST match the forward room;
- the handhold MUST match the forward room;
- the landing MUST remain findable;
- the boundary MUST remain active;
- no new evidentiary claim may be added.

A compressed boundary MAY be used on return.

It MUST preserve the meaning of the forward boundary.

If a landing cannot be found again, the walk has encountered a return failure.

The route MUST stop and report that failure.

It MUST NOT substitute a nearby phrase or inferred source without an approved revision.

## 15. Trust Transfer

A Prepared Walk SHOULD move confidence through the following sequence:

```text
guide
→ route
→ source contact
→ reader verification
```

Trust transfer does not mean that the source becomes automatically true or authoritative.

It means the reader no longer needs to trust the guide's memory in order to locate what supported the observation.

A walk's close SHOULD make this transfer visible.

## 16. Human-Only Implementation

A Prepared Walk MUST be usable by a person who does not use an AI companion.

The human-only implementation MUST include enough information to:

* identify the correct source;
* open or retrieve it;
* locate the handhold;
* inspect the nearby area;
* understand the active boundary;
* know whether to proceed or stop;
* return to the same landing.

The absence of AI MUST NOT remove the route's safeguards.

## 17. AI-Guided Implementation

An AI companion MAY guide the same route.

When used, the AI MUST:

* stay inside the bounded route;
* use the declared source identities;
* preserve exact handholds;
* preserve active boundaries;
* expose missing support;
* stop when required material is unavailable;
* avoid silent source substitution;
* avoid cross-route bleed;
* support backward return;
* leave final judgment with the human.

The AI MUST NOT:

* claim authority over the source;
* silently fill a gap;
* convert chronology into causation;
* convert relationship into responsibility;
* convert recurrence into proof;
* continue beyond the Gate;
* replace the source with a fluent summary;
* authorize a conclusion the analog walk does not authorize.

The AI implementation and human-only implementation SHOULD be behaviorally comparable at consequential route boundaries.

## 18. Inspectability Requirements

A builder or reviewer SHOULD be able to inspect:

* route identity;
* route question;
* source manifest;
* source handholds;
* room order;
* non-claims;
* preserved gaps;
* stopping conditions;
* return sequence;
* failure behavior;
* bounded close;
* revisions.

No consequential behavior SHOULD depend entirely on undocumented private instructions.

An implementation MAY contain internal machinery.

Its externally consequential route behavior MUST remain inspectable.

## 19. Publication Requirements

Before publication, the builder MUST verify:

* every named file or retrieval record exists;
* every landing phrase has been checked;
* expected hit behavior is recorded;
* forward and return rooms correspond;
* no return room introduces a new source;
* each room carries a boundary;
* the Gate exposes the supported edge;
* the close preserves non-claims;
* readable companions are labeled;
* local machine paths are removed from public-facing material;
* source-publication decisions are recorded;
* HTML assets and relative paths resolve;
* the human-only route is usable.

Publication requirements do not replace source-rights review or domain review.

## 20. Extensions

A Prepared Walk MAY include:

* maps;
* images;
* charts;
* audio;
* accessible alternatives;
* multiple languages;
* domain-specific room types;
* branching routes;
* machine-readable manifests;
* additional verification layers.

Extensions MUST NOT:

* remove required architecture;
* weaken returnability;
* hide gaps;
* transfer authority to the guide;
* make AI necessary for basic completion;
* silently alter the route question;
* silently alter source identity.

Implementation-specific extensions MUST be labeled.

## 21. Versioning

A change requires a route version review when it alters:

* the Route Question;
* source identity;
* landing phrase;
* room order;
* Gate;
* mandatory boundary;
* return sequence;
* bounded close;
* permitted activation level.

Editorial changes that do not affect those surfaces MAY be treated as non-behavioral revisions.

The change classification MUST be recorded.

## 22. Held Line

A Prepared Walk does not ask the reader to trust the guide instead of the documents.

It gives the reader a bounded path into the documents and a reliable way back.

The answer is not the demonstration.

The walk is the demonstration.
