# Nevisar OCR

## 0.4.0 · Android and desktop evaluation

- Shared original logo, local assets, RTL light/dark/system themes and native PC launcher.
- Android includes six verified models, multi-page inputs, text, table and document exports, and opt-in updater with no production key.
- Defer preview work, compress unchanged JNI objects and offer parallel layout with a serial default. See android/AUDIT.md.
- Fresh temporary test signing. Physical Windows and Android validation remain release gates.

### PC
- Nevisar OCR display name and ZIP names. Python distribution and commands remain compatible.
- Separate original MIT contributions from Apache-2.0 derivatives. Added dependency inventory.
- Opt-in signed PC updates with offline rollback. Production key provisioning pending.

## 0.3.0 · PC

- Added book.txt and complete RTL flat order for table cells and top page numbers. Preserved structured table semantics.
- Added optional --digit-check for single-digit, same-script consensus across three input widths.
- Added local --about, contact controls and selectable donation addresses with offline QR images and copy buttons.
- Added Windows offline acceptance, CPU and CUDA diagnostics, bundle checks and externally labeled page evaluation.
- Reused all six pinned weights. The distributed runtime selects CPU. No independent proof of physical scan capture or native Windows results is included.

## 0.2.0

Parallel layout, width batching, optional Persian normalization, ZWNJ repair, structured tables and debugger overlays.

## 0.1.0

Offline printed Persian reader, model verification, benchmark and visual debugger.
