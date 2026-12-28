---
name: academic-literature-pipeline
description: Process academic papers from user-provided or connected source files. Use when asked to read, extract, research, translate, OCR-audit, cite, or publish a paper; support Reading, Research, and Publication modes with checkpointed, resumable work. Do not use for general web research when no paper/file workflow is requested.
---

# Academic Literature Pipeline

Treat the supplied source document as the authority. Preserve provenance, distinguish source text from OCR and interpretation, and never invent unreadable equations, table cells, figure labels, or references.

## Select a mode

- **Reading** — extract searchable text, map sections, summarize, and answer focused questions. Avoid publication overhead.
- **Research** — build structured notes for methods, equations, parameters, datasets, results, limitations, and citations. Audit high-impact technical details against page images.
- **Publication** — translate or edit, maintain Markdown + LaTeX as the source, default to a readable translation and a separate reading guide in native Google Docs for Drive work, and run independent QA.

Ask only for essential missing inputs (source file, language, target format, or destination). Do not repeat work already present in the current project.

## Publication defaults for Google Drive

A Publication request with a Drive destination requests **two native Google Docs** by default. An explicit user choice of language, deliverables, layout or source handling takes priority. Use the user's working language for translation unless another language is specified.

1. Inventory the selected PDF and existing results first. Reuse the folder identified by source ID or fingerprint, even if the name differs. For a new paper under Literature, immediately create a short, unambiguous paper folder (for example `ECG_2640`). If authorized to organize the source, move the same PDF into it and verify ID and fingerprint. Do not rename the PDF, move unrelated files, change sharing or create nested duplicate paper folders. If moving would change access or authority is unclear, leave it in place and explain the pending step.
2. Keep exactly four direct entries for this paper when authorized: the original PDF, `figures/`, the translated Google Doc, and the reading-guide Google Doc. Keep Markdown, LaTeX, manifests, DOCX intermediates and archives in private working storage. Never delete user files to meet the layout. Preserve manual edits. Archive obsolete generated outputs outside the paper folder only when authorized.
3. Embed the actual figures and tables at their points of use, with captions. Render inline and display mathematics as equation objects. Use the DOCX import and validation procedure in the workflow standard. Links, raw math markup and a ZIP alone do not satisfy this default.
4. Reopen both Docs, verify individual object types, counts and reading order, and inspect actual rendering. Report gaps and unresolved source conflicts. A guide must explain how to read the paper, distinguish interpretation from evidence and never mark the user as having read it.
5. If Docs is unavailable, deliver a checked, self-contained DOCX per document where possible and identify the missing native conversion. Never silently substitute Markdown or claim untested rendering.

## Run safely

1. Inventory existing files and project decisions before creating anything. Identify the canonical source and existing outputs.
2. Create or update a manifest/checkpoint before long work. Record source IDs, versions, hashes where available, completed stages, unresolved items, and next action.
3. Work in small stages. After each stage, save artifacts and update the manifest so the task can resume without replaying completed stages.
4. Use the source PDF/text layer for extraction; inspect page images for ambiguous OCR. Keep uncertain source content visibly marked.
5. Keep structured Markdown as the editable source of truth. Use LaTeX for mathematics and stable identifiers for equations, figures, tables, and references.
6. Generate only the requested outputs, applying the Publication defaults above. For DOCX, use Pandoc where available and verify OMML structure separately from visual appearance.
7. Read back saved files and compare them with the manifest. A successful upload or conversion message is not acceptance.

## Quality gates

- **P0**: source/provenance error, fabricated or materially wrong equation/data/citation, missing critical content, or unsafe overwrite. Stop publication until resolved.
- **P1**: structural or rendering defect that materially impairs use (missing equation object, broken figure, wrong numbering, corrupted text, page-layout failure). Fix or explicitly block release.
- **P2**: minor typography, spacing, wording, or metadata issue that does not change meaning. Record and defer if appropriate.

For equations, check (1) mathematical content against source, (2) DOCX OMML structure, and (3) rendered appearance. These are independent checks; passing one does not imply the others.

## Resume and idempotency

Before every create/upload/import, inspect the destination and manifest. Prefer updating the known canonical file ID over creating another copy. Never overwrite a source PDF. Use temporary names for experiments; promote a verified artifact only after read-back. Record duplicate cleanup and final IDs. If a stage is already complete and its input fingerprint has not changed, skip it.

## Detailed standards

Read `references/WORKFLOW_STANDARD.md` for acquisition, Markdown/LaTeX, OCR, conversion, Drive, checkpoints, and recovery. Read `references/QA_CHECKLIST.md` before release. Start each paper with `references/MANIFEST_TEMPLATE.md`. The Pan-Tompkins case study and evidence limits are in `references/PAN_TOMPKINS_CASE_STUDY.md`.
