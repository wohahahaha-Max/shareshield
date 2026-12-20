# ShareShield

Catch what you forgot to hide.

Zero-upload screenshot privacy redaction. Your screenshot never leaves this device: local OCR + pattern matching + QR detection find phone numbers, emails, ID numbers, card numbers, order numbers and labelled private info, you review every box, then export a redacted PNG. Metadata is stripped on export.

## Evaluation (honest numbers)
Adversarial synthetic set, 60 images (blur / small font / JPEG / hard negatives / address / mixed), 90 supported entities:
- Recall 85/90 = 94.4%, precision 94.4% after context guard for tracking/timestamp/SKU lines
- Including unstructured addresses in the denominator: 85/100 = 85% automatic; addresses rely on label anchoring + manual boxes
- Known failure: blurred emails misread by OCR (box still placed, text mismatch)

Built for ForgeHacks December 2026, AI + Cybersecurity track.

## Metrics definition
TP=85, FN=5, FP=5 on supported entities (90). Recall=TP/(TP+FN)=94.4%, precision=TP/(TP+FP)=94.4%.
Labels and raw results: eval/labels.json, eval/results.json.
Export is canvas pixel redaction (not CSS overlay); solid is the default and safest mode. Blur/pixelate can be partially reversible at low strength — use solid for real secrets.
Zero-upload means the screenshot is never sent anywhere; the OCR engine itself loads from CDN on first scan. Verify in DevTools Network panel: no request carries your image.

## Threat model
Protects: structured identifiers (phone/email/ID/card/order), QR codes, labelled fields, EXIF/metadata on export.
Does not guarantee: unstructured names/addresses without labels, handwriting, heavily blurred or tilted text, faces (manual box them).
False-positive control: context guards skip long numbers on tracking/timestamp/SKU/price/version lines — this cut false positives from 35 to 5 on the adversarial set without losing recall.
