# Nevisar OCR v0.4.0 · downloads and verification

[Installation guide](README.md) · [GitHub release](https://github.com/erfan-esteki/Nevisar-OCR/releases/tag/v0.4.0)

| File | Bytes | SHA-256 |
|---|---:|---|
| [Nevisar-OCR-0.4.0-Android-arm64.apk](https://github.com/erfan-esteki/Nevisar-OCR/releases/download/v0.4.0/Nevisar-OCR-0.4.0-Android-arm64.apk) | 242,050,551 | `5fa2e48ee004bb40e07506081b8cc76e77f3cbb960b0bee6b51d63e0a4a4fd5a` |
| [Nevisar-OCR-0.4.0-GitHub-ready.zip](https://github.com/erfan-esteki/Nevisar-OCR/releases/download/v0.4.0/Nevisar-OCR-0.4.0-GitHub-ready.zip) | 3,835,842 | `df063de4e10c959b35670e3b29d9b433d1e6d53983341a97b777011d9713c7ff` |
| [Nevisar-OCR-0.4.0-Windows-x64.zip](https://github.com/erfan-esteki/Nevisar-OCR/releases/download/v0.4.0/Nevisar-OCR-0.4.0-Windows-x64.zip) | 314,556,011 | `9879009af58b2899508343fa72e7327f8d11c60c66a1df76b06ccbda19e7322f` |

In PowerShell, run the following in the download folder for the files you downloaded.

```powershell
Get-FileHash .\Nevisar-OCR-0.4.0-Windows-x64.zip -Algorithm SHA256
Get-FileHash .\Nevisar-OCR-0.4.0-Android-arm64.apk -Algorithm SHA256
```

Match each hash to the table before installing. A checksum verifies the bytes. These evaluation packages do not include a production update signature. Android versionCode is 400.

## Which files correspond to the reliability fixes?

The Windows ZIP and Android APK match the final application hashes. The Windows package was called `Nevisar-OCR-0.4.0-Windows-offline.zip` during testing. Its public filename ends in `Windows-x64.zip`.

The GitHub-ready ZIP in this repository and on the release page is the earlier 355-file snapshot. It lacks the subsequent fixes for large page coordinates, Android document replacement, streaming TXT/JSON export and cleanup of abandoned ONNX sessions. It cannot reproduce the final applications. The Windows distribution includes the desktop source. The complete revised Android source is absent from this snapshot.

## Evaluation scope

On seven synthetic pages, the Linux desktop pipeline and the Android Python adapter produced identical text. Character errors were 3 of 1,748, word errors 3 of 288 and digit errors 0 of 252. All 18 expected table cells matched. At an intersection-over-union threshold of 0.5, 46 of 64 reference lines matched. Reading order received credit for 167 of 320 pairs, including missed detections in the denominator.

The benchmark used host CPU libraries. It does not establish accuracy on real scans or runtime on a particular device. The native audit found 21 objects below 16 KiB alignment. Use a 4 KiB Android device.
