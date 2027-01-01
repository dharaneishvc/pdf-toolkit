# PDF Toolkit Verification

Verified locally on Windows with Node.js 24 on 2026-12-28. This report applies only to this repository.

| Check | Result |
| --- | --- |
| Supported catalog | 26 tools |
| Unit tests | 78 passed |
| Desktop/mobile browser cases | 20 passed |
| Locked dependency install | `npm ci` passed |
| Source lint | Passed with no warnings |
| TypeScript and production build | Passed |
| Dependency audit | Zero reported vulnerabilities at verification time |
| Editor diagnostics | No errors |

## Verified Coverage

- Generated PDF/form fixtures, page ranges, merge/order/repetition, extraction/deletion/duplication, selected rotation, resize/crop/blank insertion, metadata, composition, forms, splitting, and invalid inputs, including malformed ranges (`0`, `-1`, `5-3`, `1,,2`), encrypted/empty/corrupt files, non-Latin text, bad JSON, and limit boundaries.
- Painted PDF.js previews, actual merge/split downloads, text extraction, PNG page exports, form fill/flatten, exact attachment-content roundtrips, PNG-to-PDF/image overlays, and result reuse.
- Offscreen print-intent rendering passed an additional three repeated runs per viewport during regression repair.
- All tool navigation, corrupt-input rejection, invalid ranges, source retention after failed imports, and reader/writer compatibility for tested fixtures.
- Metadata-only IndexedDB history, retention cap, clearing, favorites persistence, and a fixed database name at the storage layer.
- Axe accessibility scans, desktop/mobile horizontal-overflow checks, and reviewed screenshots for tested states.
- Workflow/dependency YAML parsing and least-privilege Pages deployment gates.
- Live development smoke check with rendered sample pages and a downloadable merge result.

## Reproduce

Run inside this repository:

```sh
npm ci
npm run check
npm audit --audit-level=high
npx playwright install chromium
npm run test -- --reporter=default --reporter=junit --outputFile=test-results/unit.xml
npm run test:e2e
```

Reports are generated in ignored `playwright-report/` and `test-results/` directories. Unit and browser JUnit files were confirmed present. Browser artifacts use `test-results/browser/` so browser startup does not erase unit reports. Counts above describe the recorded full verification run, not a claim that every subsequent documentation edit reran browser tests.

## Warnings and Unverified Requirements

Large PDF parser/worker bundles also exceed Vite's advisory chunk-size threshold. These are not build failures or a claim of optimal load performance.

The [2026-11-11 main GitHub Actions run](https://github.com/dharaneishvc/pdf-toolkit/actions/runs/43051708740) passed install, audit, unit tests, lint, and build, then failed while `playwright install --with-deps` attempted to reach Ubuntu apt mirrors with DNS resolution errors. Browser tests and Pages deployment were skipped; the Pages URL returned 404. The workflow now pins `ubuntu-24.04` and installs Chromium without the apt dependency step, but that fix still requires a successful live rerun. Jenkins has not been executed. Pages settings, required PR checks, an isolated Jenkins Multibranch runner/webhook, and a distribution-license choice require owner setup. No paid/cloud API or GitHub credit-funded call was used.

Safari/Firefox certification, hostile-file penetration testing, production-load testing, full PDF standards fidelity, signature validation, and secure redaction/sanitization were not verified. Crop boxes, overlays, and standard metadata clearing can leave recoverable content; rewrites may invalidate signatures. See the [README](README.md) for limitations, [Architecture](docs/ARCHITECTURE.md) for HLD/LLD/local BE/DB design, and [Operations](docs/OPERATIONS.md) for deployment.

## Local App Status

The development server is stopped. Restart from this repository with `npm run dev -- --port 5175`, then open http://localhost:5175/. Documents remain in browser memory; IndexedDB stores preferences and job metadata only.