# Nevisar OCR | نویسار

**تبدیل کتاب، تصویر و PDF فارسی به متن قابل ویرایش روی رایانه و گوشی**

[دانلود ویندوز ۶۴ بیتی](https://github.com/erfan-esteki/Nevisar-OCR/releases/download/v0.4.0/Nevisar-OCR-0.4.0-Windows-x64.zip) · [دانلود اندروید ARM64](https://github.com/erfan-esteki/Nevisar-OCR/releases/download/v0.4.0/Nevisar-OCR-0.4.0-Android-arm64.apk) · [بررسی فایل‌ها و نسخهٔ سورس](RELEASE.md)

نسخهٔ آزمایشی ۰٫۴٫۰ هر شش مدل را همراه دارد و برای خواندن متن به اینترنت یا حساب کاربری نیاز ندارد. این نسخه برای متن چاپی طراحی شده است. اعداد، ترتیب ستون‌ها و مرز جدول‌ها را بازبینی کنید. برای نصب در ویندوز، فایل ZIP را استخراج کنید و دستورهای زیر را در پوشهٔ `Nevisar-OCR` اجرا کنید. اندروید به صفحهٔ حافظهٔ ۴ کیلوبایتی نیاز دارد. پیش از حذف نسخهٔ قبلی، از سندتان خروجی بگیرید.

## تصاویر محیط برنامه

<p align="center">
  <img src="docs/screenshots/home-dark.png" alt="صفحهٔ اصلی نویسار در اندروید" width="260">
  <img src="docs/screenshots/table-dark.png" alt="خروجی جدول فارسی در نویسار" width="260">
</p>

<p align="center"><em>صفحهٔ اصلی اندروید · بازبینی خروجی جدول فارسی</em></p>

## Printed Persian OCR · v0.4.0

Nevisar OCR runs locally on Windows x64 and Android ARM64. It detects layout and text lines, reads Persian with an auxiliary English reader, and handles RTL tables and poetry. Digit review and Persian half-space (ZWNJ) repair are optional. Review the result before using it, especially on forms or multi-column pages. Handwriting is outside this version.

| Download | Requirements |
|---|---|
| [Windows offline ZIP](https://github.com/erfan-esteki/Nevisar-OCR/releases/download/v0.4.0/Nevisar-OCR-0.4.0-Windows-x64.zip) | Windows x64, Python 3.12 x64 with Tk for the launcher, Visual C++ x64 runtime |
| [Android test APK](https://github.com/erfan-esteki/Nevisar-OCR/releases/download/v0.4.0/Nevisar-OCR-0.4.0-Android-arm64.apk) | Android 9+, ARM64 and 4 KiB memory pages |

Both downloads include the same six ONNX models. Check the [file sizes and SHA-256 values](RELEASE.md) before installing. The [v0.4.0 release](https://github.com/erfan-esteki/Nevisar-OCR/releases/tag/v0.4.0) also includes an **earlier source snapshot**. It predates the document recovery and large-coordinate fixes in the application downloads.

## Windows

Extract the Windows ZIP. Open PowerShell inside the extracted `Nevisar-OCR` folder, where you can see `dist`, `weights` and `wheelhouse`.

```powershell
py -3.12 -m venv .venv
$py = ".\.venv\Scripts\python.exe"
$env:PYTHONUTF8 = "1"
$env:ORT_DISABLE_TELEMETRY = "1"
$env:HF_HUB_OFFLINE = "1"
$env:NEVISAR_MODEL_DIR = (Resolve-Path .\weights).Path
& $py -m pip install --no-index --find-links wheelhouse --require-hashes -r windows-cp312.lock
& $py -m pip install --no-index --no-deps .\dist\nevisar-0.4.0-py3-none-any.whl
& $py -m pip check
& $py tools\prepare_weights.py weights --verify-only
.\.venv\Scripts\nevisar.exe --window
```

Choose a document and a new output folder. For a CLI example, run this in the same session.

```powershell
.\.venv\Scripts\nevisar.exe benchmarks\suite\cases\table.png --page --tables-json --persian -o runs\grid
```

Use `--serial` to avoid overlapping layout and recognition. The Windows package includes the Persian instructions in `docs/PC.md`.

## Android

Export your previous results before uninstalling a differently signed test build. Install the APK through Android’s installer. Import images or a PDF, or capture a page. Review text and tables before saving or sharing. TXT and DOCX include your edits. The searchable PDF uses the initial recognition layer. JSON includes structured results. Only the last document is retained as local history.

Layout runs serially by default. The optional parallel setting used more memory in Linux tests. This test-signed build cannot run OCR on 16 KiB devices.

## Privacy and limitations

OCR requires no account, API key or network. Update checks contact GitHub only when requested. Production update keys are unconfigured. External links and share destinations may use the network. Keep debug reports private because they contain text and crops.

The [evaluation results](RELEASE.md) use synthetic pages on Linux. Native Windows, Android camera performance and phone thermals remain unverified.

## مشارکت · Contributing

گزارش خطا و پیشنهاد بهبود را در Issues ثبت کنید؛ برای خطای OCR یک نمونهٔ مصنوعی یا صفحهٔ بدون اطلاعات شخصی بفرستید و پلتفرم و نسخه را بنویسید. سورس نسخهٔ ۰٫۴٫۰ داخل فایل `Nevisar-OCR-0.4.0-GitHub-ready.zip` در همین ریپو و ریلیز است؛ راهنمای توسعه و تست داخل همان بسته (`CONTRIBUTING.md`) آمده است. هرگز سند واقعی دانش‌آموز، توکن یا فایل امضا را ارسال نکنید.

## تغییرات نسخه‌ها · Changelog

نسخه‌های قابل دانلود و توضیح تغییرات هر نسخه در [Releases](../../releases) منتشر می‌شود؛ خلاصهٔ تغییرات در [CHANGELOG.md](CHANGELOG.md) است.

## License

Original code and artwork are MIT. The derived OCR components and six models retain Apache-2.0 terms. Third-party dependencies have separate terms. See `LICENSE`, `NOTICE` and `licenses/` in the Windows package and the Android license screen.

<!-- contact -->
## ارتباط · Contact

[erfan.esteki.ac@gmail.com](mailto:erfan.esteki.ac@gmail.com)<br>
[GitHub](https://github.com/erfan-esteki/)<br>
[Telegram](https://t.me/Erfan_Esteki_AC)<br>

## حمایت مالی · Donate

**ETH** `0x35d3767FD08109a3C2d7011666A224bAb241196D`

**BTC** `bc1qrdsj84jvx34snajhctq645amts87a4au0awp4w`

**SOL** `NJiUmYU7XWKVBi7Rd83CFAne5BJFFcJSVaodrQNdEAa`

برای کپی نشانی‌ها و نمایش کدهای QR، بخش حمایت در برنامه یا دستور `nevisar --about` را در محیط فعال ویندوز باز کنید.
