# Current validation — original-English source audit

> The [second December review](depth-review-2026-12-27.md) records the latest passage checks. The [current integrity report](original-english-audit-validation.json) and [fold-in report](foldin-validation.json) cover the updated files. Descriptions of earlier scans and browser checks below retain their original scope.

The English runtime passes the existing-skill fold-in checks in [foldin-validation.json](foldin-validation.json), including all-English SKILL.md/references, the response-language rule, links, routing, budgets, MIT license, and discovery link. The [published inventory](published-layout.json) names five sources, two guides and the examples directory. The [shared report](generic-validation.json) checks their roles and links. The local checker passes through every layout error and compares each named source with its expected section count.

The earlier local-draft reports are preserved under local-draft-2026-10-13/. They describe the Chinese draft, not this runtime. The original reading and coverage records remain historical. The [October source audit](original-english-audit.md) preserves the initial corrections. See [English revision](english-release.md) for scope and publication authorization.

HTML/SVG files are unchanged by this source audit. The earlier page-checks.json records 15 actual calculation, invalid-input, preset, and keyboard assertions, with screenshots inspected at wide and narrow widths. That evidence does not establish learning efficacy.

Independent model behavior (baseline/core/core+references), host import, learning efficacy, and Mermaid rendering remain unrun. No passing model scores or retrieval traces have been invented.

Reproduce structural checks with: `python3 fidelity-ledger/validate-foldin.py <Books-to-Skill-Refs-root> <skill-root>`. The adapter also saves the unmodified generic validator result.

Source-audit coverage and runtime correspondence pass in [original-english-audit-validation.json](original-english-audit-validation.json). Reproduce with `python3 fidelity-ledger/validate-source-audit.py <skill-root>`. This checks inventory integrity, not source interpretation truth. The core scan has no findings; the reference scan retains nine LOW legacy external links and no HIGH findings. The complete package is checked together, including its worked examples.

## Second comparison on 27 December 2026

The [first December review](source-review-2026-12-27.md) left 393 inventoried units. The [revised inventory](original-english-claim-audit.json) now contains 509. It adds 116 units and updates 13 of the earlier units, retaining the stable IDs and prior wording. The current location is in `final_line`. Fields beginning `pre_depth_2026_12_27_` preserve earlier values. Each new or revised unit in a book file has an English PDF locator. A scope note or an index row still serves its editorial purpose.

The [span list](original-english-reading-spans.json) retains all 336 earlier records and adds 502 distinct page intervals from the [new reading ledger](depth-2026-12-27/reading-ledger.json). The last interval revisits eleven lines on transfer in *How Learning Works* and contributes no new source lines. Re-extraction of the five English PDFs with PyMuPDF 1.28.0 reproduced their page caches, both December sets of raw intervals and their SHA-256 digests. The earlier October cache used different coordinates. Its 214 historical digests are preserved and were not reproduced here. Rendered figures and tables are identified in the [second review](depth-review-2026-12-27.md). A text checksum cannot verify an interpretation of a diagram.

See the [current allocation](depth-allocation-2026-12-27.md) for measured reference sizes. The content review left the core, external links and interactive assets intact. The subsequent layout review updated the validation program.
