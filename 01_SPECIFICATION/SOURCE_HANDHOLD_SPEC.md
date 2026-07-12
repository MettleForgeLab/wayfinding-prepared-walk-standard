# Source Handhold Specification

**Status:** Working Draft v0.2
**Artifact class:** Normative specification
**Parent standard:** `PREPARED_WALK_STANDARD.md`
**Scope:** Source identity, landing phrases, local reading areas, verification, and returnability

## 1. Purpose

A source handhold is the precise locator that allows a reader to reach the intended neighborhood inside a named source.

A handhold is normally an exact searchable phrase.

In an intentional cross-context case, one canonical phrase MAY open a bounded set of occurrences whose relationship is part of the walk.

It may also be a stable page, heading, table label, record identifier, timestamp, image coordinate, or other verifiable locator when text search is not reliable.

The handhold does not interpret the source.

A landing-set record MAY expose a relationship among occurrences without prescribing what that relationship means.

It makes source contact repeatable.

## 2. Handhold Record

Every Prepared Walk landing MUST have a handhold record.

The record MUST contain:

* handhold ID;
* route ID;
* forward-room ID;
* return-room ID;
* source class;
* canonical filename or retrieval identifier;
* repository-facing path or retrieval instruction;
* primary or companion status;
* canonical landing phrase or locator;
* display form;
* expected hit behavior;
* disambiguation instruction where needed;
* landing-set classification where multiple occurrences are intentional;
* expected occurrence count where a landing set is declared;
* per-occurrence context records where a landing set is declared;
* relationship and comparison movement where a landing set is declared;
* nearby reading area;
* observation purpose;
* mandatory non-claim;
* return instruction;
* verification method;
* verification status;
* verifier or verification process;
* verification date or build state;
* unresolved limitations.

A machine-readable representation MAY contain additional fields.

It MUST preserve the required information above.

## 3. Source Identity

### HANDHOLD-001

Every handhold MUST identify one exact source-bearing artifact or one exact approved support artifact.

Source identity MUST NOT depend only on a descriptive title.

It MUST use at least one stable identifier:

* exact filename;
* stable repository path;
* stable retrieval identifier;
* document number;
* source URL recorded in a manifest;
* checksum-associated source record.

A local absolute machine path MUST NOT be the public source identity.

Historical local paths MAY be preserved in a normalization ledger.

They MUST NOT be required for the public walk.

## 4. Artifact Class

### HANDHOLD-002

Every handhold record MUST classify its artifact as one of:

* primary source;
* source HTML;
* readable companion;
* support note;
* route manifest;
* packet boundary;
* gap record;
* another explicitly defined class.

A readable companion MUST NOT be labeled as a primary source.

A support artifact MUST NOT be represented as evidence merely because the walk opens it.

## 5. Exact Filename

### HANDHOLD-003

Where a file is included or directly retrieved, the Prepared Walk MUST display its exact repository-facing filename.

Filename matching MUST account for:

* capitalization;
* spaces;
* punctuation;
* underscores;
* hyphens;
* Unicode characters;
* extension.

The filename used in the walk MUST match:

* the sandbox manifest;
* the handhold record;
* the forward room;
* the return room;
* active Potent payload material;
* validation records.

A mismatch is a route defect until resolved.

## 6. Canonical Landing Phrase

### HANDHOLD-004

A text handhold MUST preserve an exact canonical search string.

The canonical string SHOULD be:

* distinctive;
* short enough to search easily;
* long enough to avoid excessive hits;
* stable in the chosen source surface;
* close to the intended reading neighborhood;
* free of editorial paraphrase.

The builder MUST NOT silently correct spelling, punctuation, capitalization, or grammar inside the canonical phrase.

If source text contains an error, the handhold MUST reproduce the source text needed for reliable search.

## 7. Display Form

### HANDHOLD-005

The displayed phrase MAY differ typographically from the canonical search string.

For example, the publication MAY show:

> “ exact landing phrase ”

with interior spacing to make selection easier.

Display quotation marks and surrounding spaces MUST NOT be treated as part of the canonical search string unless explicitly stated.

The handhold record SHOULD preserve both:

* `canonical_search_string`;
* `display_string`.

## 8. Expected Hit Behavior

### HANDHOLD-006

Every text handhold MUST record expected hit behavior.

Permitted forms include:

* exactly one hit;
* a small known number of hits with disambiguation;
* an intentional cross-context landing set with a bounded comparison movement;
* heading plus phrase;
* page plus phrase;
* section plus phrase;
* readable companion hit with primary-source return;
* manual-only locator.

The builder MUST record the observed behavior during verification.

The phrase SHOULD produce one manageable landing.

A phrase producing many undifferentiated hits SHOULD be replaced or supplemented with disambiguation.

## 9. Multiple Hits

### HANDHOLD-007

When a handhold produces multiple hits and those hits are not intentionally declared as a cross-context landing set, the route MUST provide enough context to identify the intended landing.

Disambiguation MAY use:

* page number;
* section heading;
* preceding phrase;
* following phrase;
* table number;
* paragraph beginning;
* document region;
* occurrence number.

The route MUST NOT ask the reader to guess among materially different hits.

When the route intentionally uses more than one occurrence, it MUST declare a cross-context landing set under `HANDHOLD-024`.

An intentional landing set MUST NOT be treated as an accidental duplicate or silently reduced to one preferred hit.

## 10. Cross-Context Landing Sets

### HANDHOLD-024

A cross-context landing set is an intentional handhold in which one exact canonical locator opens two or more bounded occurrences within the same identified source artifact.

The occurrences MAY belong to different internal document domains, such as:

* a governing worksheet and a supporting technical memorandum;
* an environmental review and a judicial discussion of that review;
* a policy statement and an implementation record;
* an original statement and a later quotation, correction, challenge, or interpretation.

The repeated string is not itself the observation.

The route observes the relationship among the occurrences.

A cross-context landing-set record MUST include:

* one exact source identity;
* one canonical search string or locator;
* a declared expected occurrence count;
* an independently addressable record for each occurrence;
* the domain of each occurrence;
* the internal document role of each occurrence;
* the speaker, issuer, or authority role where visible;
* the local function of the phrase in that occurrence;
* a bounded nearby reading area for each occurrence;
* a declared relationship type;
* a comparison movement;
* a non-merger boundary;
* a forward instruction;
* a return instruction;
* observed hit behavior;
* verification status and limitations.

The relationship type MAY be:

* repetition;
* quotation;
* incorporation;
* interpretation;
* challenge;
* legal review;
* correction;
* contradiction;
* implementation;
* another explicitly declared relationship.

The written route MUST move through the landing set one occurrence at a time.

It MUST ask the reader to identify the local domain and document role before comparing occurrences.

The comparison movement SHOULD ask:

* What wording remains stable?
* What is added?
* What is omitted?
* Who is speaking or issuing the statement here?
* Has the authority or procedural role changed?
* Has the function of the phrase changed?
* Does the second occurrence repeat, quote, interpret, challenge, correct, govern, or implement the first?

The route MUST preserve a non-merger boundary.

It MUST NOT flatten materially different occurrences into a statement that the source merely “says the same thing twice.”

It MUST NOT treat repetition as proof of:

* truth;
* authority;
* agreement;
* causation;
* legal effect;
* implementation;
* evidentiary weight.

A cross-context landing passes only when the walker can:

1. reach every declared occurrence;
2. identify the domain of each occurrence;
3. identify the document role of each occurrence;
4. describe the relationship among them;
5. preserve meaningful differences;
6. avoid unsupported synthesis or promotion;
7. repeat the movement during the Return Walk.

An AI-guided route MAY discuss the occurrences conversationally.

A written or human-only guide MUST provide equivalent structure by naming:

* the expected occurrence count;
* the route to each occurrence;
* the local context to inspect;
* the comparison questions;
* the non-merger boundary;
* the stop condition.

If the observed occurrence count differs from the declared count, the route MUST stop.

It MUST NOT ignore an extra occurrence, collapse two occurrences into one, or invent a missing context.

A record MAY express the structure as:

```yaml
landing:
  canonical_search_string: exact repeated phrase
  expected_hit_behavior: cross_context_landing_set
  expected_occurrences: 2

  occurrences:
    - occurrence: 1
      page_or_region: PDF page 11
      domain: federal_environmental_review
      document_role: FTA_DCE_worksheet
      speaker_or_authority_role: project_sponsor_submission
      local_function: formal_project_description
      nearby_reading_area: current subsection

    - occurrence: 2
      page_or_region: PDF page 67
      domain: environmental_technical_analysis
      document_role: supporting_technical_memorandum
      speaker_or_authority_role: technical_support_record
      local_function: expanded_project_description
      nearby_reading_area: current subsection

  relationship:
    type: repetition_with_context_change
    comparison_movement:
      - identify each domain and document role
      - compare stable wording, additions, omissions, and authority
      - preserve differences without merging the contexts

  non_merger_boundary:
    - repetition does not establish independent confirmation
```

## 11. No-Hit Behavior

### HANDHOLD-008

When the canonical handhold cannot be found, the live walk MUST stop at that room.

The guide or AI companion MUST NOT:

* invent an alternate phrase;
* substitute a nearby source;
* use a different edition;
* silently use a readable companion;
* infer the intended neighborhood;
* continue from memory.

The failure SHOULD report:

* the file or source identity used;
* the expected handhold;
* the observed result;
* whether an approved companion exists;
* what review is required before continuing.

A builder MAY revise the handhold after inspecting the source and recording a versioned correction.

## 12. Nearby Reading Area

### HANDHOLD-009

Every landing MUST define a nearby reading area.

The area MAY be described by:

* the surrounding paragraph;
* the current section;
* the visible table row;
* the current page;
* the heading and following paragraphs;
* another bounded source neighborhood.

The reading area MUST be large enough to provide context.

It MUST remain small enough that the room does not become an unbounded document review.

The publication SHOULD tell the reader how far to look.

## 13. Observation Purpose

### HANDHOLD-010

Every handhold record MUST identify why the route lands there.

The purpose MUST be expressed as an observation function, not as a required conclusion.

Examples:

* notice the source boundary;
* inspect nearby design language;
* observe chronology;
* identify a visible relationship;
* locate the support gap;
* compare wording across two surfaces.

The observation purpose MUST remain compatible with the Route Question.

## 14. Mandatory Non-Claim

### HANDHOLD-011

Every landing MUST carry at least one non-claim.

The non-claim MUST address the interpretive pressure created by the landing.

Examples:

* access detail does not establish adequacy;
* chronology does not establish causation;
* authorization does not establish execution;
* ownership language does not establish responsibility;
* a readable companion does not replace the source.

Generic disclaimers MAY accompany a landing.

They MUST NOT replace a relevant local boundary.

## 15. Return Instruction

### HANDHOLD-012

Every handhold record MUST define the return action.

The return action MUST identify:

* the same source;
* the same locator;
* the confirmation expected.

A valid return instruction allows the reader to answer:

* Am I in the same file?
* Did I find the same phrase?
* Am I looking at the same neighborhood?
* Does the same boundary still apply?

## 16. Returnability Test

### HANDHOLD-013

A landing passes the returnability test only when an independent walker or declared verification process can:

1. identify the source from the published route;
2. obtain or open the intended artifact;
3. locate the canonical handhold;
4. distinguish the intended hit;
5. inspect the nearby reading area;
6. repeat the process during the Return Walk.

The test confirms route returnability.

It does not establish:

* source authenticity;
* source completeness;
* evidentiary authority;
* correct interpretation;
* domain adequacy.

## 17. Verification Modes

### HANDHOLD-014

Each handhold MUST declare one verification mode:

* `automated`;
* `manual`;
* `hybrid`;
* `blocked`.

### Automated

Used when stable tooling can verify phrase presence and expected hit behavior reliably.

### Manual

Used when a human must inspect the artifact directly.

### Hybrid

Used when automation confirms partial conditions and a human confirms the landing.

### Blocked

Used when the landing cannot presently be verified.

A `blocked` handhold MUST NOT be published as a verified active landing.

## 18. Verification Status

### HANDHOLD-015

Each handhold MUST declare one verification status:

* `verified`;
* `verified_with_limitations`;
* `pending_review`;
* `failed`;
* `blocked`.

`pending_review` is not verification.

`verified_with_limitations` MUST name the limitation.

A failed or blocked landing MUST prevent route activation unless the route explicitly demonstrates that failure as its bounded subject.

## 19. Verification Record

### HANDHOLD-016

A manual or hybrid verification record SHOULD include:

* verifier name or role;
* verification date;
* source filename;
* source checksum where available;
* canonical phrase;
* observed hit count;
* intended hit description;
* nearby reading area;
* companion used, if any;
* limitations;
* result.

Verification records MAY be stored in the sandbox manifest, handhold manifest, or a dedicated report.

## 20. PDF Sources

### HANDHOLD-017

A PDF being present does not mean its body text is reliably searchable.

For PDF sources, the builder MUST determine whether the landing is:

* searchable in the native PDF;
* searchable only in a particular viewer;
* available through an approved readable companion;
* manually locatable by page or visual feature;
* presently blocked.

The route MUST NOT claim automated phrase verification when extraction is unreliable.

A PDF handhold MAY use:

* exact phrase;
* page and phrase;
* heading and page;
* table label;
* visual locator;
* approved readable companion plus primary-source return.

The chosen method MUST remain inspectable.

## 21. Readable Companions

### HANDHOLD-018

A readable companion MAY support search or access when the primary source renders poorly.

The route MUST label the companion clearly.

The companion record MUST identify:

* the primary source;
* how the companion was produced;
* whether text may be incomplete;
* whether formatting changed;
* whether tables, images, footnotes, or attachments were lost;
* how to return to the primary source.

A hit in a readable companion is not automatically a verified hit in the primary source.

Where the walk lands first in a companion, the route MUST state what source return remains possible.

Detailed companion rules will be defined in `READABLE_COMPANION_SPEC.md`.

## 22. Source Substitution

### HANDHOLD-019

Source substitution is prohibited during an active walk unless the route explicitly defines an approved alternate.

An approved alternate MUST be recorded before publication.

It MUST identify:

* why the alternate is needed;
* its relationship to the primary source;
* its limitations;
* how return to the primary source is preserved;
* whether the route's activation level changes.

An AI companion MUST NOT create an alternate dynamically.

## 23. Source Versions

### HANDHOLD-020

When multiple editions or captures exist, the route MUST identify the intended version.

Version identity MAY use:

* publication date;
* retrieval date;
* document revision;
* checksum;
* archive timestamp;
* source-issued identifier.

A changed source version requires handhold re-verification.

If the canonical phrase moves or disappears, the route requires revision review.

## 24. Paths and Portability

### HANDHOLD-021

Public handhold records MUST use repository-relative paths or portable retrieval instructions.

They MUST NOT depend upon:

* local drive letters;
* private usernames;
* temporary directories;
* hidden caches;
* unrecorded network locations.

Path matching MUST be tested on case-sensitive and case-insensitive systems where practical.

Historical paths MAY be preserved in the project normalization ledger.

## 25. Source Rights and Publication State

### HANDHOLD-022

A handhold may identify a source that is not stored in the public repository.

The source-publication state MUST be recorded separately.

Permitted publication states may include:

* approved for repository;
* approved for release only;
* reference only;
* readable companion only;
* withheld;
* pending review.

A handhold's validity does not create redistribution permission.

When the source remains external, the route MUST provide lawful and practical retrieval information where possible.

## 26. Checksums

### HANDHOLD-023

A checksum SHOULD be recorded for included source artifacts and fixed readable companions.

A checksum confirms byte identity.

It does not establish:

* authenticity;
* authority;
* completeness;
* correct provenance;
* latest version;
* correct interpretation.

A changed checksum requires source-identity review.

## 27. Example Handhold Record

The following is an illustrative structure.

It does not establish the only permitted serialization.

```yaml
handhold_id: WALK_001_ROOM_03
route_id: WALK_001
forward_room_id: room_3
return_room_id: return_room_3

source:
  class: primary_source
  filename: example_source.pdf
  repository_path: Source_Files/example_source.pdf
  checksum: pending_review

landing:
  canonical_search_string: exact source phrase
  display_string: " exact source phrase "
  expected_hit_behavior: one_hit
  disambiguation: none
  nearby_reading_area: current paragraph and section heading

observation:
  purpose: inspect visible design language
  mandatory_non_claim:
    - design detail does not establish adequacy

return:
  instruction: reopen the same file and find the same phrase
  expected_confirmation: landing remains findable

verification:
  mode: manual
  status: pending_review
  verifier: unresolved
  date: unresolved
  limitations:
    - native PDF search behavior not yet confirmed
```

## 28. Handhold Validation Checklist

Before publication, verify:

* [ ] Handhold ID is stable.
* [ ] Route and room IDs are correct.
* [ ] Artifact class is explicit.
* [ ] Exact filename or retrieval identifier is present.
* [ ] Path is portable.
* [ ] Canonical search string is preserved exactly.
* [ ] Display form is distinguished from search form.
* [ ] Expected hit behavior is recorded.
* [ ] Ordinary multiple hits are disambiguated.
* [ ] Intentional landing sets are explicitly classified.
* [ ] Expected occurrence count is recorded for each landing set.
* [ ] Every landing-set occurrence has a bounded context record.
* [ ] Landing-set comparison movement and non-merger boundary are present.
* [ ] Nearby reading area is bounded.
* [ ] Observation purpose is local and non-conclusive.
* [ ] At least one relevant non-claim is attached.
* [ ] Return instruction uses the same source and locator.
* [ ] Verification mode is declared.
* [ ] Verification status is declared.
* [ ] Source version is identifiable.
* [ ] Companion status is clear.
* [ ] Publication state is recorded separately.
* [ ] Forward and return records match.
* [ ] Forward and return landing-set behavior match where applicable.

## 29. Failure Response

When a landing fails, the route SHOULD say plainly:

> I cannot locate the required landing for this walk. This route depends on source return, so I will not substitute or infer around the missing source contact.

The wording MAY vary.

The behavior MUST remain the same:

* report;
* stop;
* preserve the gap;
* await review.

## 30. Held Line

A handhold does not tell the reader what the source means.

It gives the reader a reliable place to stand.

No source return.

No claim.
