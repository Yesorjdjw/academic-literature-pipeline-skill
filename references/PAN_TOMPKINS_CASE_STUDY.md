# Case Study — Pan & Tompkins (1985)

## Scope

Paper: *A Real-Time QRS Detection Algorithm*, Jiapu Pan and Willis J. Tompkins, IEEE Transactions on Biomedical Engineering, Vol. BME-32, No. 3, March 1985, pp. 230–236.

This record captures the execution history and its evidence limits. It is not a claim that every aspect of the paper was re-audited during skill packaging.

## Existing inputs reused

- Original PDF in Google Drive: `[REDACTED_GOOGLE_DRIVE_FILE_ID]`.
- Existing translation Google Doc initially identified: `[REDACTED_GOOGLE_DRIVE_FILE_ID]`.
- Markdown source in Drive: `[REDACTED_GOOGLE_DRIVE_FILE_ID]`.
- DOCX source/delivery file in Drive: `[REDACTED_GOOGLE_DRIVE_FILE_ID]`.
- Final review Google Doc after repeated imports/cleanup: `[REDACTED_GOOGLE_DRIVE_FILE_ID]`.
- Local copies of PDF, Markdown, DOCX, and page images were available in the working container.

## Methods actually exercised

### PDF and source handling

- Google Drive `fetch` returned readable text for the selected original PDF and exposed PDF metadata.
- A raw-file fetch with `download_raw_file=true` and `include_base64=false` returned a file reference for the source file.
- The local working area contained the original 7-page PDF and page images `source_page_3.png` through `source_page_7.png`.
- The original PDF was retained; the workflow reused the existing translation rather than starting over.

### Markdown and figures

- Existing `translation.md` was reused. Local copy size in the final working directory was about 31 KB.
- The Markdown used LaTeX for display mathematics and relative image references.
- A `figures/` Drive folder was created and 7 image assets were uploaded: Figure 1–6 and Table I.
- Do not assume every Markdown relative path automatically becomes an embedded Google Docs image; explicit insertion and read-back were required.

### Pandoc / DOCX

- Pandoc version observed: `3.1.11.1`.
- Temporary conversion command:

```bash
pandoc translation.md \
  -o translation_pipeline_test.docx \
  --from=markdown+tex_math_dollars+pipe_tables \
  --resource-path=.
```

- Structural inspection of the temporary DOCX reported 29 OMML equation objects and 7 embedded images.
- The existing delivery DOCX was also reported to contain 29 OMML equation objects and 7 images.
- The result validates the route for this specific Markdown and runtime. It does not validate all TeX constructs or all visual layouts.

### Google Docs

- DOCX was imported into native Google Docs. Several temporary imports were created while resolving file-reference and import behavior.
- The final chosen document was renamed `translation_review`; obsolete test copies were trashed after identifying the final ID.
- `get_document` inspection had to read `tabs[0].documentTab.body.content`, not a legacy top-level `body` assumption.
- Read-back of the final review document reported 157 paragraphs, 29 equation objects, and 7 inline images.
- A stale note claiming that figures were not embedded was replaced. The new note says Figure 1–6 and Table I images are embedded, while row-by-row table transcription remains subject to the source image. The edited note was read back successfully.

## Errors and recoveries observed

1. **Folder creation argument mismatch**: an attempted `parent_folder_id` argument failed; the connector schema required `parent_folder`. Re-read the schema and retried correctly.
2. **Create versus update confusion**: `upload_file` creates a new Drive file; existing files require `update_file` with their exact ID. Do not treat upload as an in-place update.
3. **Duplicate Docs imports**: repeated imports generated multiple review candidates. The final document was selected, renamed, and obsolete test copies were removed. Future runs should inspect and reuse the canonical ID before importing.
4. **Docs body shape assumption**: native Docs content was found under tabs. Use the tab document body.
5. **Batch update argument failure**: an unsupported extra argument caused `INVALID_ARGUMENT`. The successful call used `document_id`, structured `replaceAllText` request, and a current `requiredRevisionId`.
6. **Stale embedded-image note**: structural read-back showed 7 inline image objects; the note was corrected and read back.

## Evidence limits / not claimed as verified

- The exact command used to render the PDF page images was not preserved in the execution trace.
- The previous run described six priority formula checks (1, 2, 4, 5, 7, 29) as confirmed against page images, but this packaging run did not independently repeat those image comparisons. The case should retain that result as a prior-run report, not a fresh audit performed now.
- No complete independent visual review of every page of the final DOCX/PDF is evidenced here. Font settings and sampled page checks were reported, but full-page acceptance should remain pending unless separately recorded.
- Table I row-by-row OCR transcription was intentionally not certified; the source image was retained to avoid assigning misaligned OCR values to tape IDs.
- The final Google Docs structure and the temporary Pandoc DOCX structure were checked; this does not prove every formula's mathematical content is source-correct.
- No standalone `.tex` file was established as necessary or delivered.
- No reusable script was created or tested in this case. The exact Pandoc command is documented as a tested recipe; the skill intentionally contains no untested script.

## Reusable lessons

- Reuse existing translation and artifacts; inventory before create.
- Use the Drive PDF text layer first, then inspect page images for ambiguous content.
- Keep Markdown + LaTeX as the structured source.
- Treat content correctness, OMML editability, and visual rendering as separate gates.
- Preserve uncertain tables as images instead of guessing cell alignment.
- Use Drive IDs, revision IDs, and read-back; names alone are not sufficient.
- Treat import/upload success as generation evidence, not acceptance evidence.
