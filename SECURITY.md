# Security Policy

## Scope

BARE maps security scanner findings to Metasploit modules via offline semantic search. Its threat model covers attacker-controlled input from the `findings.json` schema (field lengths, malformed JSON, oversized payloads). The adapter scripts (`adapters/`) accept external scanner output and are the widest attack surface; the Rust binary itself is read-only with no network access, no file writes, and no persistent state.

Out of scope: the embedded Metasploit corpus content (third-party data), the bundled model weights (sentence-transformers/all-MiniLM-L6-v2, Apache-2.0 licensed).

## Supported versions

Only the latest released version on the `main` branch receives security fixes.

## Reporting a vulnerability

**Do not open a public GitHub issue for security findings.**

Email: nicholas@nuclide-research.com

Include:
- A description of the vulnerability and its impact.
- Steps to reproduce or a proof-of-concept input file.
- `bare --version` output.
- Any suggested fix (optional).

You will receive an acknowledgement within 2 business days.

## Response SLAs

| Severity | Acknowledgement | Fix target |
|----------|-----------------|------------|
| Critical | 1 business day  | 7 days     |
| High     | 2 business days | 30 days    |
| Medium   | 5 business days | 90 days    |
| Low      | Best effort     | Next release |

## Known hardening notes

- `adapters/nmap/nmap_to_bare.py` uses `defusedxml` when available for hardened XML parsing. Without it, the script warns at startup and falls back to the standard library parser, which is not protected against billion-laughs XML inputs. Install with `pip install defusedxml`.
- Input size is capped at 256 MB before JSON parsing. Oversized inputs are rejected immediately.
- All subprocess argument lists in the adapters avoid shell interpolation. `shell=True` is not used.

## CISA Secure by Design alignment

CISA Secure by Design has three principles: take ownership of security outcomes, embrace radical transparency, and eliminate classes of vulnerabilities. The following describes how BARE addresses each.

**Take ownership of security outcomes**

Input size is capped at 256 MB before JSON parsing begins. Schema validation rejects missing or empty required fields with a clear error. Corpus integrity is checked for magic bytes, format version, vector dimension, and truncation on every load - a corrupt corpus fails at startup, not mid-ranking. Malformed input never degrades silently.

**Radical transparency**

The Limitations section in README states what BARE cannot do: the corpus is frozen at compile time, the model was not fine-tuned on security text, and coverage gaps for AI/ML services and novel attack categories are real. The coverage sentinel reports those gaps explicitly rather than returning noise. Output carries the SHA-256 of the embedded corpus so every result is traceable to the corpus that produced it. This document publishes the disclosure process and SLA commitments.

**Eliminate classes of vulnerabilities**

BARE is written entirely in Rust with no `unsafe` blocks. The Rust compiler eliminates memory safety vulnerabilities - buffer overflows, use-after-free, double-free, integer overflow - at compile time. `cargo audit` in CI rejects builds with known-vulnerable dependencies. `cargo clippy -- -D warnings` rejects code that would otherwise compile with undefined behavior risks.

| CISA SbD Principle | In-repo evidence |
|--------------------|-----------------|
| Take ownership | Schema validation; corpus integrity check; 256 MB input cap; clear error on malformed input |
| Radical transparency | Limitations section in README; coverage sentinel; corpus SHA-256 in output; this document |
| Eliminate classes | Rust (no `unsafe`); `cargo audit` in CI; `cargo clippy -- -D warnings` in CI |

---

## In-repo SSDF practice coverage

The following NIST SP 800-218 (SSDF v1.1) practices have in-repository evidence. This is not a compliance certification - SSDF is a process framework with no accreditation body. Many practices also require GitHub repository settings (branch protection, required reviews, secret scanning) that are outside this file.

| Practice | Evidence |
|----------|----------|
| PO.1.1   | This document (threat model, scope, posture) |
| PO.3.1   | `Cargo.lock` committed (pins exact dependency versions) |
| PO.3.2   | `.github/workflows/ci.yml` (pinned Action versions via SHA) |
| PO.4.1   | Acceptance criteria: all tests green, clippy clean, cargo audit clean |
| PW.4.1   | `cargo audit` step in CI rejects on known-vulnerable dependencies |
| PW.4.4   | Dependabot weekly Cargo scans (`.github/dependabot.yml`) |
| PW.5.1   | No `shell=True`; no hardcoded secrets; input size enforced before parse; `clippy` in CI |
| PW.6.1   | `Cargo.lock` committed; Action versions pinned in CI |
| PW.7.2   | `cargo clippy -- -D warnings` in CI |
| PW.8.1   | `cargo test` in CI with model weights fetched so full test suite runs |
| RV.1.1   | This document (contact, disclosure process) |
| RV.1.2   | `cargo audit` in CI; Dependabot alerts |
| RV.2.1   | Response SLA table above |

### Settings you must enable on the GitHub repo

- **Branch protection on `main`**: require passing CI, require at least one reviewer approval, disallow direct pushes.
- **Secret scanning**: GitHub Advanced Security → Secret scanning → enabled.
- **Push protection**: prevents secrets being committed in the first place.
- **Signed commits**: require GPG or SSH commit signing in branch protection.
