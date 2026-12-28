# Academic Literature Pipeline

A structured paper-reading, research, and publication workflow designed for ChatGPT Skills.

> Platform scope: designed for ChatGPT. Compatibility with other platforms has not been verified.

## What it does

- **Reading** — extract searchable text, map sections, summarize, and answer focused questions with page references.
- **Research** — organize methods, equations, parameters, datasets, results, limitations, and evidence.
- **Publication** — translate or edit academic papers, preserve figures and mathematical notation, use native Docs for Drive delivery by default, and run quality checks.
- **Resumable execution** — use manifests and checkpoints to avoid repeating completed work.
- **Evidence-aware QA** — distinguish verified source facts, generated-but-unverified artifacts, interpretation, uncertainty, and untested procedures.

## Drive Publication defaults (v1.1.0)

Each paper gets one short folder with four entries: the unchanged source PDF, `figures/`, a translated Google Doc and a separate Google Docs reading guide. The translation includes embedded illustrations and rendered mathematics. Intermediate Markdown, DOCX and verification records stay in the working area. Existing folders are reused. Source moves require authorization and preserved access.

Example request: “Use Publication mode for this PDF in Literature. Translate into Chinese, organize the original in the paper folder and prepare a beginner reading guide.”

Override the defaults by naming a different format or location. Unsupported conversion or missing visual checks must be disclosed.

## Repository layout

```text
.
├── SKILL.md
└── references/
    ├── MANIFEST_TEMPLATE.md
    ├── PAN_TOMPKINS_CASE_STUDY.md
    ├── QA_CHECKLIST.md
    └── WORKFLOW_STANDARD.md
```

## Install

1. Download or clone this repository.
2. In ChatGPT, open the Skills management/import interface available to your account.
3. Upload the complete skill folder as a ZIP, keeping SKILL.md and references/ together. Use the upload options available to your account.
4. Start a conversation with an academic paper or source document and specify whether you want Reading, Research, or Publication mode.

The exact Skills import UI may vary by product version and account availability.

## Recommended workflow

1. Provide the canonical paper PDF or document and specify the task.
2. For long tasks, create a copy of `references/MANIFEST_TEMPLATE.md` and maintain it at each checkpoint.
3. Keep Markdown + LaTeX as the editable source of truth.
4. Inspect page images whenever OCR or mathematical notation is ambiguous.
5. Before delivery, run `references/QA_CHECKLIST.md` and record unresolved issues.
6. Treat file creation, conversion, and upload success as generation evidence—not proof of correctness. Re-fetch and inspect the saved artifact.

## Quality and safety principles

- Do not fabricate unreadable equations, table values, figure labels, or citations.
- Do not silently replace the user's selected source with another edition.
- Preserve the original source; use temporary outputs for conversion experiments.
- Keep technical content correctness, DOCX equation structure (OMML), and visual rendering as separate checks.
- Require human review for ambiguous or high-impact technical content.
- Do not upload confidential or copyrighted material to a public repository. This repository contains workflow instructions and a redacted case study, not the original paper or translation deliverables.

## References

- [Workflow standard](references/WORKFLOW_STANDARD.md)
- [QA checklist](references/QA_CHECKLIST.md)
- [Manifest template](references/MANIFEST_TEMPLATE.md)
- [Pan–Tompkins case study](references/PAN_TOMPKINS_CASE_STUDY.md)

## License

This project is licensed under the [MIT License](LICENSE). You may use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to the license notice and warranty disclaimer. The license applies to this repository's original project materials; it does not grant rights to third-party papers, datasets, figures, or other external content referenced by examples.
