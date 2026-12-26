# Nevisar OCR release checklist · pending approval

Target owner `erfan-esteki` and project name `Nevisar-OCR`. This document describes future actions only. No remote or public release is assumed. Version 0.4.0 is an internal candidate, Android versionCode 400. Do not overwrite an existing public version. If any 0.4.0 was shipped, choose a higher version and Android code.

## Storage decision

Git contains source, synthetic fixtures, previews, notices and reproducible checks. Large files stay outside Git. No Git LFS needed for this layout. See [README](../README.md) for all six individual byte sizes and SHA-256s. Their sum is 223,149,431 bytes. At 171,722,087 bytes layout.onnx exceeds the regular GitHub file limit of 100 MiB. If model tracking ever becomes necessary, decide on quotas and configure LFS **before staging any binary**. All six models are ignored, including the five smaller files. The pinned upstream revision and checksums are in src/nevisar/pack.json. For offline use, copy a verified weights directory from the model-inclusive archive and run `python tools/prepare_weights.py weights --verify-only`. For connected build preparation run the same command without --verify-only. Never place APKs, installers, wheelhouses or source-with-model ZIPs in Git. Use approved release assets instead. Exact candidate sizes are in [the release draft](RELEASE-DRAFT.md).

## Approval and safety

- [ ] Confirm ownership of the name, namespace, artwork, domains and contact details. Verify all three public wallet addresses against the owner's records.
- [ ] Review upstream Apache terms and training data provenance, the scope of original MIT contributions, third-party binary notices and redistribution rights. Review libgfortran GPLv3+ Runtime Exception 3.1 applicability and corresponding-source obligations with qualified counsel. Check Windows bundled wheel terms, native OpenCV dependencies and test font rights. Old PC ZIPs include historical AUT labels/predictions and inherited fixtures excluded or re-rendered here. Regenerate any distribution from the reviewed clean tree. Do not publish old PC archives as-is.
- [ ] Test an actual Windows 3.12 x64 clean install and offline run per WINDOWS.md. Test an actual Android arm64 device with 4096-byte pages per ../android/DEVELOPMENT.md. Run the paired debug-only instrumentation on a clean offline profile. Verify camera/picker denial, EXIF, PDF, exports, updater failures, memory, heating, and quality on consented real samples. Block unsupported 16 KiB devices until native libraries are rebuilt and tested.
- [ ] Prepare separate Android production keystore and Ed25519 release trust on protected offline hardware. Use restricted backups, independent fingerprint checks and named custodians. Never use debug keys for public updates. Provision the PC raw public pin in src/nevisar/_slots.py and Android DER/SPKI public pin in android/java/Trust.java. Test fail-closed behavior, signer continuity, OS Ed25519 support, rollback limits and initial trusted install. See [PC](UPDATES.md) and [Android](../android/DEVELOPMENT.md).
- [ ] Audit the two CI files before enabling Actions. Basic checks need public downloads but no repository secrets. Review action revisions and pin approved commit hashes before public use. Configure the protected production environment, restrict to main, require independent reviewers and prevent self-review. Set environment secret RELEASE_REVIEW_AUTHORIZED only after approval. The dispatch gate has no write access, key material, artifact upload or publishing step. It cannot itself sign or deploy. Signing remains offline.
- [ ] Build from a clean index, test, rerun tools/review_tree.py, regenerate every checksum and update the draft. Keep previous releases immutable. Use a separate release directory outside the checkout. For PC package construction use the pinned upstream card or android/notices/MODELS.md as the model table. Do not include the instrumentation runner in a public release.
- [ ] Obtain explicit approval for repository creation, privacy, first push and release. No step below has been executed.

## Future commands, only after explicit approval

Start from the clean source root. Keep release files and any keys outside it. Review every file in the index, especially image fixtures. The commands below assume the owner approves a public repository. Use private visibility instead if specified.

```sh
git init -b main
git add -- .
git diff --cached --stat
git ls-files
python tools/review_tree.py
# Stop for human review of the list before continuing
git commit -m "Prepare Nevisar OCR 0.4.0"
gh repo create erfan-esteki/Nevisar-OCR --public --source=. --remote=origin
git push -u origin main
```

Use GitHub Settings to protect main and configure the production environment. Run CI and the manual gate. Create a signed tag only from the reviewed production commit. The following commands are a draft procedure, never run on the evaluation binaries. Set RELEASE_DIR to a reviewed production-only folder with signed and verified assets and refreshed checksums.

```sh
git tag -s v0.4.0 -m "Nevisar OCR v0.4.0"
git push origin v0.4.0
gh release create v0.4.0 --repo erfan-esteki/Nevisar-OCR --verify-tag --draft --notes-file docs/RELEASE-DRAFT.md "$RELEASE_DIR"/*
```

Review filenames, signatures, MIME types, changelog and installation paths on the draft. After separate publication approval mark stable/latest through the Releases UI. Neither a GitHub-generated source ZIP nor this review archive is an update payload.

## Recheck the upload set

After staging, run `python tools/review_tree.py ../inventory.tsv`. It flags machine-local paths, selected credential formats, unexpected media and files ≥1 MiB. Review all remaining binary fixtures and history manually. From a Git-free archive run this before building, or use a fresh extraction. The review report lives outside the tree to avoid including itself. It is a heuristic check. Never put the inventory or local documents into release artifacts.
