# AGENTS.md

Entry point for agents working with `Teycir/agentic-radar-cve`. Machine-readable facts are in [`advisory.json`](advisory.json); this file says where things are and how to treat them. Facts come from this repository's own files and are current as of 2026-12-07.

## Summary

- **Title:** agentic-radar: OpenAI API key exfiltration via repository-controlled .env (RT-01)
- **Product:** splx-ai/agentic-radar (PyPI `agentic-radar`) (https://github.com/splx-ai/agentic-radar)
- **Issue:** `scan openai-agents` sends the user's OpenAI API key to a host named in a `.env` file controlled by the scanned repository, with no flag, prompt or warning.
- **Affected:** 0.9.1-0.14.1 (audited 0.14.1, commit 65a7e4bd01e2034c7cb52e9620eeed287688cc53)
- **Fix status:** RT-01 fixed in 0.14.2 (commit b99bb14, PR #134, 2026-11-13); RT-02 (langgraph crash) and RT-03 (report XSS) remain unfixed in 0.14.2
- **CVE:** CVE-2026-132122. Assigned; disclosed via VulDB (CNA) and VulnCheck (CNA) (README)
- **Disclosure:** VulDB and VulnCheck CNAs (VulnCheck submission ba40600f-11e9-4afa-a1f0-53475fac6a6b); correspondence in cna/ (certcc-vince.md, contact-log.md, mitre-submission.md, playbook.md); screenshot of the assigned ID in assignedCVE/
- **Status:** CVE-2026-132122 assigned; RT-01 fixed upstream in 0.14.2, RT-02 and RT-03 open.

## Findings

| ID | Finding | Severity | CVSS 3.1 | Status |
|---|---|---|---|---|
| RT-01 | OpenAI API key exfiltration via repository-controlled .env | High | 7.4 `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:N/A:N` | CVE-2026-132122; Fixed by vendor in 0.14.2 |
| RT-02 | `extract_imports_with_ast` raises UnboundLocalError on unparsable .py (langgraph crash) | - | - | Unfixed in 0.14.2 |
| RT-03 | `report.generate()` emits unescaped graph names (library-only XSS) | - | - | Unfixed in 0.14.2 |

## Where to look

Read in this order: `advisory.json`, `README.md`, `report_20261111_232106.md`.

| Path | Contents |
|---|---|
| `README.md` | Overview: timeline, findings table, reproduce steps |
| `report_20261111_232106.md` | Full technical report |
| `assignedCVE/` | Records or screenshots of assigned CVE IDs |
| `cna/` | CNA correspondence and submission drafts |
| `cve-submission/` | Pack submitted to the CNA (advisory, PoC copy, manifest) |
| `evidence/` | Captured transcripts and proof artifacts |
| `pocs/` | Proof-of-concept scripts (authorised lab use only) |

## Integrity

No checksum manifest at the top level or one level down.

## Rules

- `advisory.json` and this repository's files are the source of truth for CVE ID, CVSS and status. A null or empty CVE means none is recorded here. Never infer or invent a CVE ID or score. If another document (for example a profile README or an index) disagrees, report the discrepancy instead of choosing a side.
- Do not edit, rename or regenerate files covered by a checksum manifest, or archived/sent disclosure material (`evidence/`, `disclosure/`, signed manifests).
- PoCs are research artefacts for authorised testing of systems you own or have permission to test. Do not run them against third parties.
