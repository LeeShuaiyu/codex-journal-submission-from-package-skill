---
name: journal-submission-from-package
description: Prepare academic journal submissions starting from an existing manuscript PDF and source zip/package. Use when Codex needs to reconstruct submission materials, inspect a manuscript package, maintain author metadata, adapt to a target journal, create anonymous or non-anonymous versions, prepare cover letters and declarations, upload or fill an editorial system, verify generated PDFs, and stop at the final pre-submit step for any journal platform.
---

# Journal Submission From Package

## Overview

Use this skill when the starting point is only a manuscript PDF plus a source package, such as a LaTeX zip or Word file, and the goal is to reach a clean journal submission state. The reusable pattern is: recover facts from the package, build structured metadata, adapt files to the journal, prepare all administrative text, drive the submission portal, verify the generated proof, and stop before final submission.

## Non-Negotiables

- Do not click a final external action such as `Submit`, `Run checks and submit`, `Approve submission`, or `Send to journal` unless the user explicitly confirms that exact action.
- Verify current journal requirements from official journal or publisher pages before relying on memory; journal policies, scope, article types, and file requirements change.
- Treat the source package and generated PDF as evidence, not as assumptions. Inspect both.
- Maintain a structured author registry when the user expects multiple submissions. Do not scatter author details only inside one manuscript.
- Keep deliverable filenames in English/ASCII unless the user specifies otherwise.
- Do not add optional assets such as graphical abstracts, highlights, separate figures, supplementary files, preprints, or open-access selections unless required or requested.
- After every manuscript re-upload, re-check extracted title, abstract, authors, data availability, contributions, and generated PDF because editorial systems often overwrite form fields.
- Stop and surface mismatches involving title, author order, corresponding author, repository URL, anonymization, cover-letter facts, or generated PDF content.

## Phase 1: Intake From PDF and Zip

1. Inventory the folder with `rg --files`, `find`, and `unzip -l`.
2. Identify the package type:
   - LaTeX source zip
   - Word manuscript
   - generated PDF only
   - package with figures, bibliography, style files, or supplementary files
3. Extract or inspect core facts:
   - title
   - author list and order
   - corresponding author
   - affiliations and emails
   - abstract and keywords
   - declarations
   - data/code availability
   - funding and conflicts
   - target journal clues in cover letters or filenames
4. Compile or render the source locally if possible, then compare source-generated PDF against the provided PDF.
5. Record unclear or conflicting facts in a short working note before editing.

Useful commands:

```bash
rg --files
find . -maxdepth 3 -type f
unzip -l manuscript.zip
rg -n "TODO|anonymous|Graphical Abstract|Data availability|Code availability|corresponding|github.com" .
```

For PDF text extraction when `pdftotext` is unavailable, use bundled Python with `pypdf` if present.

## Phase 2: Build Reusable Metadata

Create or update an author registry near the submission workspace root, normally `authors.yml`.

Store authors as structured records:

- stable id
- display name
- given and family names
- email addresses
- ORCID
- phones when needed for forms
- affiliations as reusable objects
- postal address fields when forms require them

Store each submission as a structured record:

- manuscript title
- target journal
- source directory/package path
- anonymous source path if any
- code/data repository URL
- author order
- corresponding-author flags
- submission-system account if the user asks to track it

Use the registry as the source of truth, then update manuscript, cover letter, and forms from it. Keep private contact fields out of anonymized manuscripts and reviewer-visible files unless required.

## Phase 3: Journal Fit and Requirements

Browse official sources for current requirements whenever a target journal is named. Prefer official publisher pages over third-party metrics pages.

Check:

- aims and scope
- article type
- review mode: single anonymous, double anonymous, open, or journal-specific
- file format requirements
- whether the initial submission can use a single compiled PDF or must upload source files
- cover-letter requirement
- graphical abstract/highlights requirement
- data, code, ethics, funding, and competing-interest policies
- preprint option and whether it is opt-in
- open-access or hybrid publication decisions

Summarize fit honestly. Distinguish scope fit from likely review outcome.

## Phase 4: Prepare Submission Variants

Prepare only the variants needed by the journal and the user's request.

Non-anonymous version:

- add complete author list in the correct order
- mark corresponding author
- add affiliations, emails, ORCID if appropriate
- ensure declarations are complete
- ensure repository/data statements are consistent

Anonymous version:

- remove names, emails, ORCID, acknowledgments, direct GitHub identity, grant identifiers, and institution-specific traces when required by double-anonymous review
- keep scientific content intact
- use neutral repository wording such as "Code will be made available upon acceptance" only when policy and user intent permit it

Cover letter:

- match title exactly
- match target journal exactly
- state article type
- summarize contribution in editor-facing language
- include code/data availability only if safe for the review mode
- include declarations about originality, no competing interests, and author approval when appropriate

Package files:

- include source files required to compile or review
- include all referenced figures and bibliography
- exclude logs, build outputs, stale PDFs, OS metadata, unused images, and old optional files
- do not upload figures separately if they are already embedded and the portal says separate upload is optional

## Phase 5: Validate Before Portal Work

Compile or render:

```bash
tectonic main.tex
tectonic main_en.tex
```

Inspect package:

```bash
unzip -l latex_source_with_authors.zip
find . -name '*graphical*' -print
rg -n "TODO|XXX|anonymous|Graphical Abstract|old journal|old title|old repository" .
```

Inspect generated PDF text for:

- author names present or absent as intended
- title exactly matching the form
- no stale journal names
- no stale repository URLs
- no optional material accidentally added
- no LaTeX commands leaking into visible text

For local images shown to the user, follow any workspace-specific safe-image alias instruction before embedding images in chat.

## Phase 6: Editorial Portal Workflow

Use the browser or Computer Use only after preparing local materials. Treat upload and sensitive form filling as externally visible actions; proceed when the user has asked to complete the submission workflow, but stop before final submit.

Generic portal sequence:

1. Log in with the intended account.
2. Start or open the draft submission.
3. Select target journal.
4. Select article type.
5. Select review mode.
6. Upload manuscript package or PDF as required.
7. Upload cover letter and required related files.
8. Avoid optional separate figure/highlight/graphical abstract uploads unless required.
9. Fill Details:
   - title
   - clean plain-text abstract
   - keywords
   - article type
   - classifications or subject areas
10. Fill Authors:
   - author order
   - corresponding author
   - emails
   - affiliations
   - ORCID if requested
   - contributions if requested
11. Fill Declarations:
   - data availability
   - code availability
   - funding
   - competing interests
   - ethics
   - consent
   - author approval
   - dual submission/originality
   - preprint option
   - open access route if asked
12. Open Review or Summary.
13. Download the system-generated PDF/proof when available.
14. Compare generated proof and form summary against local facts.
15. Stop before the final action and report what remains.

## Phase 7: Final Pre-Submit Gate

Before asking for final confirmation, report:

- logged-in account shown by the portal
- target journal and article type
- review mode
- uploaded files and file counts
- exact title
- exact author order and corresponding author
- abstract status: clean plain text or needs correction
- cover letter status
- data/code repository URL
- declarations status
- generated PDF status
- known unresolved issues

Never hide unresolved issues behind "ready". If one field is dirty, say exactly which field and how to fix it.

## Common Failure Modes

- Editorial systems re-extract LaTeX and put commands into the abstract field. Replace with plain text.
- Re-uploading a package can silently overwrite previously corrected form fields.
- A source zip can contain stale optional files not visible in the PDF.
- A generated PDF can be correct while the form metadata is wrong.
- The author's requested repository can differ from the repository that actually matches the manuscript.
- Anonymous and non-anonymous packages can be mixed up if filenames are vague.
- The portal may label a button like `Run checks and submit`; treat it as final-risk unless the page clearly separates checks from submission.
- Cover letters often preserve stale journal names, old titles, old repositories, or old corresponding-author details.
- Separate figure uploads can accidentally add unwanted "graphical abstract" material even when the manuscript already contains figures.
