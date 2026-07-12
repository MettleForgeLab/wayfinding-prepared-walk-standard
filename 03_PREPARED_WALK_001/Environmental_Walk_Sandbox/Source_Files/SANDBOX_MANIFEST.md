# Environmental Walk Sandbox Manifest

**Status:** Working draft — pending artifact-specific publication review  
**Artifact class:** `potent_or_route_control`  
**Route:** Prepared Walk No. 001 — Environmental Review  
**Scope:** Public source-return manifest for the Environmental Walk sandbox  
**Prepared:** 2026-07-11

## Purpose

This manifest gives a public reader practical return paths to the source surfaces used by the Environmental Walk.

It records:

- source identity;
- publication treatment;
- external retrieval location;
- checksum;
- exact route handhold;
- page or occurrence guidance;
- known return limits.

The third-party source PDFs remain external.

This manifest is not a source, a readable companion, or evidence interpretation.

A checksum confirms byte agreement with the reviewed file.

It does not establish source authority, authenticity, completeness, or correct interpretation.

## How to Use This Manifest

1. Identify the source record used by the room.
2. Open the declared external retrieval surface or approved readable companion.
3. Confirm the filename or title.
4. Search the exact handhold.
5. Use the recorded page and occurrence guidance.
6. Read the nearby bounded area.
7. Return to this manifest before moving to the next room.

When an external return is marked incomplete, stop at that boundary rather than substituting memory or another document.

## Publication Summary

| Ledger ID | Route role | Publication state | Repository treatment | External return |
|---|---|---|---|---|
| `SP-ENV-001` | Room 1 cultural-resource landing | `reference_only` | PDF remains external | ready |
| `SP-ENV-002` | Room 2 DNS landing | `readable_companion_only` | derivative companion may travel after its conditions are satisfied | companion-level return available; primary-source return incomplete |
| `SP-ENV-003` | Rooms 3 and 4 site-access and interim-condition landings | `reference_only` | PDF remains external | ready |
| `SP-ENV-004` | Room 5 aquifer and stormwater landing | `reference_only` | PDF remains external | ready, with restricted-content boundary |

## SP-ENV-001 — I-405 BRT SEPA Environmental Checklist PDF

- **Canonical identifier:** `env-sepa-checklist`
- **Artifact class:** `third_party_primary_source`
- **Reviewed filename:** `0000-00-00__SoundTransit__SEPA_Checklist__I_405_BRT_SEPA_Checklist.source.pdf`
- **Source title:** I-405 Bus Rapid Transit SEPA Environmental Checklist
- **Publisher:** Sound Transit; prepared by WSP USA and ESA
- **Publication state:** `reference_only`
- **Official retrieval URL:** `https://www.soundtransit.org/sites/default/files/documents/i405-brt-sepa-checklist.pdf`
- **Reviewed file size:** `6558365 bytes`
- **Reviewed checksum:** `SHA-256 88b8f6d17e6f5b79d2ddd812dd801057c59706a6b98d48292ecf13ee34f53e1a`
- **Page count:** `184`
- **Route role:** Forward Room 1 and Return Room 1
- **Exact handhold:** `Seven known ethnographic place names were identified within the vicinity`
- **Expected occurrence behavior:** one logical occurrence; the sentence wraps across adjacent text lines
- **Locator:** PDF page `111`, printed page `98`
- **Nearby reading area:** the cultural-resources discussion surrounding the handhold
- **Return status:** external primary-source return available
- **Repository boundary:** do not store or distribute the PDF in ordinary Git history for the first release

## SP-ENV-002 — I-405 BRT SEPA DNS Readable Companion

- **Canonical identifier:** `env-sepa-dns-readable`
- **Artifact class:** `readable_companion`
- **Reviewed filename:** `0000-00-00__SoundTransit__Environmental_Index__I_405_BRT_SEPA_DNS.html`
- **Displayed title:** I-405 Bus Rapid Transit SEPA DNS
- **Companion publisher:** Mettle Forge Lab
- **Underlying source publisher:** Sound Transit
- **Publication state:** `readable_companion_only`
- **Underlying source page:** `https://www.soundtransit.org/get-to-know-us/documents-reports/i-405-bus-rapid-transit-sepa-dns`
- **Reviewed companion size:** `6135 bytes`
- **Reviewed companion checksum:** `SHA-256 e203abfcfe9053157f3505429e25ff302240370755c221e1a281379e32a805f7`
- **Route role:** Forward Room 2 and Return Room 2
- **Exact handhold:** `does not have a probable significant adverse impact on the environment`
- **Expected occurrence behavior:** one exact occurrence in the reviewed companion
- **Companion classification:** project-constructed derivative reading surface
- **Return status:** companion-level return available; primary DNS PDF and preserved raw HTML return remain incomplete
- **Publication conditions before the companion travels:**
  - preserve the visible derivative label;
  - preserve the Sound Transit source URL;
  - state that the companion does not replace the raw HTML or DNS PDF;
  - resolve or explicitly bound the `9` root-relative links;
  - recalculate the checksum after any authorized edit;
  - complete final link, sensitivity, and rendering checks.
- **Repository boundary:** do not present the companion as the original DNS record

## SP-ENV-003 — South Renton NEPA DCE Part 1 PDF

- **Canonical identifier:** `env-nepa-dce-part-1`
- **Artifact class:** `third_party_primary_source`
- **Reviewed filename:** `2022-06-00__SoundTransit__NEPA_DCE__South_Renton_NEPA_DCE_Part_1.source.pdf`
- **Source title:** South Renton Transit Center NEPA DCE Part 1 of 2 June 2022
- **Publisher:** Sound Transit
- **Publication state:** `reference_only`
- **Official listing page:** `https://www.soundtransit.org/get-to-know-us/documents-reports/stride-s1-line-i-405-brt-south-renton-transit-center-sepa-0`
- **Official retrieval URL:** `https://www.soundtransit.org/sites/default/files/documents/stride-s1-south-renton-transit-center-nepa-dce-part1of2-202206.pdf`
- **Retrieval verification date:** `2026-07-11`
- **Reviewed file size:** `10523613 bytes`
- **Reviewed checksum:** `SHA-256 72a7730eae307472fea16aa70801bdb301fe6a6566270ef7dab2c8f7e378bce1`
- **Page count:** `661`

### Room 3 Handhold

- **Route role:** Forward Room 3 and Return Room 3
- **Exact handhold:** `The access from Lake Avenue S would not be restricted to right-in/right-out turns`
- **Expected occurrence behavior:** one logical occurrence
- **Locator:** PDF page `7`
- **Nearby reading area:** the full-build site-access description

### Room 4 Cross-Context Landing Set

- **Route role:** Forward Room 4 and Return Room 4
- **Exact handhold:** `the area of the north surface park-and-ride lot would be converted`
- **Expected occurrence behavior:** two intentional occurrences
- **Occurrence 1:** PDF page `11`, FTA DCE worksheet
- **Occurrence 2:** PDF page `67`, printed page `9`, supporting Environmental Technical Memorandum
- **Relationship:** repetition and incorporation of the same project condition across two internal document roles
- **Complete return requires:** both occurrences, both document roles, and preservation of the non-merger boundary
- **Boundary:** shared wording does not make the two document roles identical

- **Return status:** external primary-source return available
- **Repository boundary:** do not store or distribute the PDF in ordinary Git history for the first release

## SP-ENV-004 — South Renton NEPA DCE Part 2 PDF

- **Canonical identifier:** `env-nepa-dce-part-2`
- **Artifact class:** `third_party_primary_source`
- **Reviewed filename:** `2022-06-00__SoundTransit__NEPA_DCE__South_Renton_NEPA_DCE_Part_2.source.pdf`
- **Source title:** South Renton Transit Center NEPA DCE Part 2 of 2 June 2022
- **Publisher:** Sound Transit
- **Publication state:** `reference_only`
- **Official listing page:** `https://www.soundtransit.org/get-to-know-us/documents-reports/stride-s1-line-i-405-brt-south-renton-transit-center-sepa-0`
- **Official retrieval URL:** `https://www.soundtransit.org/sites/default/files/documents/stride-s1-south-renton-transit-center-nepa-dce-part2of2-202206.pdf`
- **Retrieval verification date:** `2026-07-11`
- **Reviewed file size:** `10728968 bytes`
- **Reviewed checksum:** `SHA-256 24c58e39c3f76016c1b87312c04f0642632194b5238bdabeabef692add821415`
- **Page count:** `229`
- **Route role:** Forward Room 5 and Return Room 5
- **Exact handhold:** `no new outfalls anticipated`
- **Expected occurrence behavior:** one logical occurrence
- **Locator:** PDF page `214`, printed page `5` of the South Renton Transit Center Sole Source Aquifer Checklist
- **Nearby reading area:** the stormwater-treatment and conveyance discussion surrounding the handhold
- **Return status:** external primary-source return available

### Restricted-Content Boundary

The complete Part 2 bundle contains material with explicit distribution and sensitive-information notices.

The public project must preserve these facts:

- the bundled cultural-resources report carries an explicit non-distribution notice;
- the Inadvertent Discovery Plan contains a separate sensitive-information release boundary;
- this repository does not authorize extraction or republication of those materials.

The reviewed Room 5 handhold is located in the Sole Source Aquifer Checklist, not in the restricted cultural-resources section.

- **Repository boundary:** do not store, extract from, or distribute the PDF through the repository or release assets for the first release

## Shared Route Boundaries

- Named source is not source authority.
- Public availability is not redistribution permission.
- Search success is not source authenticity.
- Checksum agreement is not interpretation.
- Readable companion is not primary source.
- Companion-level return is not complete primary-source return.
- Shared wording is not identical document role.
- Chronology is not causation.
- Revision is not contradiction.
- Additional analysis is not failure.
- Repository omission is not source absence.
- A missing local binary must not be replaced with memory.

## Stop Conditions

Stop and name the gap when:

- an external retrieval URL fails;
- the retrieved file does not match the recorded title or filename;
- a checksum mismatch is material to the task;
- the expected handhold cannot be found;
- the expected occurrence count changes;
- only one member of a declared landing set is reached;
- a readable companion would be treated as the primary source;
- restricted content would be copied or republished;
- the route would continue beyond its declared activation level.

## Held Line

The manifest points toward the source.

It does not become the source.

The answer is not the demonstration.

The walk is the demonstration.
