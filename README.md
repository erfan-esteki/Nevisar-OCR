<img src="src/nevisar/about/logo.png" width="90" alt="Nevisar OCR">

# Nevisar OCR | نویسار

**نسخهٔ آزمایشی ۰٫۴٫۰ برای تشخیص متن چاپی فارسی در Windows و Android**  
[راهنمای فارسی PC](docs/PC.md) · [راهنمای Android](android/README.md) · [Windows acceptance](docs/WINDOWS.md) · [Developer guide](docs/DEVELOPMENT.md) · [Changelog](CHANGELOG.md)

تشخیص سطر و چیدمان، فارسی و انگلیسی، نیم‌فاصله، ارقام، جدول، شعر و ترتیب راست‌به‌چپ با شش مدل محلی انجام می‌شود. برای دست‌خط طراحی نشده است. در نسخهٔ Android اجرای واقعی روی گوشی هنوز تأیید نشده و بسته امضای آزمایشی دارد. از اسناد حساس در آزمون استفاده نکنید.

<img src="android/evidence/home-light.png" width="235" alt="Light import"> <img src="android/evidence/home-dark.png" width="235" alt="Dark import"> <img src="android/evidence/table-dark.png" width="235" alt="Table">

Offline Chromium renders with a mock Android bridge. [PC About](android/evidence/pc-light.png) · [Inspect a page](android/evidence/debug-dark.png) · [Logo variants](android/evidence/icons.png)

## English overview

Nevisar OCR reads printed Persian books, mixed-script pages, tables and poetry on Windows x64 and Android arm64. It combines layout and line detection, Persian recognition with an English auxiliary reader, RTL ordering, optional digit review and ZWNJ suggestions. Review numbers, reading order and table boundaries manually. Handwriting is outside this release. The seven-page benchmark is synthetic. Android native execution, thermal behavior and real-camera accuracy remain unverified. See [measured limitations](android/AUDIT.md).

OCR needs no login, activation, API key or network once the pack is installed. There is no analytics client. Only explicitly invoked update checks contact GitHub. External links, clipboard and Android share destinations use other apps. Delete private debug files and clear Android history when done. [Security](SECURITY.md)

## Android test installation and source build

Use a dedicated ARM64 Android 9+ test phone with 4096-byte pages. Verify the independently supplied checksum and install only the main test APK with `adb install Nevisar-OCR-0.4.0-Android-arm64.apk`. It is temporarily debug-signed. A prior test certificate may require export and uninstall first. Do not install the test runner for everyday use. Turn off networking, open a local image or PDF, inspect text and export via the system picker. Serial is default. Optional parallel layout trades RAM for host speed. The last document persists locally.

With the prepared weights below, follow [Android build and test](android/DEVELOPMENT.md) for JDK 21, SDK terms, tools, test signing and device gates. The source checkout omits dependencies, models and installers. The full test APK includes all models. Production trust and publication are pending.

## Model inventory

| Relative to weights/ | Bytes | SHA-256 |
|---|---:|---|
| `book/couplets.onnx` | 7,651,657 | `dde9a28ca81d40702cce02293f76321425727a976eb74cddb74b15693f649139` |
| `book/english.onnx` | 7,851,242 | `4fe33db7096d5f684c4432f857f395c82a6cdfae783bee493aff207ee1e888fb` |
| `book/layout.onnx` | 171,722,087 | `64adb853ad237a360abba97dbebd40e57e6074368c1ad6673b11430e9d0a565d` |
| `book/lines.onnx` | 4,826,590 | `6e58ad7b36ebe196f8dfabc26bb5a47e2dde247d8aba0c084149a00ef67af85e` |
| `book/tables.onnx` | 7,758,305 | `d57a942af6a2f57d6a4a0372573c696a2379bf5857c45e2ac69993f3b334514b` |
| `models/v10.onnx` | 23,339,550 | `98208e30cc78d10baa4db833f6152904b70ff36d9690fb96dc310ae23e15d144` |

Use `python tools/prepare_weights.py weights --verify-only` on a preloaded pack. [Provenance](MODELS.md) · [Distribution policy](docs/RELEASE.md) · [Release draft](docs/RELEASE-DRAFT.md)

Nevisar OCR 0.4.0 · Windows x64 · Printed Persian OCR. Open the local Contact and Donate panel with `nevisar --about`.
The v10 weights are unchanged. No account, activation, API key or network access is needed during inference.
See [NOTICE](NOTICE), [LICENSE](LICENSE) and [model provenance](MODELS.md).

Future GitHub plan only — owner `erfan-esteki`, repository name `Nevisar-OCR`. No repository or release is announced.
The compatible Python package, import and CLI remain `nevisar`.

## Licensing and PC updates

Erfan Esteki licenses original Nevisar OCR code under [MIT](LICENSE). The derived reader, document engine and adapted
Persian code remain Apache-2.0. Both sets of conditions apply. Models, test material and Windows wheels have separate
terms. Read [scope and distribution cautions](licenses/SCOPE.md) and [NOTICE](NOTICE) before redistribution.
[PC updates](docs/UPDATES.md) are manual and opt-in. This build has no production signing key and refuses remote installs.

## Windows x64 · PowerShell · Python 3.12

Use a new virtual environment. Install a 64-bit Python 3.12 and the Microsoft Visual C++ x64 runtime
required by ONNX Runtime. Use UTF-8 for redirected Persian text. Run these commands at the project root.
Both PC ZIPs contain the weights and built wheel. Only the Windows ZIP includes wheelhouse. In that ZIP go directly to Install and run fully offline.

### Prepare once on a connected computer

The Windows dependency lock pins the exact wheels for CPython 3.12 x64.
Use the supplied Nevisar OCR wheel next to this README, or build it from the checkout as shown below.
Skip either download if the corresponding folder has already been supplied.

```powershell
py -3.12 -m venv .venv
$py = ".\.venv\Scripts\python.exe"
$env:PYTHONUTF8 = "1"
$env:ORT_DISABLE_TELEMETRY = "1"
& $py -m pip download --only-binary=:all: --require-hashes -r windows-cp312.lock -d wheelhouse
& $py -m pip install --no-index --find-links wheelhouse --require-hashes -r windows-cp312.lock
& $py -m pip install --no-index --no-deps .\dist\nevisar-0.4.0-py3-none-any.whl
& $py tools\prepare_weights.py weights
```

For source-only checkouts, build the local wheel before the above installation using
`py -3.12 -m pip wheel --no-deps . -w dist` on the connected machine.
The explicit preparation tool fetches only the six pinned ONNX files and checks their SHA-256.
It refuses to overwrite a mismatched model. Move the project including weights, dist and wheelhouse
to the offline PC. Do not copy the virtual environment.

### Install and run fully offline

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
.\.venv\Scripts\nevisar.exe benchmarks\printed\00.png
.\.venv\Scripts\nevisar-bench.exe benchmarks\printed\truth.jsonl -o runs\lines.json
.\.venv\Scripts\nevisar-bench.exe benchmarks\printed\page_truth.jsonl --pages -o runs\page.json
.\.venv\Scripts\nevisar-debug.exe benchmarks\printed\page.png -o runs\debug
```

Open `runs\debug\index.html` locally. The debugger also accepts a PDF and `--page 2` (one-based).
Blue boxes are raw layout regions. Each numbered detection links by ID to a crop, role, reader,
uncalibrated score and position in reading order. JSON includes the visual and logical strings.
The crops include the detector margins before the reader's internal preprocessing.
Reports contain document text and crops. Use a private output folder and delete after review.
Use new output names for each run. No reports are uploaded.

To process a book, use `nevisar exam.pdf --pages 1-5 -o runs/book` or `nevisar scan.png --page -o runs/scan`
with the environment activated. Use separate fresh output directories. Model root precedence is
`--model-dir`, then `NEVISAR_MODEL_DIR`, then `weights` relative to the working directory.
`nevisar --model custom.onnx line.png` explicitly allows an unverified custom local reader for line images only.
Use only trusted models. The Python API is `nevisar.NevisarOCR("weights/models/v10.onnx")`.
The legacy cache interface requires the optional cache extra and uses local files only.
Nevisar OCR sets the process-wide ONNX telemetry opt-out before importing the runtime.
For embedding, set ORT_DISABLE_TELEMETRY=1 before any library imports ONNX Runtime.

## Evaluation contract

Use UTF-8 JSONL, one record per raster image, with a unique string id, reference text in logical Unicode order,
optional image path relative to the manifest (default id) and optional group.

```json
{"id":"q1","image":"q1.png","text":"کدام گزینه درست است؟","group":"exam"}
```

Line mode runs the original v10 reader with splitting disabled. Page mode joins the lines selected by the
single-page analysis in reading order with a newline. It excludes book-wide rules and export formatting.
Use literal JSON newline escapes in page labels. Detection misses contribute deletions.
The six original synthetic prompts were rendered in four Noto families with Pango and fallback fonts.
The page reuses six of those lines. These fixtures are for regression only, not a real-world accuracy claim.
No school data or handwriting is included.

Records are sorted by id with CPU inference and single-thread OpenCV and ONNX sessions.
There is no sampling. Scores use summed per-record Levenshtein distances over total reference units, in percent.
Raw CER counts Unicode code points. WER splits on whitespace. Normalization applies NFC, ي → ی,
ك → ک and whitespace collapse. No-space CER also strips spaces and ZWNJ. Digit CER uses Unicode decimal
characters in order without folding digit scripts. Digit accuracy is max(0, 100 − digit CER).
A missing denominator yields null. Digit scores do not measure separators or field placement.
The JSON stores counts, group scores, input hashes, versions and predictions. Timing is deliberately excluded.

## Development

Install this checkout with `python -m pip install ".[dev]"`. Set NEVISAR_MODEL_DIR to the six-file pack
for model-dependent tests. Run `python -m pytest -q -rs`, `ruff check` and `ruff format --check`.
Without the pack, integration tests can skip. No public release or name registration is configured.

## PC examples

From an activated environment run the following in separate fresh folders.

```powershell
nevisar benchmarks/suite/cases/table.png --page --persian --tables-json -o runs/grid
nevisar-debug benchmarks/suite/cases/table.png -o runs/view
nevisar benchmarks/suite/cases/book.pdf --persian --repair-zwnj --serial -o runs/book2
python benchmarks/suite/gate.py
```

Use tables.json for RTL rows, cell spans and geometry. Inspect the purple boxes and
the HTML table. The new book.txt follows RTL grid order in the full text stream.
The optional persian.json preserves raw text alongside the canonical view. The small
prefix list can misinterpret ambiguous words. Review repairs before using them.
The serial flag disables overlapping layout with detection and recognition.
See [benchmark design](benchmarks/suite/GATES.md) and [PC results](benchmarks/pc/results.json).
The historical reports refer to earlier builds. The Windows kit requires preinstalled x64 Python 3.12
and the VC runtime. No interpreter or developer/test dependencies are bundled.

<!-- contact -->
## ارتباط · Contact

[<img src="src/nevisar/about/email.svg" width="22" alt=""> erfan.esteki.ac@gmail.com](mailto:erfan.esteki.ac@gmail.com)<br>
[<img src="src/nevisar/about/github.svg" width="22" alt=""> GitHub](https://github.com/erfan-esteki/)<br>
[<img src="src/nevisar/about/telegram.svg" width="22" alt=""> Telegram](https://t.me/Erfan_Esteki_AC)<br>

## حمایت مالی · Donate

[صفحهٔ محلی با دکمه‌های کپی](src/nevisar/about/index.html) · `nevisar --about`

**ETH**

`0x35d3767FD08109a3C2d7011666A224bAb241196D`

<img src="src/nevisar/about/ETH.png" width="160" alt="ETH QR">

[کپی در صفحهٔ محلی](src/nevisar/about/index.html#ETH)

**BTC**

`bc1qrdsj84jvx34snajhctq645amts87a4au0awp4w`

<img src="src/nevisar/about/BTC.png" width="160" alt="BTC QR">

[کپی در صفحهٔ محلی](src/nevisar/about/index.html#BTC)

**SOL**

`NJiUmYU7XWKVBi7Rd83CFAne5BJFFcJSVaodrQNdEAa`

<img src="src/nevisar/about/SOL.png" width="160" alt="SOL QR">

[کپی در صفحهٔ محلی](src/nevisar/about/index.html#SOL)

### Nevisar OCR · ظاهر

با `nevisar --window` و Python دارای Tk، سند و پوشهٔ خروجی را انتخاب کنید. آیکن چنداندازه روی Windows و پوستهٔ مستقل پنجره در دسترس است. حالت سیستم در پنجره هنگام انتخاب یا بازشدن روی Windows خوانده می‌شود. در `--about` و گزارش Debug پوسته در مرورگر ذخیره می‌شود.
