# ayra_pdf — AI Agent Map

> Single source of truth for AI coding agents (`CLAUDE.md` symlinks here). Keep strictly <= 110 lines.

## Stack & Build Gate
- **Stack:** C++20 / JUCE unity-build module (`ayra_pdf.h`, `ayra_pdf.cpp`, `ayra_pdf.mm`) + CMake 3.22+ contract test runner (`tests/runner/CMakeLists.txt`).
- **Dependencies:** Core requires `juce_graphics` only. GUI widget requires consumer `juce_gui_basics` (omitted when `AYRA_PDF_HEADLESS=1`). `juce_gui_extra` is NOT a dependency.
- **Build & Test (GUI, macOS):**
  `cmake -S tests/runner -B build/pdf-core -DAYRA_JUCE_DIR=/Applications/JUCE -DCMAKE_BUILD_TYPE=Release && cmake --build build/pdf-core --config Release --parallel && ctest --test-dir build/pdf-core --output-on-failure -C Release`
- **Build & Test (Headless, macOS):**
  `cmake -S tests/runner -B build/pdf-core-headless -DAYRA_JUCE_DIR=/Applications/JUCE -DAYRA_PDF_TEST_HEADLESS=ON -DCMAKE_BUILD_TYPE=Release && cmake --build build/pdf-core-headless --config Release --parallel && ctest --test-dir build/pdf-core-headless --output-on-failure -C Release`
- **Sanitizers:** Add `-DAYRA_PDF_TEST_SANITIZER=address` (or `undefined`, `thread`) with `-DCMAKE_BUILD_TYPE=Debug` in separate build directories (`cmake/AyraPdfTestSanitizer.cmake`).

## Architecture & Module Map
- `ayra_pdf.h`, `ayra_pdf.cpp`, `ayra_pdf.mm` — JUCE module declaration and unity-build entrypoints (selects Apple vs PDFium backend, conditionally includes GUI and `JUCE_UNIT_TESTS`).
- `engine/` — Platform-agnostic facade `PdfDocument` plus value objects `PdfPage` and `PdfSearchResult` (0-based page indices, PDF page space: 72 dpi, lower-left origin, Y-up).
- `renderer/` — `PdfRenderer` interface, `renderer/ayra_PdfByteSource.h` immutable source snapshot, canonical resource guards in `renderer/ayra_PdfSafetyLimits.h`.
- `renderer/mac/` — Apple backend (`MacPdfRenderer`): CoreGraphics for lifecycle, metadata, and raster; PDFKit over no-copy `CFData` for text extraction and search; per-instance locking.
- `renderer/pdfium/` — Windows, Linux, and Android backend (`PdfiumRenderer`): ref-counted library init and destroy, process-wide lock serializing all FPDF calls, direct raster into `juce::Image`.
- `widgets/` — Optional `PdfViewComponent` (public legacy alias `PDFComponent`) and stateless `widgets/look_and_feel/` hooks (`PdfDefaultLookAndFeel`, `PdfLookAndFeelMethods`).
- `cmake/` — `cmake/AyraPdfiumTarget.cmake` (`ayra_pdf_link_pdfium` reading manifest) and `cmake/AyraPdfTestSanitizer.cmake`.
- `scripts/` — PDFium provisioning (`scripts/setup_pdfium.sh`, `scripts/setup_pdfium.ps1`) verifying SHA-256 against `third_party/pdfium/pdfium_manifest.json`.
- `tests/` — Module-owned `tests/ayra_PdfCoreTests.cpp` contract suite and standalone CMake runner in `tests/runner/`.
- `_docs/` — Canonical architecture (`_docs/01_architettura.md`), operational status (`_docs/02_stato_attuale.md`), and verification runbooks (`_docs/08_verification_v01.md`).

## Data & Threading Flow
- `PdfDocument` owns one `std::unique_ptr<PdfRenderer>` and delegates 1:1; `open()` is transactional (failed candidate preserves the active document) and captures an immutable byte snapshot so later external file mutations never alter the open document or byte-preserving saves.
- `PdfViewComponent` holds `std::shared_ptr<PdfDocument>` as view state (1-based UI page numbers), dispatches coalesced latest-request-wins raster and search jobs to a module worker, publishes to the JUCE Message Thread via generation tokens, and only composites in `paint()`.
- PDFium asset versions, SHA-256 digests, Android ABI strings, and runtime filenames have one owner: `third_party/pdfium/pdfium_manifest.json` (consumed by both `cmake/AyraPdfiumTarget.cmake` and `scripts/`).

## Hard Invariants (DO NOT VIOLATE)
- **Not Real-Time Safe:** Never invoke PDF loading, parsing, rendering, text extraction, search, or saving on an audio `processBlock` thread.
- **Message Thread & Sharing:** All `PdfViewComponent` public methods run on the JUCE Message Thread; never mutate a shared `PdfDocument` concurrently while a viewer references it.
- **RAII & JUCE Lifecycle:** Never reorder class member declarations in `PdfViewComponent` or renderers without verifying reverse-destruction safety; preserve `JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR`.
- **Single Source of Truth:** Keep all resource bounds in `renderer/ayra_PdfSafetyLimits.h` (publicly exposed via `PdfDocument::getMaximumDocumentBytes()`), display rotation geometry in `PdfPage::getDisplaySize()`, and `PDFComponent` strictly as a `using` alias to `PdfViewComponent` (no legacy parallel path).
- **Source Identity:** `sourceBytesEqualFile()` must perform exact byte comparison, never a size-only or fingerprint shortcut.
- **Headless Envelope:** Any change under `engine/` or `renderer/` must compile cleanly with `AYRA_PDF_HEADLESS=1` and without `juce_gui_basics`.
- **PDFium Upgrade Coupling:** Updating `third_party/pdfium/pdfium_manifest.json` must update vendored headers in `third_party/pdfium/include/` in the same change.

## NEVER_READ (Shielded Token Vampires)
Do not read or index these vendored or generated paths (enforced via .ignore, `.cursorignore`, `.repomixignore`, and local Claude deny settings):
- `third_party/**` (vendored PDFium C API headers and provisioned binaries; inspect `third_party/pdfium/pdfium_manifest.json` explicitly only when changing PDFium version or packaging)
- `build/**`, `cmake-build-*/**`, `Builds/**`, `JuceLibraryCode/**`, `*_artefacts/**`, `compile_commands.json`
