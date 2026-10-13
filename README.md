<h1 align="center">BARE</h1>

![](https://komarev.com/ghpvc/?username=Ablation-Tool&repo=BARE&color=grey) [![NIST SP 800-218](https://img.shields.io/badge/NIST%20SP%20800--218-SSDF-grey)](SECURITY.md) [![CISA Secure by Design](https://img.shields.io/badge/CISA-Secure%20by%20Design-grey)](SECURITY.md) [![CI](https://img.shields.io/github/actions/workflow/status/Ablation-Tool/BARE/ci.yml?branch=main&label=CI&color=grey)](https://github.com/Ablation-Tool/BARE/actions) [![License](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-grey)](LICENSE-MIT) [![Sponsor Me](https://img.shields.io/badge/Sponsor_Me-grey?logo=githubsponsors&logoColor=white)](https://github.com/Ablation-Tool/ablation/blob/main/docs/SPONSORS.md)


BARE maps scanner findings to Metasploit modules with semantic search.

It is a single 101 MB binary. The BERT encoder, the tokenizer, and 3,905 pre-encoded module descriptions are compiled in, so it runs with no network, no Python, and no model download.

Feed it nuclei, nmap, or Shodan output and it tells you which findings have a commodity exploit and which do not.



---

## The Problem

A scanner produces findings. Deciding what to do about them means knowing which ones an attacker can exploit with off-the-shelf tooling and which require custom work. That is a search problem against the Metasploit module set, and the two existing ways to run that search both fail in the environments where it matters most.

Metasploit `search` needs a full Metasploit install: Ruby, bundler, gems, the module tree. SearchSploit needs the ExploitDB mirror. Both match on keywords, so a nuclei finding phrased as "unauthenticated RCE in a Java enterprise wiki" misses a module named `atlassian_confluence_namespace_ognl_injection`.

Security analysts in SCIFs, OT engineers on isolated industrial networks, and red team operators on air-gapped client hardware all generate scanner output and cannot install a Python ML stack to interpret it.

BARE is one file. Copy it over and run it.

---

## Capabilities

<details>
<summary><strong>Matching</strong> </summary>

| Capability | |
|:---|:---|
| **Semantic ranking** | Encodes each finding description with all-MiniLM-L6-v2 and ranks every corpus record by cosine similarity. Keyword mismatch between the finding's language and the module's name does not suppress the result. |
| **Coverage sentinel** | When the best score across the entire corpus falls below `--no-match-threshold` (default 0.55), BARE clears the matches array and emits `no_high_confidence_match`, `no_match_reason`, and `top_score_seen` instead. A finding with no Metasploit coverage is a different threat tier from one with an active module, and low-score noise would hide that distinction. |
| **Score floor** | `--min-score` suppresses individual matches below a cosine threshold after the sentinel check. The two flags are independent: the sentinel answers "does the corpus cover this class at all", the floor answers "which of these matches are worth showing". |
| **Category tagging** | Every match carries its Metasploit category (`exploits`, `auxiliary`) derived from the module ID, so downstream tooling can split active exploits from scanners and brute-forcers without parsing module names. |
| **Honest scores** | Output is raw cosine similarity, not a scaled confidence percentage. A 0.5 means different things for different queries, and BARE does not pretend otherwise. |

</details>

<details>
<summary><strong>Deployment</strong> </summary>

| Capability | |
|:---|:---|
| **Single binary** | Model weights, tokenizer, BERT config, and `corpus.bin` are embedded with `include_bytes!` at compile time. The resulting binary has no runtime dependencies beyond libc. |
| **Pure Rust inference** | Built on Hugging Face [Candle](https://github.com/huggingface/candle), not libtorch. There is no 2.5 GB C++ shared library to ship alongside the binary. |
| **No side effects** | The binary reads stdin or one file, writes JSON to stdout, and writes progress to stderr. No network calls, no file writes, no persistent state. |
| **Reproducible results** | Every output document carries the SHA-256 of the embedded corpus and its record count, so a result can be traced to the exact corpus that produced it. |
| **Checksummed releases** | Each tagged release ships `bare-linux-x86_64` with a `.sha256` sidecar so the binary can be verified on a connected machine before it is carried across an air gap. |

</details>

<details>
<summary><strong>Scanner Adapters</strong> </summary>

| Adapter | |
|:---|:---|
| [**nuclei**](adapters/nuclei/README.md) | Reads nuclei JSONL. Concatenates template name, description, CVE and CWE identifiers, matcher name, extracted results, and tags into one description so the embedding has the full finding to work with. Standard library only. |
| [**nmap**](adapters/nmap/README.md) | Reads nmap XML. Emits one finding per open port from `-sV` service, product, version, OS, and extra-info fields. Mechanical translation only: no vulnerability context is added beyond what nmap reported. Uses `defusedxml` when installed and warns when it is not. |
| [**Shodan**](adapters/shodan/README.md) | Reads `shodan download` JSONL. Builds the description from product, version, banner, HTTP server and title, TLS CN, tags, CPEs, and the top 10 CVEs by CVSS. Derives `severity` from the highest reported CVSS. Does not call the Shodan API. |

Every adapter reads from stdin or a file path, writes `findings.json` to stdout, logs skips to stderr, and does not crash on malformed input. See [adapters/README.md](adapters/README.md) for the contract and [INPUT_FORMAT.md](INPUT_FORMAT.md) for the schema.

</details>

<details>
<summary><strong>Validation</strong> </summary>

| Capability | |
|:---|:---|
| **Encoder parity** | `bare --encode` exposes the raw encoder. `tools/parity_check.py` compares its output against Python sentence-transformers element-wise and fails if any of the 384 dimensions differ by more than 1e-5. Ranking correctness depends on the build-time and runtime encoders agreeing. |
| **Strict input validation** | Input is rejected with a clear error when the version is not 1, the source is empty, the findings array is empty, or any finding is missing a non-empty `id`, `title`, or `description`. Malformed input never degrades silently. |
| **Corpus integrity** | `corpus.bin` is checked for magic bytes, format version, vector dimension, and truncation on every load. A corrupt corpus fails at startup, not mid-ranking. |
| **Input size guard** | Input is capped at 256 MB before JSON parsing begins, for both file and stdin paths. |
| **Long description warning** | MiniLM truncates at roughly 512 tokens. Descriptions over 2,000 characters trigger a stderr warning so a silently truncated finding does not look like a confident ranking. |

</details>

<details>
<summary><strong>Limitations</strong> </summary>

| Limitation | |
|:---|:---|
| **Corpus is frozen at compile time** | New Metasploit modules require regenerating `corpus.bin` and rebuilding. Metasploit `search` and SearchSploit update when their databases update. |
| **General-purpose model** | all-MiniLM-L6-v2 was not fine-tuned on security text. Rankings reflect semantic proximity in general English, not security-domain expertise. |
| **Modules, not attack chains** | BARE narrows the search space. A practitioner still selects, configures, and runs the module. |
| **Coverage gaps are real** | AI/ML services and novel attack categories are not represented in Metasploit. The sentinel exists so those gaps are reported rather than papered over with low-score matches. |

</details>

---

## Prior Art

No existing tool combines all five properties. See [PRIOR_ART.md](PRIOR_ART.md) for the full survey.

| Tool | Offline | Semantic | Single binary | Security corpus | End-to-end |
|:---|:---:|:---:|:---:|:---:|:---:|
| EdgeBERT | ✓ | ✓ | | | |
| rust-bert | ✓ | ✓ | | | |
| Candle | ✓ | ✓ | | | |
| SearchSploit | ✓ | | ✓ | ✓ | ✓ |
| Metasploit `search` | ✓ | | | ✓ | ✓ |
| **BARE** | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## Install

Download from the [Releases](https://github.com/Ablation-Tool/BARE/releases) page and verify the checksum on a connected machine before transferring:

```bash
curl -LO https://github.com/Ablation-Tool/BARE/releases/latest/download/bare-linux-x86_64
curl -LO https://github.com/Ablation-Tool/BARE/releases/latest/download/bare-linux-x86_64.sha256
sha256sum -c bare-linux-x86_64.sha256
chmod +x bare-linux-x86_64
```

---

## Quick Start

```bash
# nuclei
nuclei -u https://target -j | python adapters/nuclei/nuclei_to_bare.py | bare

# nmap
nmap -sV -oX - target | python adapters/nmap/nmap_to_bare.py | bare --top 5

# Shodan
gunzip -c results.json.gz | python adapters/shodan/shodan_to_bare.py | bare

# Any findings.json
bare --top 3 findings.json
```

Output is pretty-printed JSON on stdout. See [OUTPUT_FORMAT.md](OUTPUT_FORMAT.md) for the schema.

---

## Options

| Flag | Default | Meaning |
|:---|:---|:---|
| `--top <N>` | `3` | Matches to return per finding, capped to corpus size |
| `--min-score <F>` | `0.0` | Suppress matches below this cosine similarity. `0.5` is high-confidence only, `0.4` moderate, `0.3` loose |
| `--no-match-threshold <F>` | `0.55` | Sentinel threshold. When the top corpus score falls below it, matches are cleared and coverage-gap fields are emitted. `0.0` disables |
| `--encode` | | Read text on stdin, print the L2-normalized 384-dim vector. Used for parity testing |
| `--version` | | Print version and exit |
| `--help` | | Print full usage and exit |

`INPUT_PATH` may be a file path, `-`, or omitted to read stdin.

The 0.55 default was calibrated against a survey where the maximum BARE score on a novel finding class was 0.539. Changing it requires the dataset and before/after output showing the sentinel fires and does not fire on the expected queries.

---

## Build from Source

```bash
git clone https://github.com/Ablation-Tool/BARE
cd BARE
curl -fsSL -o assets/model.safetensors \
  https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/resolve/main/model.safetensors
cargo build --release
```

`model.safetensors` is 87 MB and gitignored. It is a compile-time dependency only. Once the build completes, the binary needs nothing from the network.

To rebuild the corpus from a fresh Metasploit snapshot, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Requirements

**Binary:** Linux x86_64. No runtime dependencies.

**Build:** Rust 1.70+ stable, `assets/model.safetensors`.

**Adapters:** Python 3.10+, standard library. `defusedxml` is recommended for the nmap adapter.

**Corpus rebuild and parity tooling:** Python 3.10+, `sentence-transformers`, a `GITHUB_TOKEN`.

---

## Responsible Use

BARE is built for authorized security assessment. It returns Metasploit module names for findings you already hold; it does not scan, exploit, or contact any system. Use its output only against systems you own or have explicit written permission to test. Running exploits against systems without authorization violates computer fraud laws in most jurisdictions. The author is not responsible for misuse.

---

## Standards

**[CISA Secure by Design](https://www.cisa.gov/securebydesign)**

CISA Secure by Design asks software manufacturers to take ownership of security outcomes, be transparent about what their software can and cannot do, and eliminate entire classes of vulnerabilities rather than patching them one at a time.

BARE is written entirely in Rust with no `unsafe` blocks. The Rust compiler eliminates memory safety vulnerabilities — buffer overflows, use-after-free, double-free — at compile time. That is not a runtime check and not a policy; it is a structural property of the build.

Input is validated and size-capped before parsing. Malformed input is rejected with a clear error, not silently degraded. The coverage sentinel reports gaps in the corpus rather than papering them over with low-score noise. The Limitations section in this README states what the tool cannot do.

[SECURITY.md](SECURITY.md) publishes the disclosure process, SLA table, and CISA practice mapping.

---

**[NIST SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final)**

The Secure Software Development Framework defines how software should be built, organized around four practice areas: preparing the organization, protecting the software, producing well-secured software, and responding to vulnerabilities.

What this means for BARE in practice:

Every push and pull request runs `cargo fmt --check`, `cargo clippy -- -D warnings`, the full test suite with model weights fetched so no test is skipped, and `cargo audit` against the RustSec advisory database.

`Cargo.lock` is committed so every build resolves identical dependency versions. Dependabot scans Cargo dependencies weekly.

The binary has no network access, writes no files, and holds no state. The adapters never use `shell=True`. Input size is enforced before parsing. The nmap adapter uses hardened XML parsing when available and says so plainly when it is not.

[SECURITY.md](SECURITY.md) maps each in-repo artifact to the SSDF practice it satisfies, publishes the disclosure process and response SLAs, and lists the GitHub repository settings that must be enabled separately.

SSDF is a process framework with no accreditation body. This is alignment, not certification.

---

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE) at your option.

The embedded model weights, sentence-transformers/all-MiniLM-L6-v2, are Apache-2.0. The Metasploit module descriptions used to build the corpus are BSD-3-Clause, Rapid7.

---
