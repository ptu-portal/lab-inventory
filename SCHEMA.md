# Firestore schema (NoSQL – no SQL migration needed; collections appear on first write)

Existing (unchanged): `compounds`, `deletedCompounds`. New optional field on `compounds`: `batchNo` (string); `usageHistory[]` entries written by sessions also carry `sessionId`. New unit `pcs`.

## lab_sessions
course, title, date (YYYY-MM-DD), groups (int), students (int), manualText (markdown-lite), manualUrl (https link),
status ('planned' | 'finalized'), createdBy, createdAt, finalizedBy, finalizedAt, actualGroups, reopenedBy, reopenedAt

## session_reagents  (BOM line, one doc per reagent)
sessionId, name (as written in manual), casNumber, amountPerGroup, unit (mg|g|kg|mL|L|pcs), compoundId (optional manual mapping), order
Written at finalize (cleared on revert): finalCompoundId, finalCompoundName, finalBatch, plannedAmount, actualAmount (line unit), deducted + compoundUnit (inventory unit), reason, note

## usage_audit_logs  (append-only)
ts (ISO), type ('deduction'|'substitution'|'quantity_correction'|'revert'), teacher, sessionId, sessionTitle, course,
manualName, compoundId, compoundName, batch, unit, planned, actual, delta (actual−planned), deducted + compoundUnit (deduction/revert only; revert is negative), reason, note

## settings/pins
admin, teacher: SHA-256 hex of the role PIN.

Publish `firestore.rules` in Firebase Console → Firestore Database → Rules → Publish.
No composite indexes are required.
