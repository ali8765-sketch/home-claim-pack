# home-claim-pack

A Skill for UGREEN AI NAS (UGOS / Uliya), submitted to the UGREEN Hackathon 2026 on AI NAS.

It compares device-label photos with receipts and invoices already stored on the NAS. For each item, it shows which documents support the pictured unit, which ones conflict, and what still needs review.

![Cover](docs/gallery/1-cover.png)

## Why

A receipt can name the right model and still belong to a different unit. When people gather paperwork for a warranty question, a move, or insurance preparation, a same-model receipt with the wrong serial is easy to miss.

## How it works

The parent Skill only delegates. Each NAS operation runs through a registered expert:

| Step | Expert | Action |
|------|--------|--------|
| Verify the selected paths and the user-supplied folder | `file-agent` | `ug-filesystem.stat`, `ug-filesystem.ls` |
| Read an earlier report, if requested | `file-agent` | `ug-filesystem.cat` |
| Read each label, one explicit image path per call | `photo-agent` | `ug-photo.vision-ocr` |
| Extract purchase fields from the selected PDFs | `document-agent` | `ug-document.extract` |
| Clarify shortlisted evidence | `document-agent` | `ug-document.qa` |
| Optionally save one private Markdown report (the only write, gated by workflow approval) | `knowledge-agent` | `ug-knowledge.save-text` |

![Workflow](docs/gallery/2-workflow.png)

### Outcomes

Each item and document pair gets one of five outcomes:

- **Serial match in reviewed evidence**
- **Model match only**
- **Conflict**
- **No matching document found in reviewed scope**
- **Unresolved**

![Synthetic example report](docs/gallery/3-example-report.png)

## Repository contents

```text
SKILL.md                         Skill definition (the upload package root)
references/decision-rules.md     Normalization, matching, and masking rules
references/report-template.md    Report structure
references/validation-plan.md    Planned on-device validation cases
references/disclosure.md         Entrant and AI-use disclosure
docs/home-claim-pack-proposal.pdf  Round 1 proposal (10 questions)
docs/gallery/                    Illustrations of a planned synthetic case
```

The Skill package is `SKILL.md` and `references/`. It contains no scripts.

## Status

- The package passes the official `uliya-skill-kit` 0.7.7 static checker (catalog 2.2.0): `static-pass`, 0 errors, 0 warnings.
- The Skill **has not yet been run on a NAS**. The example in the images is a planned synthetic case, not a device result.
- On-device validation is planned for Round 2. It covers three synthetic cases, elapsed time per run, source citations, denied and approved saves, and confirmation that the originals are unchanged. See `references/validation-plan.md`.

## Boundaries

- Reads only the files the user selects. Files stay on the NAS, and originals are never modified.
- Does not verify ownership, authenticity, insurance coverage, or eligibility.
- Does not file claims and is not a backup tool.

## AI use

AI assistants (Perplexity, using GPT and Gemini models) were used for research, idea review, and drafting. The entrant reviewed and edited all content.
