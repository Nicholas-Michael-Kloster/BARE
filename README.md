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

BARE maps scanner findings to Metasploit modules using semantic search.

It depends on neither a network connection nor an external runtime, which makes it the only semantic exploit mapper that runs on air-gapped and classified systems. The BERT encoder, tokenizer, and 3,904 module descriptions ship compiled into the binary.

Feed it nuclei, nmap, or Shodan output and it returns ranked Metasploit module matches per finding, so you know which findings are commodity-exploitable and which require a custom actor.

<details>
<summary>Capabilities</summary>

| | |
|---|---|
| **Semantic matching** | Encodes each finding description with MiniLM-L6-v2 and ranks the full corpus by cosine similarity, so keyword mismatches between finding language and module names do not suppress results. |
| **Coverage sentinel** | When the top corpus score falls below 0.55, emits `no_high_confidence_match` instead of low-signal matches, because a finding with no Metasploit coverage is a different threat tier from one with an active module. |
| **Offline operation** | Ships as a 101 MB single binary so it transfers to an air-gapped system as a single file copy and runs with no further setup. |
| **Scanner adapters** | Converts nuclei, nmap, and Shodan output to the BARE input schema, so any of the three feeds directly into the matching pipeline without manual reformatting. |
| **Parity validation** | CI checks Rust encoder output against Python sentence-transformers to within 1e-5, because ranking correctness depends on vector agreement between build-time and runtime encoders. |

</details>

## Install

Download from the [Releases](https://github.com/Ablation-Tool/BARE/releases) page:

```bash
curl -LO https://github.com/Ablation-Tool/BARE/releases/latest/download/bare-linux-x86_64
curl -LO https://github.com/Ablation-Tool/BARE/releases/latest/download/bare-linux-x86_64.sha256
sha256sum -c bare-linux-x86_64.sha256
chmod +x bare-linux-x86_64
```

For air-gapped systems, verify and transfer the binary on a connected machine first.

## Build from source

Requires Rust 1.70+ stable and `assets/model.safetensors` (gitignored):

```bash
git clone https://github.com/Ablation-Tool/BARE
cd BARE
curl -fsSL -o assets/model.safetensors \
  https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/resolve/main/model.safetensors
cargo build --release
```

The build embeds the model weights into the binary. The result runs with no network access.

## Quick start

```bash
# Nuclei scan
nuclei -u https://target -j | python adapters/nuclei/nuclei_to_bare.py | bare

# Nmap
nmap -sV -oX scan.xml target && python adapters/nmap/nmap_to_bare.py scan.xml | bare --top 5

# Direct file
bare --top 3 findings.json
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for adapter development, corpus rebuild, and parity validation. See [INPUT_FORMAT.md](INPUT_FORMAT.md) for the findings schema.

## License

Dual-licensed under MIT ([LICENSE-MIT](LICENSE-MIT)) or Apache-2.0 ([LICENSE-APACHE](LICENSE-APACHE)) at your option. The embedded model weights (sentence-transformers/all-MiniLM-L6-v2) are Apache-2.0. The Metasploit module descriptions used to build the corpus are BSD-3-Clause (Rapid7).
