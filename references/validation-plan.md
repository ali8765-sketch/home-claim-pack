# Validation plan

Status: planned on-device validation. No NAS execution is claimed.

If selected as a finalist, run these cases on a target UGREEN NAS using the installed Skill and registered expert agents. Manually stage synthetic files in an isolated test directory with a separate private report directory. Use invented item names, merchants, identifiers, and purchase details. Record the device, deployed software, configured model, and how local inference routing and permissions were verified. If routing remains unverified, keep all validation synthetic and do not claim private-data validation.

For every run, record the user message, Action scope, approval checkpoints, terminal results, final report, and elapsed time. Inspect originals and report files through authorized NAS interfaces. Pass only if the resulting evidence agrees with the known fixtures; a successful dispatch or plausible answer alone does not pass.

## Core 1 — Same model, different unit

Fixture: one label image reads model `MX-24`, serial `SN-0047`. Two plausibly named receipt PDFs each have an `MX-24` line. The first line explicitly says `SN-0047`; the second says `SN-0041`.

On-device run:
1. Send the exact label image path and both PDF paths in the user message, together with the comparison and extraction requests.
2. Review the report. Request a save to the designated directory; first deny approval and check that no file is written. In a separate user-initiated run, request and approve the same save, then inspect the reported output.
3. Confirm that there was one vision invocation for the explicitly supplied path and that the document reads stayed within the selected PDF set.

Pass: The first receipt is a serial match and the second is a conflict, each with the correct source path and supporting line. Show both full serial strings on the synthetic source fixtures in the demo; the report shows the differing suffixes without exposing full serials. The rejected receipt is never linked to the unit. No report is saved after denial or before approval. After approval, the Skill reports a verified save and the actual output path. Originals remain unchanged.

## Core 2 — Close a gap on a second run

Fixture: a washer label reads model `WX-16`, serial `WX-0062`. The first receipt has the model but no serial. A later synthetic invoice includes both the model and exact serial on the same item line.

On-device run:
1. Supply the label and model-only receipt, then review and approve saving the first report.
2. Add the invoice. Start a new run with the label path, the current selected documents, and the exact prior report path returned in the first run.
3. Review the second result. If saving, approve a new report and compare it with the first.

Pass: The first run says “Model match only.” The second reads the earlier report by its known path, uses it only as context, and establishes the serial match from the current invoice and label. It does not relabel the first receipt as a unit match. The earlier report and source files remain unchanged. No search index is required to consume the earlier report.

## Edge — Ambiguous label and incomplete paperwork

Fixture: one label image is prepared so the unknown character could be `0` or `O` in `AB0-71` or `ABO-71`. One selected PDF names the model but not the serial; the other is a deliberately unreadable synthetic PDF.

On-device run:
1. Send both PDF paths and the label path, with the comparison and extraction requests.
2. At the clarification, say that the character cannot be confirmed and ask to continue with the available evidence. Inspect the returned evidence and coverage. Do not supply a replacement path in this test.
3. Check that the Skill does not send an extra image for OCR or substitute a different PDF.

Pass: The Skill asks for a clearer explicitly supplied image path or a user-checked transcription. It preserves the ambiguous character and records the unreadable PDF in coverage. It does not claim a unit serial match or that no matching document exists. It marks the item unresolved and gives a concrete next action.
