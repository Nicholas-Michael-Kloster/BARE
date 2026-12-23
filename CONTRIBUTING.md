# Contributing to BARE

## Setup

```bash
git clone https://github.com/Nicholas-Michael-Kloster/BARE
cd BARE

# Fetch model weights (gitignored; required for cargo build)
curl -fsSL -o assets/model.safetensors \
  https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/resolve/main/model.safetensors

cargo build --release
cargo test
```

## Before every PR

All three checks must pass clean:

```bash
cargo fmt --check          # formatting
cargo clippy -- -D warnings  # lints, warnings treated as errors
cargo test                 # 24+ unit tests
```

Security audit (requires one-time install):

```bash
cargo install cargo-audit --locked
cargo audit
```

## Adding a scanner adapter

Adapters live under `adapters/<scanner>/`. Each adapter converts scanner output to the `findings.json` format documented in `INPUT_FORMAT.md`.

1. Create `adapters/<scanner>/<scanner>_to_bare.py`.
2. Validate output against `schemas/input.schema.json` before opening a PR.
3. Add `adapters/<scanner>/README.md` documenting the field mapping table (see the nuclei adapter as a reference).
4. Add an example input file under `adapters/<scanner>/examples/`.

## Rebuilding the corpus

The embedded corpus is generated from a Metasploit snapshot. Rebuilding requires Python:

```bash
pip install sentence-transformers
python fetch_modules.py    # scrapes Metasploit module metadata
python serialize.py        # encodes descriptions into corpus.bin
cargo build --release      # embeds new corpus.bin into the binary
```

Set `GITHUB_TOKEN` before running `fetch_modules.py` - the unauthenticated GitHub API rate limit will exhaust before the full module tree is fetched.

## Changing score thresholds or sentinel logic

The `--no-match-threshold` default (0.55) was calibrated against the 2026-05-19 sub2api survey where the maximum BARE score on a novel finding class was 0.539. Any change to the default must include:

- The dataset and query set used to derive the new value.
- Before/after output showing the sentinel fires and does not fire on the expected queries.

## Parity validation

BARE's Rust encoder must match the Python sentence-transformers reference. The `--encode` flag exposes the raw encoder for comparison:

```bash
QUERY="unauthenticated remote code execution in apache struts"
echo "$QUERY" | python tools/encode_baseline.py > python.vec
echo "$QUERY" | ./target/release/bare --encode > rust.vec
python tools/parity_check.py python.vec rust.vec --threshold 1e-5
```

`parity_check.py` exits non-zero if any element-wise delta exceeds the threshold.

## PR checklist

- [ ] `cargo fmt --check` passes
- [ ] `cargo clippy -- -D warnings` passes
- [ ] `cargo test` passes with count >= previous baseline
- [ ] `cargo audit` clean
- [ ] No em dashes, no parenthetical feature lists in README or doc changes (white-bronco style)
- [ ] New adapter: field mapping table in adapter README
- [ ] Corpus rebuild: new corpus sha256 noted in PR description
