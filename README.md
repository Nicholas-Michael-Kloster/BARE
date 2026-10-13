```text
 ██████╗  █████╗ ██████╗ ███████╗
 ██╔══██╗██╔══██╗██╔══██╗██╔════╝
 ██████╔╝███████║██████╔╝█████╗
 ██╔══██╗██╔══██║██╔══██╗██╔══╝
 ██████╔╝██║  ██║██║  ██║███████╗
 ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝
```


(this is from my old repo nuclide-research. style is off and the README makes me nauseous - work in progress - but the tool works)
# BARE

[![SSDF NIST SP 800-218](https://img.shields.io/badge/SSDF-NIST%20SP%20800--218-0057b7?logo=nist&logoColor=white)](https://csrc.nist.gov/publications/detail/sp/800-218/final)
![Visitors](https://visitor-badge.laobi.icu/badge?page_id=Ablation-Tool.BARE)

A vulnerability scanner gives you findings ranked by CVSS. CVSS scores theoretical severity. It does not tell you whether a finding is exploitable by any adversary with commodity tooling today, or only by one who can write their own exploit. BARE answers that question by mapping each finding to the Metasploit corpus using semantic search. The BERT model and 3,904 module descriptions are compiled into a single binary so it runs on air-gapped and classified systems where Python and a model runtime cannot be installed.

## The problem

Remediating 400 findings in priority order requires knowing which ones are actually exploitable with existing tooling, not just which ones score highest on paper. A CVSS 7.5 with an active Metasploit module is immediately dangerous to any adversary. A CVSS 9.0 with no working public exploit requires custom development and is a different threat tier. Treating them the same wastes remediation cycles on the wrong findings first.

Determining Metasploit coverage per finding currently requires manual keyword searching. That fails when the finding language and the module name don't share obvious words. "Unauthenticated endpoint returning internal hostnames and process list" does not keyword-match to anything useful. Semantic search finds the relevant module because it understands what the finding means, not just what it says.

BARE runs on air-gapped and classified systems because those environments have the strongest need for this analysis and the least ability to install a 5 GB Python ML stack.

## How it works

```
   build time                        runtime
+--------------+                 +--------------+
| corpus texts |                 | query text   |
+------+-------+                 +------+-------+
       |                                |
       v                                v
+--------------+                 +--------------+
| Python       |                 | Rust encoder |
| serializer   |                 | (Candle)     |
+------+-------+                 +------+-------+
       |                                |
       v                                v
+--------------+                 +--------------+
| corpus.bin   |---include------> query vector  |
+--------------+   bytes!        +------+-------+
                                        |
                                        v
                                 +--------------+
                                 | cosine sim   |
                                 | ranking      |
                                 +--------------+
```

At build time, a Python serializer encodes 3,904 Metasploit exploit and auxiliary module descriptions into a flat binary file. That file and the BERT model weights are compiled into the Rust binary via `include_bytes!`. At runtime, BARE reads findings from stdin or a file, encodes each description with the embedded model, and ranks the corpus by cosine similarity.

## Install

Download the latest pre-built binary from the Releases page:

```bash
curl -LO https://github.com/Ablation-Tool/BARE/releases/latest/download/bare-linux-x86_64
curl -LO https://github.com/Ablation-Tool/BARE/releases/latest/download/bare-linux-x86_64.sha256
sha256sum -c bare-linux-x86_64.sha256
chmod +x bare-linux-x86_64
```

The binary contains the BERT encoder, tokenizer, and corpus. No Rust toolchain required.

## Build from source

Requires Rust 1.70+ stable and `assets/model.safetensors` (gitignored):

```bash
git clone https://github.com/Ablation-Tool/BARE
cd BARE
curl -fsSL -o assets/model.safetensors \
  https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/resolve/main/model.safetensors
cargo build --release
```

The build embeds the weights into the binary. Once built, no network access is required.

## Quick start

```bash
# Nuclei scan
nuclei -u https://target.com -j | python adapters/nuclei/nuclei_to_bare.py | bare

# Nmap service scan
nmap -sV -oX scan.xml target.com && python adapters/nmap/nmap_to_bare.py scan.xml | bare --top 5

# Direct file
bare --top 3 findings.json
```

Output:

```json
{
  "version": 1,
  "source": "bare",
  "corpus": { "size": 3905, "sha256": "..." },
  "findings": [
    {
      "id": "CVE-2023-22527",
      "title": "Atlassian Confluence SSTI RCE",
      "matches": [
        { "rank": 1, "module": "exploits_multi_http_atlassian_confluence_rce_cve_2023_22527", "score": 0.8322, "category": "exploits" },
        { "rank": 2, "module": "exploits_multi_http_atlassian_confluence_rce_cve_2024_21683", "score": 0.7472, "category": "exploits" }
      ]
    }
  ]
}
```

## Usage

```
bare [OPTIONS] [INPUT_PATH]

OPTIONS:
    --top <N>                    Top matches per finding (default: 3, capped to corpus size).

    --min-score <FLOAT>          Suppress matches below this cosine similarity threshold.
                                 Default: 0.0 (no filtering).
                                 0.5 = high-confidence only; 0.4 = moderate; 0.3 = loose.
                                 Per the 2026-05-19 sub2api survey, max score on a novel
                                 finding class was 0.539, so 0.5 cleanly separates
                                 "known module match" from "no precise corpus coverage."

    --no-match-threshold <FLOAT> Corpus coverage sentinel threshold (default: 0.55).
                                 When the top raw score falls below this value, BARE clears
                                 the matches array and sets sentinel fields instead of
                                 returning low-signal noise. Set to 0.0 to disable.

    --encode                     Read text from stdin, print L2-normalized 384-dim vector
                                 to stdout. Used by the parity validation CI check.

    --version                    Print version and exit.
    --help                       Print this help and exit.

INPUT:
    INPUT_PATH may be a path to a findings.json file, or "-" or omitted to read stdin.
    Maximum input size: 256 MB, enforced before parsing.
```

Status messages and warnings go to stderr. The output JSON document is the only thing on stdout, so piping into another tool is safe.

## Coverage sentinel

When the top corpus score for a finding falls below `--no-match-threshold` (default 0.55), BARE signals that the Metasploit corpus has no meaningful coverage for that finding class rather than returning noise:

```json
{
  "id": "ollama-open-interface",
  "title": "Unauthenticated Ollama API",
  "matches": [],
  "no_high_confidence_match": true,
  "no_match_reason": "top score 0.412 below threshold 0.55. The msf corpus may not cover this finding class.",
  "top_score_seen": 0.412
}
```

The sentinel output is not a failure — it is a threat tier signal. A finding that matches an active Metasploit module is exploitable by any adversary with commodity tooling. A finding that returns `no_high_confidence_match` requires custom exploit development, which narrows the adversary pool to sophisticated actors. Both findings need remediation. Which you fix first depends on your adversary model and exposure.

This distinction is distinct from `--min-score` filtering. `--min-score` suppresses low-confidence matches when coverage exists but scores are weak. The sentinel fires when coverage is absent entirely.

## Adapters

BARE consumes a universal `findings.json` format. Adapters convert scanner output to that format.

| Source  | Status    | Best for |
|---------|-----------|----------|
| Nuclei  | Available | Confirmed CVEs and vulnerability findings |
| Nmap    | Available | Service exposure and version strings |
| Shodan  | Available | External attack surface and banner data |
| Trivy   | Planned   | Container and dependency vulnerabilities |

See [adapters/README.md](adapters/README.md) to build a new adapter. See [INPUT_FORMAT.md](INPUT_FORMAT.md) for the schema.

## Why Rust

The Rust compiler verifies memory safety at compile time, so BARE won't crash or corrupt memory when processing malformed scanner output. It rejects programs with dangling pointer dereferences, double-frees, and buffer overflows before emitting any binary.

What Rust does not give you is correct math. BARE's ranking is only as good as its parity validation. The Rust encoder output vectors must match the Python sentence-transformers reference to within f32/f64 rounding error (~1e-7 delta). That agreement is enforced as a hard CI gate. See [Parity Validation](#parity-validation).

## Parity validation

The CI pipeline runs the same query through the Rust encoder and the Python reference, then checks element-wise agreement:

```bash
QUERY="unauthenticated remote code execution in apache struts via OGNL injection"
echo "$QUERY" | python tools/encode_baseline.py > python.vec
echo "$QUERY" | bare --encode > rust.vec
python tools/parity_check.py python.vec rust.vec --threshold 1e-5
```

`parity_check.py` prints the top-5 worst offenders and exits non-zero on mismatch. CI fails on any parity divergence.

## Comparison

| Tool                | Offline | Semantic | Single binary | Security-specific |
|---------------------|---------|----------|---------------|-------------------|
| SearchSploit        | Yes     | No       | Yes           | Yes               |
| Metasploit `search` | Yes     | No       | Yes           | Yes               |
| rust-bert           | No      | Yes      | No (libtorch) | No                |
| **BARE**            | **Yes** | **Yes**  | **Yes**       | **Yes**           |

`rust-bert` requires a ~2 GB `libtorch` installation. BARE uses [Candle](https://github.com/huggingface/candle) to run inference natively in Rust. The 101 MB binary is large for a CLI tool and small for the constraint: a BERT encoder, tokenizer, and 3,904 pre-encoded module descriptions with no external runtime dependencies.

See [PRIOR_ART.md](PRIOR_ART.md) for the full comparison with release dates and architectural detail.

## Input limits

BARE enforces a 256 MB maximum on all input before JSON parsing.

BARE's BERT encoder processes a maximum of 512 tokens per description. Descriptions longer than roughly 350 words are truncated by the tokenizer. BARE emits a stderr warning when a finding's description exceeds 2,000 characters:

```
[warn] finding 'CVE-2024-12345': description is 4218 chars. MiniLM truncates at ~512 tokens (~350 words); match quality may be reduced.
```

Front-load the product name, version, and vulnerability class in the description to maximize embedding signal.

## Known ranking behavior

Auxiliary scanner modules tend to outscore exploit modules for probe-style queries because scanner descriptions are written more explicitly than exploit descriptions. Both types appear in the top 5 for most queries. This is descriptive-style drift, not a semantic error. Category-aware ranking is on the roadmap.

## Corpus rebuild

The corpus baked into the binary was generated from a Metasploit snapshot:

```bash
python fetch_modules.py   # fetch module metadata from GitHub
python serialize.py       # encode descriptions into corpus.bin
cargo build --release     # embed new corpus.bin into the binary
```

Set `GITHUB_TOKEN` before running `fetch_modules.py`. The unauthenticated GitHub API rate limit exhausts before the full module tree is fetched. The current corpus contains 2,647 exploits and 1,257 auxiliary modules.

## Schema validation

`schemas/input.schema.json` validates `findings.json` before processing. `schemas/output.schema.json` validates ranked output. The CI pipeline runs schema checks against sample data from each adapter.

## Tests

```bash
cargo test
```

24 unit tests covering corpus format parsing, input validation, and category extraction. No build required for the test suite.

## SSDF alignment

BARE ships with in-repo artifacts for several NIST SP 800-218 practices. See [SECURITY.md](SECURITY.md) for the full mapping and for the GitHub repository settings that must be enabled separately.

## License

Dual-licensed under MIT ([LICENSE-MIT](LICENSE-MIT)) or Apache-2.0 ([LICENSE-APACHE](LICENSE-APACHE)) at your option. The embedded model weights (sentence-transformers/all-MiniLM-L6-v2) are Apache-2.0. The Metasploit module descriptions used to build the corpus are BSD-3-Clause (Rapid7). Both are compatible with this dual license.
