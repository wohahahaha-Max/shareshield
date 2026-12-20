# ShareShield

Catch what you forgot to hide.

Zero-upload screenshot privacy redaction. Your screenshot never leaves this device: local OCR + pattern matching + QR detection find phone numbers, emails, ID numbers, card numbers, order numbers and labelled private info, you review every box, then export a redacted PNG. Metadata is stripped on export.

## Evaluation (honest numbers)
Adversarial synthetic set, 60 images (blur / small font / JPEG / hard negatives / address / mixed), 90 supported entities:
- Recall 85/90 = 94.4%, precision 94.4% after context guard for tracking/timestamp/SKU lines
- Including unstructured addresses in the denominator: 85/100 = 85% automatic; addresses rely on label anchoring + manual boxes
- Known failure: blurred emails misread by OCR (box still placed, text mismatch)

Built for ForgeHacks December 2026, AI + Cybersecurity track.
