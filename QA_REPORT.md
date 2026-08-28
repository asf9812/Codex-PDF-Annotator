# PDF Studio v3.0 AI Studio M3 — QA Report

M3 adds desktop `.pdf` file association to the hosted PWA while preserving M2 AI Studio routing.

Validation performed:
- Manifest parses and contains one PDF `file_handlers` entry with action inside app scope.
- `app.js`, `pwa-shell.js`, and `server.mjs` pass JavaScript syntax checks.
- PDF launch handler routes `FileSystemFileHandle.getFile()` results into the existing `openFileAsDocument()` path.
- MIME-only and extension-only PDF files are accepted; unrelated file types are rejected.
- Service-worker cache version bumped to M3.
- Default Gemini model remains `gemini-3.7-flash`.
- Existing server-side hosted Gemini/OpenAI architecture remains unchanged.
- No API keys were inserted into source.
