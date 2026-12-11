# Decision rules

## Compare the right fields

1. Preserve raw label and receipt strings separately. Only compare values identified as the same field: serial with serial, model with model. Do not use a SKU, barcode, order ID, or model as a unit serial unless the source explicitly identifies it as such.
2. Match identifiers to the relevant receipt line. A serial in another line, a shipping reference, or a document header is not automatically associated with the item. Missing brand, model, or serial is not a disagreement; an explicit incompatible value on the relevant line is.
3. Preserve the origin of each value: label OCR, user-checked transcription, or purchase document. If an OCR reading is uncertain, do not substitute a character to make it match. A readable replacement image must be supplied by exact path in the user's message. If the user checks and transcribes the label instead, label the value as user-supplied even when it resolves the comparison.
4. Apply the following normalization consistently. Compare the normalized values but display the source spelling, subject to masking.

| Field | Case | Whitespace | Hyphens and other punctuation |
|---|---|---|---|
| Unit serial | Case-sensitive. | Trim leading and trailing whitespace only. Keep internal spaces, tabs, and line breaks as read. If apparent wrapping affects the comparison, request a verified reading rather than joining fragments. | Preserve exactly. Do not equate different dash characters, add or remove a hyphen, or ignore punctuation. |
| Model | Compare ASCII letters case-insensitively; preserve case for other characters unless the user supplies a verified exact reading. | Trim leading and trailing whitespace. Collapse consecutive internal whitespace to a single space; never delete an internal separator. | Preserve exactly. A missing hyphen or a different dash is not silently normalized. |

For both fields, preserve leading zeros. Never substitute `O`/`0`, `I`/`1`, or other look-alike characters. Do not infer a missing suffix. Do not use fuzzy similarity, price, merchant, date, or a plausible filename as an identity rule. Where formatting alone plausibly explains a difference but the sources do not establish that, mark it unresolved rather than claiming either equality or a material conflict.

## Choose a result

| Outcome | Rule | Synthetic example |
|---|---|---|
| Serial match in reviewed evidence | There is an unambiguous exact unit-serial match under the rules above on a relevant receipt line, and no contradictory item detail on that line. Report the source path and excerpt. Do not promote the match to proof of ownership, authenticity, or coverage. | The label and one receipt line both say `SN-0047`, and the line describes the same model. |
| Model match only | The receipt supports the model, but lacks a readable unit serial. Do not use this outcome to hide an explicit serial mismatch or material uncertainty about what the candidate says. | A readable `MX-24` label and an `mx-24` receipt line, with no serial printed on the receipt. |
| Conflict | An otherwise relevant candidate explicitly disagrees on the serial or model. Retain the candidate as rejected evidence and show the differing part. An unrelated receipt is not a conflict. | A plausible `MX-24` receipt line says `SN-0041`; the label says `SN-0047`. |
| No matching document found in reviewed scope | A usable label and a fully checked, nonempty PDF scope produced no supported candidate. State the scope; do not say the receipt is missing from the NAS. | Both selected PDFs were checked and plainly refer to other products. |
| Unresolved | A material field is illegible, a necessary association or passage is missing, distinct candidates cannot be distinguished, the relevant scope was not fully checked, or no PDFs were nominated. State what could resolve it. | The label could say `AB0-71` or `ABO-71`, and one receipt is unreadable. Ask for a clearer label and a readable receipt. |

Use one row per relevant item–document pair. If one pair has conclusive support and another relevant pair has a conflict, show both. Duplicate copies do not add support. If two apparently distinct purchase records both match, keep the source facts visible but mark the choice of purchase record unresolved. Incomplete coverage does not cancel evidence actually verified on a named pair; it does block broad conclusions about the item or the full selected scope.

## Display and masking

- Use the full literal identifiers for the narrow comparison. In the report, mask serials by default: for a serial longer than four characters, show only the last four as `…0047`; otherwise use `[serial masked]`. Do not guess a hidden character or use a masked string to decide a match.
- For a conflict, show the smallest differing fragment that explains it. If the ordinary suffix masks the difference, state the differing character and its position, leaving the rest masked. If necessary, let the user check the originals at the cited paths.
- Label masked and redacted excerpts as such. Apply the same rule to table cells, quotes, and next actions. If a path itself contains excluded sensitive information, replace it in the displayed report with a source label and mark the path withheld; retain the exact path only for the authorized comparison.
- Never include payment-card data, addresses, unrelated purchases, or unrelated barcodes. Do not infer redacted or missing values.
