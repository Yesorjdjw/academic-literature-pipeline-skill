# QA Checklist — Academic Literature Pipeline

Record `pass`, `fail`, `not_applicable`, or `not_tested` for every item. A release must not hide `fail` or `not_tested` items.

## A. Source and provenance

- [ ] Canonical source file and version identified.
- [ ] Source title, authors, publication data, page count, file ID/URL recorded.
- [ ] No unauthorized alternate edition or web copy used.
- [ ] Extraction method and tool/version recorded.
- [ ] Missing pages, scan defects, and OCR gaps recorded.
- [ ] Original source retained unchanged.

## B. Content structure

- [ ] Title, abstract, section hierarchy, appendices, footnotes captured as applicable.
- [ ] Heading levels and original section order preserved.
- [ ] Equation inventory matches source numbering (including gaps).
- [ ] Figure and table inventory matches source numbering.
- [ ] Captions, units, legends, and notes retained.
- [ ] Reference list and in-text citation numbering cross-checked.
- [ ] Glossary and OCR/errata log included when required.

## C. Formula content audit

For each formula, record source page, equation number, transcription status, and reviewer.

- [ ] Signs and relation operators checked.
- [ ] Superscripts/subscripts and indices checked.
- [ ] Fractions, roots, sums/integrals, bounds, and delimiters checked.
- [ ] Variables and units consistent with source text.
- [ ] Ambiguous glyphs remain explicitly unresolved.
- [ ] No equation inferred solely from domain knowledge.

## D. DOCX equation structure

- [ ] DOCX opens as a valid OOXML package.
- [ ] OMML equation object count matches expected inventory.
- [ ] Equations are editable OMML, not only images or plain text.
- [ ] Equation numbering and placement preserved.
- [ ] Embedded images and relationships resolve.
- [ ] Styles, fonts, headings, references, and captions retained.

## E. Visual rendering

- [ ] DOCX rendered/exported to PDF or opened in a compatible renderer.
- [ ] Formula glyphs, fractions, matrices, superscripts, and line wraps inspected.
- [ ] Chinese and Latin fonts render correctly.
- [ ] Figure/table images are legible and not clipped.
- [ ] No unexpected blank pages, overflow, broken page breaks, or orphaned captions.
- [ ] All pages inspected, or sampling scope and residual risk documented.

## F. Google Docs / Drive

- [ ] Destination folder inspected before creation.
- [ ] Canonical file IDs and URLs recorded.
- [ ] Review document re-fetched after edits.
- [ ] Images are embedded, not merely referenced by local paths.
- [ ] Equations and headings present in read-back.
- [ ] No duplicate or temporary draft mistaken for final.
- [ ] Original PDF not overwritten or moved unintentionally.

### Drive Publication defaults

- [ ] One paper folder reused or created, with source identity and access preserved.
- [ ] Four direct entries verified or explicit exception documented. No working files exposed by default.
- [ ] Translation and reading guide are distinct native Docs. Both were reopened.
- [ ] Every required image or table appears inline and has a legible caption. Split images map to original numbers.
- [ ] Inline and display math survived conversion. No literal delimiters, TeX commands or local asset paths remain in reading text.
- [ ] Piecewise functions preserve each condition and result. Matrices preserve row and column boundaries.
- [ ] Visual checks cover formulas, dense tables and images. Record exact coverage and untested portions.
- [ ] Guide has source locations, evidence limits and questions. No claims of learner completion.

## G. Severity and release decision

### P0 — release blocker

- Wrong source or provenance; fabricated/incorrect technical content; materially wrong formula, value, or citation; missing critical section; destructive overwrite or loss of source.

### P1 — release blocker unless explicitly accepted

- Missing/incorrect OMML; formula not editable when required; broken/missing figures or tables; incorrect numbering; corrupted text; unreadable rendering; major layout/page defects.

### P2 — non-blocking but record

- Minor spacing, typography, punctuation, wording, metadata, or cosmetic consistency issue with no change in meaning.

- [ ] All P0 issues closed.
- [ ] All P1 issues closed or explicitly accepted with rationale and owner.
- [ ] P2 issues logged.
- [ ] Final manifest updated with output IDs, hashes/versions, QA date, and reviewer.

## H. Human review boundary

Human review is mandatory for:

- low-resolution or ambiguous equation symbols;
- numerical table cells with uncertain row/column alignment;
- source conflicts or suspected typographical errors in the original;
- clinically, legally, financially, or safety-significant claims;
- any P0 issue and any P1 issue affecting technical meaning.

AI may propose a transcription or normalization, but must preserve the original reading, uncertainty, and evidence trail. Do not claim human approval unless a human actually reviewed it.
