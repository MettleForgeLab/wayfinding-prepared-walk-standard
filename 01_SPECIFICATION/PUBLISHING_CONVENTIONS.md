# Prepared Walk Publishing Conventions

**Status:** Working Draft v0.1  
**Artifact class:** Normative specification  
**Parent standard:** `PREPARED_WALK_STANDARD.md`  
**Related specifications:** `ROOM_ANATOMY.md`, `SOURCE_HANDHOLD_SPEC.md`, `BOUNDARY_CHARTER_SPEC.md`, `READABLE_COMPANION_SPEC.md`  
**Scope:** Reader-facing layout, typography, visual hierarchy, spacing, responsive behavior, print behavior, accessibility, asset handling, and static publication integrity

## 1. Purpose

A Prepared Walk publication should make careful movement through evidence easier without making the guide appear more authoritative than the source.

Publishing conventions support:

- orientation;
- source contact;
- room rhythm;
- handhold visibility;
- boundary recognition;
- stopping behavior;
- returnability;
- accessibility;
- calm reading;
- stable rendering;
- inspectable publication.

The publication surface is part of the route.

It must help the reader understand:

- where they are;
- what to open;
- what to find;
- where to look;
- what boundary applies;
- whether to continue;
- how to return.

Visual design may support trust.

It must not manufacture authority.

## 2. Normative Language

This specification uses **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** as defined in `PREPARED_WALK_STANDARD.md`.

A publication may use many visual styles and still conform.

Conformance depends upon whether the required route functions remain:

- visible;
- usable;
- distinguishable;
- accessible;
- portable;
- stable;
- source-returnable.

Conformance does not require copying the appearance of Prepared Walk No. 001.

## 3. Governing Principle

### PUBLISH-001

The publication MUST preserve this distinction:

> The page is not the authority.  
> The source is.

The reader-facing design MUST NOT imply that:

- visual polish establishes truth;
- branding establishes legitimacy;
- typography establishes authority;
- a rendered page replaces a source;
- an interface decision becomes an evidentiary conclusion;
- GitHub Pages becomes the canonical evidence surface;
- the guide knows more than the source permits.

## 4. Form and Style

### PUBLISH-002

The Prepared Walk standard governs publication function, not one mandatory visual identity.

A conforming publication MAY use:

- HTML;
- Markdown;
- PDF;
- print;
- accessible web formats;
- another stable reader-facing medium.

The medium MUST preserve the required architecture and room functions.

A publisher MAY establish a house style.

House style MUST NOT weaken:

- source identity;
- handhold usability;
- boundary visibility;
- Gate visibility;
- forward-to-return correspondence;
- human-only completion;
- accessibility;
- inspectability.

## 5. Reader Priority

### PUBLISH-003

Publication decisions SHOULD prioritize the reader’s ability to complete the walk over decorative complexity.

The design SHOULD make the next action visible.

The reader SHOULD NOT need to infer:

- which file to open;
- which phrase to search;
- which text is a boundary;
- whether a surface is primary or derivative;
- whether the Gate has been reached;
- whether the route is moving forward or returning.

The page SHOULD reduce navigational burden without replacing source contact.

## 6. Required Visual Distinctions

### PUBLISH-004

The publication MUST distinguish the following functional classes:

- document title;
- major route section;
- room identifier;
- room location;
- source filename;
- handhold;
- observation prompt;
- boundary;
- return instruction;
- Gate;
- Turn Around;
- return room;
- Bounded Close;
- readable companion notice where applicable.

The distinctions MAY be created through:

- heading level;
- spacing;
- borders;
- typeface;
- weight;
- size;
- alignment;
- background treatment;
- icons;
- labels;
- another accessible method.

Color alone MUST NOT be the only means of distinction.

## 7. Reading Width

### PUBLISH-005

Long-form Prepared Walk text SHOULD use a bounded reading width.

A web publication SHOULD normally keep the main reading column within a comfortable measure.

Recommended maximum width is approximately:

```text
42rem to 52rem
```

A wider layout MAY be used when:

- tables require it;
- maps require it;
- side-by-side comparison is part of the route;
- accessibility requires another arrangement.

The main route MUST remain readable without excessive horizontal scanning.

## 8. Page Background and Contrast

### PUBLISH-006

Text and functional controls MUST maintain sufficient contrast against their background.

The publication SHOULD use a quiet background that supports long reading.

Decorative textures, gradients, images, or animations MUST NOT reduce:

- text legibility;
- boundary visibility;
- handhold selection;
- source identity;
- print usability.

The design SHOULD remain usable in:

- normal display mode;
- high-contrast settings where practical;
- print;
- grayscale;
- reduced-motion environments.

## 9. Typography

### PUBLISH-007

Typography SHOULD support distinction between:

- narrative guidance;
- source identity;
- handhold text;
- route labels;
- boundaries;
- machine-readable records.

Recommended functional treatment includes:

- readable serif or sans-serif body text;
- consistent heading family;
- monospace for filenames, paths, identifiers, and code-like records;
- sufficient line height;
- sufficient paragraph spacing.

A publication MUST NOT rely on an uncommon font that prevents usable rendering when the font fails to load.

Fallback fonts SHOULD be declared.

## 10. Body Text

Body text SHOULD be:

- large enough for sustained reading;
- spaced generously enough to avoid visual compression;
- left aligned in normal prose;
- divided into short, readable paragraphs;
- free from unnecessary full justification.

Recommended web body size is approximately:

```text
1rem to 1.15rem
```

Recommended line height is approximately:

```text
1.5 to 1.75
```

These values are guidance, not mandatory measurements.

## 11. Heading Structure

### PUBLISH-008

Heading levels MUST reflect document structure.

A publication SHOULD use:

- one document-level title;
- major section headings for architecture;
- room-level headings for room identity;
- subheadings for room functions.

Heading levels MUST NOT be chosen solely for visual appearance.

The order SHOULD remain navigable by:

- screen reader;
- keyboard;
- document outline;
- table of contents;
- browser navigation.

## 12. Cover

### PUBLISH-009

The Cover MUST identify:

- the walk title;
- the artifact as a Prepared Walk;
- the walk level or activation level where applicable;
- the project or publisher;
- the source-authority boundary.

The Cover MAY contain:

- a logo;
- a short subtitle;
- a route classification;
- a restrained visual mark.

The Cover MUST NOT:

- resemble an official agency determination unless it is one;
- imitate legal certification;
- imply source endorsement;
- use seals or badges as authority signals;
- obscure the source-authority boundary.

A long-scrolling web publication MAY give the Cover substantial vertical space.

That space SHOULD prepare attention rather than delay access unnecessarily.

## 13. Logo and Branding

### PUBLISH-010

Branding MAY identify the publisher or project.

Branding MUST remain subordinate to:

- route identity;
- source identity;
- boundary language;
- reader action.

A logo MUST have appropriate alternative text when informative.

A purely decorative logo SHOULD use empty alternative text.

Publication rights for visual assets MUST be confirmed separately.

Branding MUST NOT imply ownership of third-party source material.

## 14. Trailhead

### PUBLISH-011

The Trailhead SHOULD be visually distinct from ordinary rooms.

It SHOULD establish:

- use posture;
- packet boundary;
- permitted movement;
- source proximity;
- pause permission;
- the held line.

The Trailhead SHOULD feel like entry into the route.

It MUST NOT visually resemble a conclusion or executive summary.

## 15. Route Question

### PUBLISH-012

The Route Question MUST be easy to locate and read.

It SHOULD appear as a standalone section.

It MAY receive typographic emphasis.

That emphasis MUST NOT make it appear to contain the answer.

The Route Question SHOULD remain visually connected to the Boundary Charter that follows.

## 16. Boundary Charter

### PUBLISH-013

The Boundary Charter MUST be visible before the Forward Walk.

Its presentation SHOULD allow the reader to scan the active distinctions.

The charter MAY use:

- a list;
- a dedicated panel;
- short paragraphs;
- another readable structure.

The charter SHOULD NOT be compressed into fine print.

It MUST NOT appear only in a footer, modal, hidden disclosure, or separate builder document.

## 17. Room Rhythm

### PUBLISH-014

Forward rooms SHOULD use consistent internal proportions and heading order.

The repeated shape should help the reader learn the movement:

```text
Stand Here
Open
Find
Look Around
Carry This Boundary
Return Before Moving On
```

Consistency SHOULD reduce cognitive load.

Room design MUST still accommodate:

- different source types;
- different handhold lengths;
- accessibility needs;
- tables or visual landings;
- Gate behavior.

A room MUST NOT be forced into a visual template that hides necessary source-specific information.

## 18. Room Separation

### PUBLISH-015

Each room SHOULD have enough visual separation that the reader can feel the transition between source surfaces.

Separation MAY use:

- vertical space;
- a rule;
- a heading;
- a subtle background change;
- another restrained marker.

Rooms SHOULD NOT visually collapse into one uninterrupted block.

Room separation MUST NOT imply that rooms are evidentiary silos.

## 19. Room Identifier

The room number or stable identifier SHOULD appear near the beginning of the room.

It SHOULD be visually subordinate to the room’s source-surface name.

Room numbering MUST NOT imply:

- importance;
- evidence strength;
- authority;
- confidence rank.

Forward-room and return-room identifiers MUST remain distinguishable.

## 20. Stand Here

### PUBLISH-016

`Stand Here` SHOULD be the first functional prompt visible inside a room.

The current location or surface name SHOULD receive clear emphasis.

The publication SHOULD help the reader understand:

- where they are;
- what kind of surface they are entering;
- what posture to take.

`Stand Here` MUST NOT visually overwhelm the source filename or handhold.

## 21. Source Filename

### PUBLISH-017

The source filename or retrieval identifier MUST be displayed exactly.

Filenames SHOULD appear in monospace.

The display MUST preserve:

- capitalization;
- spaces;
- punctuation;
- extension;
- Unicode characters;
- derivative markers.

Long filenames MUST wrap without being truncated or hidden.

A publication MAY add a copy control.

The copied value MUST match the canonical repository-facing identity.

## 22. Paths

Repository-relative paths MAY be displayed when needed to distinguish artifacts.

Absolute local machine paths MUST NOT appear in public reader-facing material.

Paths SHOULD:

- wrap safely;
- remain selectable;
- remain distinguishable from prose;
- preserve exact characters.

A visually shortened path MAY be shown only when the complete canonical path remains available nearby.

## 23. Handhold Presentation

### PUBLISH-018

The `Find` handhold MUST be easy to select, copy, and search.

Recommended presentation includes:

- a dedicated block;
- generous interior spacing;
- clear quotation treatment;
- readable line wrapping;
- no decorative interruption.

The publication MAY display:

```text
“ exact landing phrase ”
```

with interior spacing for easier selection.

The canonical search string MUST remain separately defined when display spacing differs.

A handhold MUST NOT be:

- embedded inside an image;
- broken by decorative markup;
- split across unrelated elements;
- hidden behind interaction;
- replaced by a paraphrase.

## 24. Handhold Length

A long handhold SHOULD wrap naturally.

The design SHOULD avoid horizontal scrolling for ordinary phrases.

A publication MAY use a smaller type size for unusually long source language.

The handhold MUST remain comfortably readable and selectable.

## 25. Expected Hit Behavior

### PUBLISH-019

Expected hit behavior SHOULD appear near the handhold when disambiguation is required.

The publication MAY state:

- one expected hit;
- occurrence number;
- section heading;
- page;
- nearby phrase;
- manual locator.

The instruction SHOULD be short enough not to interrupt the room rhythm.

It MUST remain visible to a human-only walker.

## 26. Look Around

`Look Around` prompts SHOULD appear as normal prose or a restrained prompt list.

The design SHOULD leave visual room for observation.

It SHOULD NOT make the prompts appear to be source quotations unless they are quotations.

The source neighborhood should remain more prominent than the guide’s interpretation.

## 27. Boundary Presentation

### PUBLISH-020

`Carry This Boundary` MUST be visually distinguishable from observation prompts.

A boundary MAY use:

- a side rule;
- a bordered panel;
- a subtle background;
- a label;
- another accessible treatment.

The boundary treatment SHOULD remain consistent across rooms.

It MUST NOT resemble:

- an error alert unless an error occurred;
- a legal disclaimer in fine print;
- an agency determination;
- a warning so severe that it suppresses observation.

The boundary should feel like orientation.

## 28. Boundary Color

A publication MAY assign a threshold color to boundaries.

Prepared Walk No. 001 uses amber.

Amber is illustrative, not mandatory.

Any chosen color MUST:

- maintain sufficient contrast;
- remain distinguishable without color;
- be used consistently;
- avoid implying danger unless danger is intended.

## 29. Return Language

### PUBLISH-021

Return instructions SHOULD be visually recognizable across the route.

A publication MAY assign a consistent color or style to return language.

Prepared Walk No. 001 uses blue.

Blue is illustrative, not mandatory.

The return treatment MUST remain distinguishable in:

- grayscale;
- print;
- high-contrast settings;
- color-vision variation.

## 30. Return Before Moving On

The final instruction in each forward room SHOULD appear after the boundary with enough separation to mark completion of the room.

It SHOULD clearly identify:

- the same file;
- the same handhold;
- the required confirmation.

The return instruction MUST NOT be visually hidden beneath unrelated navigation or footnotes.

## 31. Gate

### PUBLISH-022

The Gate MUST be visibly recognizable as the supported edge.

It SHOULD preserve room anatomy while adding:

- a named gap;
- permitted movement;
- prohibited movement;
- stop condition;
- return preparation.

The Gate MAY use stronger threshold treatment than an ordinary room.

That treatment MUST NOT imply failure, wrongdoing, or alarm unless the route supports those meanings.

The Gate SHOULD make stopping feel intentional and usable.

## 32. Turn Around

### PUBLISH-023

The Turn Around SHOULD be visually and rhythmically distinct.

It MAY use:

- centered text;
- increased whitespace;
- a shorter section;
- a change in heading treatment;
- a clear transition phrase.

The Turn Around MUST state that:

- the supported edge has been reached;
- the route will reverse;
- no new argument will be introduced;
- the same landings will be used.

It MUST NOT look like a conclusion.

## 33. Return Walk

### PUBLISH-024

The Return Walk SHOULD be visually quieter than the Forward Walk.

A quieter return architecture MAY use:

- reduced heading size;
- less explanatory prose;
- softer borders;
- compressed boundary wording;
- smaller room spacing;
- restrained color.

The return MUST remain fully usable.

Quieter MUST NOT mean:

- hidden;
- low contrast;
- incomplete;
- visually dismissive;
- inaccessible.

The reader must still be able to identify:

- source;
- handhold;
- confirmation;
- boundary;
- return result.

## 34. Forward-to-Return Correspondence

The visual system SHOULD help the reader recognize which return room corresponds to which forward room.

Methods MAY include:

- matching room numbers;
- direct labels;
- links;
- anchors;
- repeated source names;
- another stable crosswalk.

Correspondence MUST NOT depend only on color.

## 35. Bounded Close

### PUBLISH-025

The Bounded Close SHOULD receive enough visual space to slow the reader.

It MUST distinguish:

- what was touched;
- what became visible;
- what was not established;
- what gaps remain;
- whether return succeeded.

The close MAY use a prominent final line.

That prominence MUST NOT make the final line appear to be an evidentiary conclusion.

The Bounded Close SHOULD leave the source, not the guide, as the stable object.

## 36. Held Lines and Seals

A Prepared Walk MAY include:

- held lines;
- seals;
- symbols;
- closing marks;
- brief ritual language.

These elements MAY support memory, rhythm, or transition.

They MUST NOT:

- replace structural labels;
- replace a boundary;
- imply certification;
- imply official endorsement;
- obscure the close;
- become required for understanding.

Symbols must never replace structure.

## 37. Readable Companion Notice

### PUBLISH-026

When a room uses a readable companion, derivative status MUST be visible.

The publication MUST make clear:

- companion filename;
- primary-source identity;
- companion class;
- verification surface;
- known limitations;
- source-return status.

The companion notice MUST NOT be hidden only in a manifest.

A compact room-level label MAY link to a fuller companion record.

## 38. Source and Support Labels

The publication SHOULD visibly distinguish:

- primary source;
- source HTML;
- readable companion;
- support note;
- route manifest;
- packet boundary;
- gap record;
- Potent or route-control artifact.

The distinction MAY use labels such as:

```text
Primary source
Readable companion
Support artifact
Route control
```

A support artifact MUST NOT be styled as though it were primary evidence.

## 39. Navigation Rail or Table of Contents

### PUBLISH-027

A long publication MAY include a navigation rail or table of contents.

Navigation SHOULD:

- reflect document structure;
- use descriptive labels;
- preserve reading order;
- support keyboard use;
- remain usable on small screens.

Navigation MUST NOT:

- skip required route sections;
- make rooms appear optional when they are required;
- reorder the route;
- create the impression that jumping directly to the close completes the walk.

A reader MAY navigate freely.

The publication MUST still make the intended route order visible.

### Progressive Enhancement Boundary

Sticky navigation rails, current-location indicators, corpus panels, and similar interface controls are progressive enhancements.

They MAY be added when useful.

They MUST remain detachable from the central route.

The publication MUST remain complete, navigable, and usable by a human reader when an enhancement is:

- absent;
- disabled;
- unsupported;
- collapsed on a narrow screen;
- omitted from print;
- unavailable because custom styling or scripting failed.

Omission of these controls from an initial specimen MAY be intentional and MUST NOT be treated as a structural defect when the central document remains fully usable.

A later enhancement MUST NOT alter:

- route order;
- required architecture;
- source identity;
- handholds;
- boundaries;
- Gate behavior;
- forward-to-return correspondence;
- the Bounded Close.

Progressive enhancement may reduce navigational burden.

It does not become part of the route’s authority or meaning.

## 40. Internal Links

Internal links MAY connect:

- table of contents to sections;
- forward rooms to return rooms;
- companion notices to manifests;
- source identifiers to retrieval instructions;
- closeout statements to route records.

Links MUST resolve.

Link text SHOULD identify the destination.

Avoid vague text such as:

```text
click here
```

where a descriptive label is practical.

## 41. External Links

External source links MUST be treated as retrieval surfaces, not evidence guarantees.

The publication SHOULD identify:

- destination;
- source custodian;
- retrieval date where relevant;
- instability or archive status where known.

A broken external link MUST NOT silently redirect the reader to a different source.

A source manifest SHOULD preserve enough identity to report link failure.

## 42. HTML Structure

### PUBLISH-028

A web Prepared Walk SHOULD use semantic HTML.

Recommended elements include:

- `<main>`;
- `<article>`;
- `<section>`;
- `<nav>`;
- ordered heading levels;
- descriptive links;
- meaningful lists;
- appropriate table markup.

Functional content SHOULD remain available without client-side scripting.

JavaScript MAY enhance the experience.

JavaScript MUST NOT be required to reveal:

- filenames;
- handholds;
- boundaries;
- Gate conditions;
- return instructions;
- the Bounded Close.

## 43. IDs and Anchors

Every major section and room SHOULD have a stable anchor identifier.

Anchor IDs SHOULD:

- be unique;
- remain predictable;
- avoid private information;
- survive non-behavioral revisions where practical.

A changed anchor affecting external references SHOULD be treated as a publication-path change.

## 44. CSS and Styling

Styles SHOULD be kept separate from source meaning.

CSS classes MAY encode publication roles such as:

```text
room
handhold
boundary
return-note
gate
turn
return-room
close
```

Class names SHOULD describe function rather than evidence meaning.

A class such as `proof` or `truth` SHOULD NOT be used merely for visual emphasis.

The page MUST remain intelligible if custom CSS fails.

## 45. Static Publication

### PUBLISH-029

A Prepared Walk SHOULD be publishable as a static artifact.

Static publication supports:

- versioning;
- offline review;
- archive capture;
- source inspection;
- GitHub Pages;
- portability;
- reduced runtime dependency.

A static artifact MUST preserve all required reader-facing route controls.

Dynamic features MAY be added.

They MUST NOT become necessary for basic completion.

## 46. GitHub Repository View

The versioned repository file is the inspectable publication object.

GitHub’s file viewer MAY not reproduce the intended reading experience.

The repository SHOULD provide:

- the raw artifact;
- a rendered access path where useful;
- clear asset placement;
- visible version identity.

The repository view does not become the source merely because it is versioned.

## 47. GitHub Pages

### PUBLISH-030

GitHub Pages MAY provide the human reading surface.

Pages deployment MUST preserve a visible path back to:

- the versioned repository artifact;
- the repository version or release;
- the source manifest;
- the relevant publication boundary.

Pages deployment MUST NOT silently alter:

- room order;
- filenames;
- handholds;
- boundary language;
- Gate behavior;
- return sequence;
- source-companion labels;
- Bounded Close.

A Pages build is an access transformation.

It is not a new interpretation layer.

## 48. Asset Paths

Images, stylesheets, scripts, downloadable files, and internal links MUST use portable paths.

Public artifacts MUST NOT depend on:

- local drive letters;
- private usernames;
- temporary directories;
- unrecorded network shares;
- editor preview paths.

Relative paths SHOULD be tested from the actual publication location.

Moving an HTML file may require asset-path review.

## 49. Asset Integrity

Fixed publication assets SHOULD have:

- stable filenames;
- declared ownership or rights status;
- checksums where appropriate;
- recorded relationships to the publication.

A missing decorative asset MAY allow the walk to continue if no route function is lost.

A missing functional asset MUST stop publication or reduce the declared conformance level.

## 50. Images

Images MUST include appropriate alternative text.

Alternative text SHOULD reflect function.

Examples:

- an informative route diagram requires description;
- a decorative logo may use empty alternative text;
- a source map requires enough description to preserve the relevant landing or a primary-source return pathway.

An image MUST NOT be the only place where a handhold, boundary, or required instruction appears.

## 51. Tables

Tables SHOULD use semantic headers and logical reading order.

A table MAY support:

- route manifests;
- correspondence records;
- validation results;
- source inventories.

Tables MUST remain usable on narrow screens.

A horizontal-scroll container MAY be used when unavoidable.

The reader MUST still be able to understand the table’s role and source status.

## 52. Responsive Behavior

### PUBLISH-031

A web Prepared Walk MUST remain usable on common narrow and wide screens.

Responsive behavior SHOULD preserve:

- reading order;
- heading hierarchy;
- filename visibility;
- handhold selection;
- boundary visibility;
- navigation access;
- return-room correspondence.

A side navigation rail MAY become a top or inline navigation surface on narrow screens.

Responsive rearrangement MUST NOT reorder the route.

## 53. Print Behavior

### PUBLISH-032

A Prepared Walk SHOULD support printing or PDF export where practical.

Print treatment SHOULD preserve:

- document title;
- section order;
- room boundaries;
- filenames;
- handholds;
- route-wide boundaries;
- Gate;
- return sequence;
- page references or URLs where needed.

Interactive-only controls SHOULD have printable equivalents.

Print styles SHOULD avoid:

- clipping filenames;
- splitting handhold blocks unnecessarily;
- hiding boundaries;
- removing source labels;
- relying on background colors alone.

A printed copy remains a publication surface.

It is not the source.

## 54. Page Breaks

When print is supported, the publisher SHOULD reduce disruptive page breaks inside:

- filenames;
- handholds;
- boundary panels;
- compact return rooms;
- companion notices.

A room MAY span pages.

Its internal order must remain clear.

## 55. Accessibility

### PUBLISH-033

A Prepared Walk MUST be designed for practical accessibility.

The publication SHOULD support:

- keyboard navigation;
- visible focus;
- semantic headings;
- sufficient contrast;
- scalable text;
- descriptive links;
- text alternatives;
- clear language;
- screen-reader order;
- non-color distinctions;
- reduced motion.

Accessibility is part of route usability.

It is not an optional decorative enhancement.

## 56. Keyboard and Focus

Interactive elements MUST be keyboard accessible.

Focus order MUST follow the route’s reading order.

Skip links SHOULD be provided for long navigation structures.

Focus styling MUST remain visible.

A keyboard user MUST be able to reach:

- source links;
- copy controls;
- room anchors;
- return links;
- navigation.

## 57. Motion

Animations and transitions SHOULD be restrained.

Motion MUST NOT be required to understand:

- entry;
- room sequence;
- Gate;
- turn-around;
- return;
- close.

The publication SHOULD respect reduced-motion preferences.

Auto-scrolling MUST NOT override reader control.

## 58. Language

Reader-facing language SHOULD remain:

- calm;
- direct;
- specific;
- bounded;
- non-punitive;
- source-attached.

Publication copy SHOULD avoid:

- inflated authority language;
- unsupported certainty;
- artificial urgency;
- unnecessary technical density;
- promotional claims that outrun the standard.

A careful tone does not by itself establish reliability.

The structure must remain inspectable.

## 59. Localization

A Prepared Walk MAY be translated.

Translation MUST preserve:

- room function;
- route order;
- source identity;
- canonical handhold;
- boundary meaning;
- Gate behavior;
- return sequence.

The translated handhold display MUST NOT replace the canonical source-language search string unless the source itself is translated and separately identified.

A translated publication SHOULD preserve both:

- source-language handhold;
- reader-language guidance.

## 60. File Naming

Reader-facing publication files SHOULD use stable, portable names.

Names SHOULD avoid unnecessary ambiguity.

A project MAY preserve historical filenames.

Historical naming drift SHOULD be recorded before normalization.

Changing a publication filename requires review of:

- internal links;
- asset paths;
- Pages paths;
- release records;
- external references;
- manifests.

## 61. Character Encoding

### PUBLISH-034

Text publication files SHOULD use UTF-8.

Encoding MUST be tested for:

- arrows;
- apostrophes;
- quotation marks;
- dashes;
- symbols;
- non-English text.

Mojibake or replacement characters MUST be treated as publication defects when they alter reader-facing content.

A console display issue SHOULD be distinguished from actual file corruption before editing.

## 62. Markdown Fences

Markdown code fences MUST be balanced.

Example blocks SHOULD use an appropriate language label when useful.

A code fence MUST NOT accidentally absorb following normative content.

Publication review SHOULD detect:

- unclosed fences;
- mismatched fence lengths;
- command residue;
- copied terminal prompts;
- editor instructions;
- accidental wrapper text.

## 63. Command and Builder Residue

### PUBLISH-035

Normative and reader-facing files MUST NOT contain unintended:

- PowerShell commands;
- shell prompts;
- verification scripts;
- “Success looks like” instructions;
- artifact-writing wrappers;
- assistant-to-user handoff text;
- local temporary paths.

Builder residue is a publication defect.

Intended examples of commands or scripts MUST be labeled clearly as examples.

## 64. No Ornamental Authority Signals

### PUBLISH-036

A Prepared Walk MUST NOT use design features that imply unearned authority.

Examples include:

- certification badges without certification;
- official-looking seals without official status;
- “verified truth” indicators not supported by a defined process;
- confidence meters presented as evidence;
- legal-document styling used to imply legal force;
- agency-like branding that creates source confusion.

A publisher’s mark may identify authorship.

It must not imply source endorsement.

## 65. Guide Quieting

### PUBLISH-037

The publication SHOULD become quieter as the reader gains source contact.

This MAY appear through:

- shorter return rooms;
- reduced explanatory prose;
- less visual emphasis on the guide;
- stronger source labels;
- simpler confirmation prompts.

Guide quieting MUST NOT remove required safeguards.

The reader should need the guide less.

The route controls must remain available.

## 66. Human-Only Completion

A human-only walker MUST be able to use the publication without:

- hidden prompts;
- model memory;
- conversational inference;
- inaccessible builder files;
- proprietary interface behavior.

Every consequential instruction must appear in the publication or its openly identified companion materials.

The analog publication is a complete implementation.

## 67. AI-Guided Completion

An AI-guided interface MAY present the route conversationally.

The AI presentation SHOULD preserve the same publication functions:

- current room;
- exact file;
- exact handhold;
- local observation;
- active boundary;
- Gate;
- return;
- close.

Conversational variation MUST NOT change the route’s consequential content.

The static publication remains an inspectable comparison surface.

## 68. Publication Failure Conditions

A publication fails review when:

- required architecture is hidden;
- source filenames are truncated or altered;
- handholds cannot be selected or read;
- boundaries are visually obscure;
- color is the only functional distinction;
- the Gate is not recognizable;
- return rooms cannot be matched to forward rooms;
- readable companions are unlabeled;
- asset paths fail;
- local machine paths remain;
- heading structure is broken;
- Markdown fences are unbalanced;
- builder residue remains;
- encoding corruption alters content;
- mobile or print behavior removes required controls;
- the page implies authority over the source.

A failure MUST be corrected or recorded as a limitation before publication.

## 69. Publication Validation Checklist

Before publication, verify:

- [ ] The title and artifact class are visible.
- [ ] The source-authority boundary appears on entry.
- [ ] Major architecture sections are distinguishable.
- [ ] Heading order is semantic.
- [ ] Room rhythm is consistent.
- [ ] Filenames are exact and readable.
- [ ] Long filenames wrap safely.
- [ ] Handholds are selectable.
- [ ] Display strings remain distinguishable from canonical search strings.
- [ ] Expected hit behavior is visible where needed.
- [ ] Boundaries are clearly presented.
- [ ] Boundaries do not rely only on color.
- [ ] The Gate is recognizable.
- [ ] Turn Around is distinct from the close.
- [ ] Return rooms are quieter but fully usable.
- [ ] Forward-to-return correspondence is visible.
- [ ] Readable companions are labeled.
- [ ] Source and support artifacts are distinguishable.
- [ ] Internal links resolve.
- [ ] External retrieval links are identified.
- [ ] Asset paths resolve from the publication location.
- [ ] No private local paths remain.
- [ ] UTF-8 characters render correctly.
- [ ] Markdown fences are balanced.
- [ ] No command or builder residue remains.
- [ ] The publication works without JavaScript.
- [ ] The route remains usable on a narrow screen.
- [ ] The route remains intelligible in print.
- [ ] Keyboard navigation is usable.
- [ ] Focus is visible.
- [ ] Contrast is sufficient.
- [ ] Images have appropriate alternatives.
- [ ] Required content does not depend on images.
- [ ] Reduced-motion preferences are respected.
- [ ] Branding does not imply source endorsement.
- [ ] The human-only route is complete.
- [ ] AI guidance remains optional.
- [ ] The guide becomes quieter without removing safeguards.

## 70. Relationship to Prepared Walk No. 001

Prepared Walk No. 001 demonstrates one publication treatment.

It uses:

- a paper-toned background;
- steel body text;
- blue orientation and return language;
- amber thresholds and major headings;
- generous vertical spacing;
- monospace source filenames;
- bordered handholds;
- visible boundary panels;
- quieter return rooms;
- a restrained closing seal.

Those choices are illustrative.

They are not mandatory.

Future Prepared Walks may use another visual system when the required functions remain visible and inspectable.

## 71. Relationship to Other Specification Files

This file governs publication treatment.

Related requirements are located in:

- `PREPARED_WALK_STANDARD.md` for complete architecture;
- `ROOM_ANATOMY.md` for room function;
- `SOURCE_HANDHOLD_SPEC.md` for landing identity and search behavior;
- `BOUNDARY_CHARTER_SPEC.md` for boundary meaning;
- `READABLE_COMPANION_SPEC.md` for derivative source surfaces;
- `CONFORMANCE.md` for conformance classifications;
- `PREPARED_WALK_VALIDATION.md` for complete pre-publication review.

Visual design MUST implement those requirements.

It must not redefine them.

## 72. Held Line

The publication should make the next step visible.

It should not make the guide look like the source.

Clear room.

Clear handhold.

Clear boundary.

Clear return.