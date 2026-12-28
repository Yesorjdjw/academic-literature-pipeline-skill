# Academic Literature Pipeline — Workflow Standard

## 1. Scope and evidence labels

Use only the user's selected source(s), connected project repository, or explicitly authorized sources. If the user prohibits web access, do not search the web. Keep these categories separate in notes and manifests:

- **Verified**: directly inspected in the source or output structure.
- **Generated, not verified**: artifact exists but has not been independently read or checked.
- **Inferred/interpretive**: analyst explanation, not a source quotation.
- **Uncertain**: OCR ambiguity, illegible scan, conflicting source locations, or incomplete extraction.
- **Not tested**: proposed procedure or capability without an actual execution record.

Never silently upgrade a proposed method to verified status.

## 2. Modes and stage boundaries

### Reading

1. Identify canonical PDF/document and its metadata.
2. Extract text and page/section map.
3. Return a concise structured summary with page references.
4. Flag extraction gaps and likely OCR trouble spots.

Do not generate DOCX, TeX, or translated full text unless requested.

### Research

1. Build an outline and claim/evidence table.
2. Extract methods, equations, variables, units, parameter values, sample rates, datasets, evaluation metrics, and limitations.
3. Trace each important item to page/section/figure/table.
4. Inspect page images for high-impact formulas, numerical tables, axes, legends, and ambiguous symbols.
5. Keep source facts separate from derived calculations and interpretation.

### Publication

1. Reuse existing translation and review notes; do not restart from scratch.
2. Create structured Markdown as the canonical editable source.
3. Preserve source order, heading hierarchy, equation labels, figure/table numbering, reference numbering, footnotes, and captions.
4. Apply the Drive Publication defaults in SKILL.md and Section 8. Produce other final formats only when requested. Keep conversion intermediates private.
5. Run QA and read-back before declaring delivery complete.

Stages are independently resumable. A user may stop after extraction, research notes, translation, review draft, DOCX, or final QA.

## 3. Source acquisition and PDF extraction

### Proven path in the Pan-Tompkins run

- Google Drive connector `fetch` with the canonical Drive file URL returned readable PDF text and PDF metadata.
- For preserving the raw source, `download_raw_file=true` with `include_base64=false` returned a file reference for downstream handling.
- The selected PDF was a 7-page source file. A local copy was present for page-level inspection and the original Drive file was retained.

### Operating rules

- Record the exact Drive file ID, title, MIME type, page count, file size, and URL.
- Prefer text-layer extraction first. Do not assume OCR text is correct merely because it is selectable.
- If extraction is missing/garbled, render or inspect the relevant page image. Record the page number and the exact uncertain span.
- Do not use a different edition or web copy to fill gaps unless the user explicitly authorizes it.
- Keep page images as evidence assets where permitted; use stable names such as `page-003.png` and record their source page.
- The exact command that created the Pan-Tompkins local `source_page_3.png`–`source_page_7.png` images was not retained in the execution record. Page-image inspection is part of the method; that exact rendering command is **not verified**.

## 4. Markdown and LaTeX source conventions

- Use one H1 for the paper title, H2 for top-level sections, H3/H4 for nested sections.
- Preserve original section labels and titles; bilingual headings may include both source and translated titles.
- Use fenced code blocks only for code or literal source excerpts.
- Use LaTeX math, not screenshots or plain-text approximations, for equations.
- Use `\\begin{equation} ... \\tag{n} \\end{equation}` where supported by the chosen renderer, or a Pandoc-compatible display-math form plus a stable explicit label. Test the exact syntax with the installed Pandoc version.
- Preserve equation numbering (including gaps and source-specific numbering) exactly. Do not renumber merely to make the sequence continuous.
- Keep figure/table assets in a predictable relative directory, e.g. `figures/figure-01.png`; reference them with relative paths and retain original captions and numbering.
- Use Markdown tables only when row/column structure is unambiguous. For scanned tables with uncertain cell mapping, embed the source image and add a transcription-status note rather than inventing cell assignments.
- Keep references in a dedicated section and preserve their source numbering. Do not silently normalize bibliographic facts that were not checked.
- Maintain a separate bilingual glossary/terminology section when requested or useful.
- Maintain a separate errata/OCR audit section listing item ID, source page, observed ambiguity, decision, evidence, and reviewer status.

## 5. Formula and OCR audit

For every ambiguous formula:

1. Locate the formula in extracted text and record its printed page/number.
2. Inspect the original PDF page image at readable resolution; crop only for inspection, never as a substitute for the source.
3. Compare symbols, signs, indices, exponents, delimiters, fractions, summation bounds, and relation operators.
4. Check the expression against surrounding prose and dimensional/algorithmic context only as a consistency check. Context must not be used to invent the source expression.
5. If the glyph remains unclear, retain the equation number and write `[待核对原图：OCR 无法可靠识别]` or an equivalent explicit placeholder.
6. Record confidence and evidence. A second reviewer is required for P0-impact equations or when the original scan itself is ambiguous.

Never reconstruct a formula from algorithm familiarity and present it as a verified transcription. Keep a distinction between source-faithful transcription and an explanatory normalized form.

## 6. Figures and tables

- Prefer extracting the original figure/table image or using a page crop that preserves the full source region and caption.
- Preserve figure number, caption, and source page.
- Do not redraw a plot or reinterpret axis values unless the user asks for a reconstruction and the underlying data are verified.
- For tables, validate each row and column against the image. Check headings, units, decimal points, row labels, total rows, and footnotes.
- If OCR column alignment is uncertain, do not distribute numbers into guessed records. Keep the image and mark transcription as pending.
- In Google Docs, verify images are actually embedded, not merely mentioned in text or linked to a local path.

## 7. LaTeX → DOCX → OMML

### Validated Pan-Tompkins conversion path

The environment had Pandoc 3.1.11.1. The recorded conversion command was:

```bash
pandoc translation.md \\
  -o translation_pipeline_test.docx \\
  --from=markdown+tex_math_dollars+pipe_tables \\
  --resource-path=.
```

A temporary DOCX generated from the Markdown was structurally inspected. The recorded result contained 29 OMML equation objects and 7 embedded images. The existing delivery DOCX was also reported to contain 29 OMML objects and 7 images. This validates the basic conversion route for that document and environment, not every possible LaTeX macro or Pandoc version.

### Rules

- Record `pandoc --version` and the exact command/options.
- Run a temporary conversion first; do not overwrite the only source or canonical delivery file.
- Supply the correct resource path so relative image references resolve.
- Inspect the DOCX ZIP package for `word/document.xml` and OMML nodes such as `m:oMath` / `m:oMathPara`. Count them and compare with expected equation count.
- Check equation numbers separately: OMML presence alone does not prove numbering is correct.
- Inspect image relationships and embedded media count; confirm each expected figure/table is represented.
- Extract DOCX text and compare headings, captions, references, and equation labels with the Markdown manifest.
- Open/render the DOCX (or export to PDF) for visual review. XML structure checks do not prove good rendering.
- If Pandoc is unavailable, report that conversion is not verified. Do not call image-based equations editable.

### Three independent equation gates

1. **Content**: source expression and transcription match.
2. **Structure**: DOCX contains editable OMML, not only text or raster images.
3. **Appearance**: rendered formula is legible and correctly laid out.

Record each gate independently.

## 8. Google Docs and Drive management

### Publication delivery procedure

- Resolve the destination by ID. If it is already the paper folder, reuse it. When organizing a Literature intake, create or reuse a short paper folder before extraction and record its ID. Move the original only within the authorized scope, retaining its ID, filename and hash. Check inherited access before moving. Never overwrite it.
- Direct children for the default are the source PDF, `figures/`, a native translated document and a native reading guide. Keep full-resolution, named figure and table assets in `figures/`. Track split panels or multi-page figures separately from logical figure numbers. Do not add logs, archives, preview Markdown or conversion files to the reading folder. Reuse reviewed outputs. If unrelated files or user changes prevent consolidation, preserve them and report the exception.
- Translate every section in order. Start with title, original title, authors, source and translation status. Include explicit provenance and compact editorial notes. Put each original illustration or legible crop beside the matching translated caption. Keep figure text, axes, units and table headers readable at normal viewing size.
- Build a separate guide around the reader's goal. Include a suggested page/figure route, a few prerequisites, a worked example or system trace, evidence limits and self-check questions. Use direct source links and identify derived examples.
- For each document, build a private DOCX using Section 7. Use a supported math syntax. Where tags are dropped, carry the original numbers as visible labels and check them separately. Count inline and display equations, embedded image occurrences and native tables. Inspect the actual conversion output, including the most complex equation.
- Import with native Google Docs conversion in the intended folder. Re-fetch every tab (`documentTab.body` or `body`), including nested tables. Compare equations, inline images, tables, captions, references and document boundaries with the DOCX. Search for raw TeX and unresolved paths. Check a piecewise expression branch by branch. Import can flatten cases into one ambiguous line even when object counts match. If necessary, repeat the output for each mutually exclusive condition with explicit separators, preserving the equation label. If an equation is lost or clipped, simplify its layout without changing meaning and retry in staging. Never represent a raster fallback as editable.
- Inspect the Google Docs view or a rendered export. If the export exceeds limits, check representative sections using the same import path, including all difficult formulas. Report exact coverage. Counts cannot prove visual quality. If a check fails, retain a draft and explain the blocker.
- Re-list the folder and confirm IDs and access. Only remove unmodified temporary copies created by this run. Archive earlier outputs only with authorization. Return direct links to the two Docs and folder. Explicit user overrides take priority.

### Connector details

- List the destination folder before creating folders/files. Reuse an existing folder and canonical file ID.
- Record the Drive ID and URL for each artifact. Names are not unique identifiers.
- In the tested connector, `create_folder` accepted `parent_folder`, not `parent_folder_id`; `upload_file` creates a new file; `update_file` updates an existing file. Check the current tool schema rather than assuming parameter names.
- Importing a DOCX as a native Google Doc can create a new document. Use a temporary title during experiments, then verify and rename the chosen final copy. Remove duplicate test documents only after confirming which one is canonical.
- For native Docs, inspect tab content (`tabs[].documentTab.body.content`) rather than assuming a legacy top-level `body` field. Count paragraph elements, equation objects, and inline images where available.
- For batch updates, read the latest revision first and use its revision ID as a write precondition when supported. Read back after writing.
- Do not assume a local Markdown image path will become an embedded image in Docs. Verify image objects or relationships.
- Keep original PDF immutable. Never use a broad rename/move or overwrite operation without confirming the exact file ID.

## 9. Independent DOCX/PDF acceptance

### DOCX

- Verify file opens and is a valid OOXML ZIP package.
- Count OMML equations and compare against the expected inventory.
- Check equation tags/labels, headings, figure/table captions, references, hyperlinks, and footnotes.
- Check embedded media and relationship targets.
- Inspect fonts and styles; ensure Chinese and Latin text render correctly.
- Render/export to PDF and inspect first, middle, last, and every page with dense formulas/tables/figures. For final release, inspect all pages or use an explicit sampling policy approved in the manifest.
- Check page breaks, blank pages, clipping, overflow, orphaned captions, and equation line breaks.

### PDF

- Verify page count, page dimensions, selectable text where expected, and embedded fonts when tooling permits.
- Compare representative pages with DOCX and source PDF.
- Inspect figures, tables, formulas, and final page for truncation.
- Record that a PDF was generated separately from whether it was visually inspected.

### Google Docs

- Re-fetch the document after edits.
- Verify expected content and structure; count equations/images if exposed by the API.
- Confirm stale notes, placeholders, and temporary labels were removed or intentionally retained.

## 10. Checkpoints, versions, and recovery

Use a manifest with:

- source identity and immutable source location;
- output IDs/URLs, version, modification time, and hash where available;
- stage status (`not_started`, `in_progress`, `generated_unverified`, `verified`, `blocked`);
- exact commands/tool actions and versions;
- equation/figure/table/reference inventories;
- open issues with severity and owner;
- last completed checkpoint and next action.

For long jobs, save after each page batch or section. Use temporary outputs such as `*.tmp.docx` and promote only after QA. If a tool call times out or errors, inspect whether it partially succeeded before retrying. Avoid repeated create/import calls with the same intended output; query the destination and reuse the returned ID.

## 11. Known failure and recovery patterns

| Failure | Safer recovery |
|---|---|
| Wrong Drive argument name for folder parent | Read tool schema; use `parent_folder` for the tested `create_folder` action. |
| Upload attempted as if it updates an existing file | Use `update_file` with the exact existing file ID, or upload under a distinct temporary name. |
| Repeated DOCX-to-Docs imports created duplicates | List destination, inspect candidates, choose canonical document, rename it, then trash only verified obsolete test copies. |
| Docs API response appeared to have no body | Inspect `tabs[].documentTab.body.content`. |
| Batch update rejected arguments | Use supported `document_id`/`document_url`, structured request objects, and current revision ID; omit unsupported extra arguments. |
| Markdown relative images missing from Docs | Explicitly insert/transfer image assets and verify embedded image objects. |
| OCR table columns misaligned | Keep original table image; do not guess row-to-value assignments. |
| Formula appears correct by context but glyph unclear | Mark uncertain and request human review; context is not source evidence. |
| Export/upload success mistaken for QA | Re-fetch and inspect structure and rendered output. |
