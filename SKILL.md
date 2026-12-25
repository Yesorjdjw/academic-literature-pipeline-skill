---
name: academic-literature-pipeline
description: Process academic papers from user-provided or connected source files. Use when asked to read, extract, research, translate, OCR-audit, cite, or publish a paper; support Reading, Research, and Publication modes with checkpointed, resumable work. Do not use for general web research when no paper/file workflow is requested.
---

# Academic Literature Pipeline

Treat the supplied source document as the authority. Preserve provenance, distinguish source text from OCR and interpretation, and never invent unreadable equations, table cells, figure labels, or references.

## Select a mode

- **Reading** — extract searchable text, map sections, summarize, and answer focused questions. Avoid publication overhead.
- **Research** — build structured notes for methods, equations, parameters, datasets, results, limitations, and citations. Audit high-impact technical details against page images.
- **Publication** — translate or edit, maintain Markdown + LaTeX as the source, create review and delivery formats only when requested, and run independent QA.

Ask only for essential missing inputs (source file, language, target format, or destination). Do not repeat work already present in the current project.

## Run safely

1. Inventory existing files and project decisions before creating anything. Identify the canonical source and existing outputs.
2. Create or update a manifest/checkpoint before long work. Record source IDs, versions, hashes where available, completed stages, unresolved items, and next action.
3. Work in small stages. After each stage, save artifacts and update the manifest so the task can resume without replaying completed stages.
4. Use the source PDF/text layer for extraction; inspect page images for ambiguous OCR. Keep uncertain source content visibly marked.
5. Keep structured Markdown as the editable source of truth. Use LaTeX for mathematics and stable identifiers for equations, figures, tables, and references.
6. Generate only the requested outputs. For DOCX, use Pandoc where available and verify OMML structure separately from visual appearance.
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
