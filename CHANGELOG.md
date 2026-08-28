# v3.0 AI Studio M3.4 Corrective

## Main AI Review UI & Options
- Restored missing AI option helper functions (`aiTaskButtons`, `aiProviderOptions`, `aiScopeOptions`, `aiFormatOptions`) in `openAiWorkspace`.
- Restored standard AI Review workspace modal layout and synchronized progress feedback with the background AI Job Manager.

## Recovery Architecture
- Normalized recovery payload source serialization to array representation, ensuring clean compatibility with `restoreRecoveryEntry()` and write-once IndexedDB binary persistence.

## Large Document File-Size Detection
- Fixed Large Document Mode byte heuristic to inspect `src.bytes` (with fallback to `src.data`), ensuring accurate large-file activation.

## PWA & Diagnostic QA
- Bumped PWA service-worker cache version to `pdf-studio-v3.0-aistudio-m3.4`.
- Updated Image AI smoke test to validate active Job Manager lifecycle and background job execution.

# v3.0 AI Studio M3

## Desktop PDF file association
- Added PWA `file_handlers` registration for `application/pdf` / `.pdf`.
- Added `launchQueue` handling so PDFs opened from Windows/macOS use the existing PDF Studio document loader.
- Multiple PDFs delivered in one launch open as PDF Studio document tabs through the existing tab workflow.
- Added desktop install guidance explaining that the user must choose PDF Studio as the OS default PDF app after installing the PWA in a supported Chromium browser.
- Bumped the service-worker cache version so deployed M3 clients receive the new manifest and scripts.

## Preserved from M2
- Google AI Studio server-side Gemini secret support.
- Optional server-side OpenAI secret support.
- Automatic / Hosted / Personal provider access modes.
- Default Gemini model remains `gemini-3.7-flash`.
- Existing PDF, markup, Image AI, Review Note, takeoff, review-log, comparison, OCR, project, export, and mobile/PWA behavior remains authoritative.
