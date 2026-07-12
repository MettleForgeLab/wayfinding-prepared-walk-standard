# Prepared Walk Room Anatomy

**Status:** Working Draft v0.1
**Artifact class:** Normative specification
**Parent standard:** `PREPARED_WALK_STANDARD.md`
**Scope:** Forward rooms, Gates, and return rooms

## 1. Purpose

A room is the smallest complete movement unit in a Prepared Walk.

A forward room prepares attention, establishes source contact, supports one local observation, attaches a boundary, and requires return before further movement.

A return room revisits the same source landing to confirm that the contact remains findable.

A room is not a chapter, summary, claim container, or decorative section.

Its function is locomotion with orientation.

## 2. Room Invariants

Every room MUST preserve the following invariants:

* one active location;
* one clearly identified source surface;
* one primary landing handhold;
* one local neighborhood;
* one bounded observation field;
* one explicit return instruction;
* no silent source substitution;
* no hidden promotion from observation to conclusion.

A room MAY contain more than one observation prompt.

It SHOULD NOT contain multiple unrelated source movements.

When two independent source movements are required, the builder SHOULD create two rooms.

## 3. Forward Room Grammar

Every forward room MUST contain these elements in recognizable order:

1. Room number
2. Stand Here
3. Open
4. Find
5. Look Around
6. Carry This Boundary
7. Return Before Moving On

The labels MAY be translated or adapted for accessibility.

Their functions MUST remain recognizable.

## 4. Room Number

### ROOM-FWD-001

Every forward room MUST have a stable route number or identifier.

Room identifiers MUST:

* be unique within the walk;
* remain stable across the reader publication, manifest, annotation, and Potent payload;
* preserve forward-to-return correspondence.

A route MAY include a Room 0 for packet orientation or source-boundary entry.

Room numbering MUST NOT be used to imply evidentiary rank or importance.

## 5. Stand Here

### ROOM-FWD-002

`Stand Here` establishes the reader's present location before action is requested.

It MUST identify:

* the current source surface or route boundary;
* the local posture of attention;
* why this surface is being entered now.

It SHOULD be brief.

It MAY identify the room as:

* a source surface;
* an index surface;
* a relationship surface;
* a design surface;
* a chronology surface;
* a support boundary;
* a Gate;
* another clearly named surface type.

`Stand Here` MUST NOT provide the room's substantive conclusion.

It MUST NOT tell the reader what they are required to notice.

## 6. Open

### ROOM-FWD-003

`Open` identifies the exact source or support artifact used by the room.

It MUST provide:

* an exact filename, repository-facing identifier, or retrieval identifier;
* enough path context to distinguish the artifact from similarly named files;
* the artifact class where confusion is possible.

Filenames SHOULD be displayed in monospace.

The displayed identity MUST match:

* the sandbox manifest;
* the source-handhold record;
* the corresponding return room;
* any active Wayfinding Potent payload.

A readable companion MUST be labeled as a readable companion.

A support artifact MUST be labeled as support.

Neither may be presented as the primary source.

## 7. Find

### ROOM-FWD-004

`Find` provides the exact handhold used to locate the intended source neighborhood.

It MUST include:

* an exact searchable phrase;
* sufficient punctuation or capitalization guidance where relevant;
* expected hit behavior or disambiguation instructions;
* an approved alternative only when the primary source cannot support reliable text search.

The handhold SHOULD be short enough to search but specific enough to identify a manageable landing.

The handhold MUST be verified before publication.

The presentation MAY include interior spacing around the quoted phrase to support clean visual selection.

Added display spacing MUST NOT become part of the canonical search string unless explicitly stated.

Detailed requirements appear in `SOURCE_HANDHOLD_SPEC.md`.

## 8. Look Around

### ROOM-FWD-005

`Look Around` creates a local observation field around the landing.

It MUST direct the reader toward nearby source context rather than toward an answer supplied by the guide.

Prompts MAY ask the reader to notice:

* headings;
* nearby sentences;
* tables;
* labels;
* dates;
* source roles;
* visible relationships;
* sequencing;
* design language;
* institutional language;
* unresolved conditions.

Prompts SHOULD be open enough to preserve real observation.

Prompts MUST NOT force a predetermined interpretation.

A room SHOULD ask fewer questions rather than flooding the reader.

The local reading area MUST remain bounded.

The room MUST NOT quietly expand into a whole-document review unless that is the declared route movement.

## 9. Observation Before Boundary

### ROOM-FWD-006

The reader's observation opportunity MUST occur before `Carry This Boundary`.

This order matters.

The walk first permits contact.

It then governs what may be carried forward from that contact.

A boundary placed before all observation MAY pre-script the reader's contact and SHOULD be avoided except where safety, legality, or source sensitivity requires advance notice.

Any such exception MUST be documented.

## 10. Carry This Boundary

### ROOM-FWD-007

`Carry This Boundary` states what the visible surface does not authorize.

It MUST include at least one room-specific non-claim.

The boundary SHOULD be attached directly to the likely over-promotion created by the room.

Examples of structure:

* design visibility does not establish adequacy;
* chronology does not establish causation;
* relationship language does not establish responsibility;
* readable access does not replace the primary source;
* document presence does not establish completeness.

The boundary MAY repeat a route-wide charter rule.

It SHOULD become more specific when the room creates a particular interpretive pressure.

The boundary MUST NOT:

* erase the observation;
* shame the reader;
* prohibit curiosity;
* pretend the source shows nothing;
* introduce a new substantive claim.

## 11. Return Before Moving On

### ROOM-FWD-008

Every forward room MUST end with an explicit return instruction.

The instruction MUST direct the reader back to:

* the same source identity;
* the same handhold;
* the same local landing.

The return instruction SHOULD state what must be re-established before movement continues.

Examples of function:

* return to the file and phrase;
* confirm the landing remains findable;
* carry only the bounded observation forward;
* return to the packet boundary before opening the first source.

A forward room MUST NOT encourage the reader to carry an unverified memory into the next room.

## 12. Forward Room Sequence

### ROOM-FWD-009

The normal forward-room sequence is:

```text
orientation
→ source opening
→ exact location
→ local observation
→ boundary
→ return
```

The visual design SHOULD support this order.

Room proportions SHOULD remain sufficiently consistent that the reader learns the rhythm.

Consistency MUST NOT become so rigid that source-specific needs are hidden.

## 13. Repeated Source Files

### ROOM-FWD-010

More than one room MAY use the same source file.

Each room MUST still have:

* a distinct room identity;
* a distinct landing handhold;
* a distinct local purpose;
* a distinct return record.

The route MUST NOT assume that opening a file once makes all later landings obvious.

## 14. Packet-Boundary Room

### ROOM-FWD-011

A Prepared Walk MAY begin with a packet-boundary room.

This room establishes:

* that the packet is bounded;
* what the sandbox includes;
* what it excludes;
* that packet boundaries do not decide meaning.

A packet-boundary room MAY use a manifest or README as its landing surface.

That artifact MUST be labeled as project or support material rather than primary evidence.

## 15. Gate Anatomy

The Gate is a specialized forward room representing the furthest supported edge.

A Gate MUST contain:

1. Gate identifier
2. Stand Here
3. Open
4. Find
5. Look Around
6. Carry This Boundary
7. Stop condition
8. Return instruction

### ROOM-GATE-001 — Named Gap

The Gate MUST identify the gap or unsupported condition.

### ROOM-GATE-002 — Permitted Movement

The Gate MUST state what movement remains allowed.

### ROOM-GATE-003 — Prohibited Movement

The Gate MUST state what must wait.

### ROOM-GATE-004 — No Silent Completion

The Gate MUST NOT fill the gap through inference, general knowledge, AI fluency, or adjacent material not authorized for the route.

### ROOM-GATE-005 — Turn Preparation

The Gate MUST prepare the reader to turn around.

The limitation becomes locomotion.

It MUST NOT be presented merely as an error message.

## 16. Turn-Around Anatomy

The Turn Around is not a source room.

It is a route-state transition.

It MUST state:

* forward movement is complete;
* the supported edge has been reached;
* the route will now reverse;
* no new argument will be added;
* the same sources and handholds will be used.

The Turn Around SHOULD be visually and rhythmically distinct from ordinary rooms.

It MUST NOT introduce a new conclusion.

## 17. Return Room Grammar

Every return room MUST contain these elements in recognizable order:

1. Return-room number
2. Stand Here
3. Open
4. Find
5. Confirm
6. Carry This Boundary
7. Return marker

The return room MAY be visually quieter than its forward counterpart.

Its structural correspondence MUST remain inspectable.

## 18. Return-Room Number

### ROOM-RET-001

Every return room MUST identify the forward room it corresponds to.

The identifier MAY use:

* the same number with a return prefix;
* a direct forward-room reference;
* another stable crosswalk.

The mapping MUST be unambiguous.

## 19. Return Stand Here

### ROOM-RET-002

`Stand Here` on return MUST identify the same surface used by the corresponding forward room.

It MAY use a shorter orientation phrase.

It MUST NOT redefine the surface.

## 20. Return Open

### ROOM-RET-003

`Open` on return MUST identify the same filename or retrieval identifier used in the corresponding forward room.

A return room MUST NOT substitute:

* a summary;
* a different edition;
* a different companion;
* a later copy;
* a nearby source.

Any approved source revision requires route version review.

## 21. Return Find

### ROOM-RET-004

`Find` on return MUST repeat the same canonical landing phrase used in the corresponding forward room.

Display formatting MAY be abbreviated.

The searchable text MUST remain identical.

## 22. Confirm

### ROOM-RET-005

`Confirm` asks whether the same landing can be found again.

It MUST test returnability.

It SHOULD use direct language such as:

> Can you find the same landing again?

A return room MAY also confirm:

* the same file;
* the same local neighborhood;
* the same visible boundary.

`Confirm` MUST NOT ask the reader to produce a new interpretation.

## 23. Return Boundary

### ROOM-RET-006

`Carry This Boundary` on return MAY compress the forward-room boundary.

It MUST preserve the same prohibited promotion.

A return boundary MUST NOT introduce a stricter or broader claim unless the route has been formally revised.

## 24. Return Marker

### ROOM-RET-007

Every return room MUST close with a marker that the landing remains returnable or that return failed.

A successful marker MAY state:

* landing remains returnable;
* source contact restored;
* boundary remains visible;
* route has returned to the prior surface.

A failed marker MUST identify the failure without substituting evidence.

## 25. Return Order

### ROOM-RET-008

Return rooms SHOULD occur in reverse forward order.

For a forward route:

```text
Room 1
→ Room 2
→ Room 3
→ Gate
```

the normal return is:

```text
Gate
→ Return Room 3
→ Return Room 2
→ Return Room 1
```

A different return order MUST be justified in the route manifest.

## 26. No New Argument on Return

### ROOM-RET-009

The Return Walk MUST NOT introduce:

* a new source;
* a new handhold;
* a new relationship;
* a new chronology;
* a new factual claim;
* a new interpretation;
* a new route question.

The return confirms contact.

It does not improve the argument.

## 27. Forward-to-Return Correspondence

For each forward room, the builder MUST be able to produce a correspondence record containing:

* forward room ID;
* return room ID;
* source identity;
* filename or retrieval identifier;
* canonical handhold;
* forward boundary;
* return boundary;
* verification result.

A route validator SHOULD check this correspondence.

## 28. Room Failure Conditions

A room MUST stop rather than continue when:

* the named file cannot be located;
* the source identity is ambiguous;
* the handhold cannot be found;
* hit behavior is materially different from the published expectation;
* the available artifact is not the declared source class;
* the local reading area is unavailable;
* the required boundary is absent;
* returnability breaks;
* the reader is being asked to cross the Gate.

A room MUST NOT invent a repair during a live walk.

A builder MAY revise the route after inspection and version review.

## 29. Room Validation Checklist

Before publication, verify each forward room:

* [ ] Room ID is unique.
* [ ] `Stand Here` identifies the present surface.
* [ ] `Open` names the exact artifact.
* [ ] Artifact class is clear.
* [ ] `Find` uses a verified canonical phrase.
* [ ] Expected hit behavior is recorded.
* [ ] `Look Around` remains local.
* [ ] Observation opportunity precedes the boundary.
* [ ] At least one relevant boundary is present.
* [ ] Return instruction names the same source and landing.
* [ ] The room does not contain an unsupported conclusion.

Verify each return room:

* [ ] Forward correspondence is explicit.
* [ ] Source identity matches.
* [ ] Filename or retrieval identifier matches.
* [ ] Canonical handhold matches.
* [ ] `Confirm` tests returnability.
* [ ] Boundary meaning is preserved.
* [ ] No new argument appears.
* [ ] Return success or failure is marked.

## 30. Visual and Publication Guidance

Room presentation SHOULD support calm, repeated movement.

Recommended conventions include:

* filenames in monospace;
* handholds in a selectable block;
* generous spacing between rooms;
* consistent heading order;
* visible boundary treatment;
* quieter return-room presentation;
* clear differentiation between source and support artifacts.

Visual treatment MUST NOT imply that the guide outranks the source.

Detailed presentation requirements will be defined in `PUBLISHING_CONVENTIONS.md`.

## 31. Held Line

A room gives the reader somewhere stable to stand.

A return room proves that the place can be found again.

File.

Landing.

Surface.

Return.