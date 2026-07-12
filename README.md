# Cephalote-Bench

Benchmark harness proving [Cephalote](https://github.com/Smiduweorc/Cephalote) is fast
enough to run as a CI gate. The `Benchmark` workflow builds Cephalote's treesitter
profile (full parser fidelity), scans five real-world repositories, and publishes the
timings straight to the Actions log and step summary, so the numbers come from stock
GitHub runner hardware, not a tuned dev machine.

## Targets

| Target | Why |
| --- | --- |
| flask | Python, small (~18k LOC) |
| django | Python via Tree-sitter, medium (~550k LOC) |
| openssl | C, crypto-dense; worst case for finding volume (~900k LOC) |
| gitea | Go via native AST, large (~510k LOC) |
| kubernetes | Go, huge (~5.1M LOC) stress test |

Each target is scanned 5× after a warmup; the job **fails if any default scan's median
exceeds 90 s** (configurable), so the run doubles as a performance regression gate. It
also times CI-style variants: SARIF output, JSON output, and `--include-unknown`.

## Reference results (GitHub `ubuntu-latest`, 4 vCPU EPYC 7763)

| Target | Files scanned | Findings | Median | Peak RSS |
| --- | --- | --- | --- | --- |
| flask | 83 | 1 | 0.10 s | 23 MB |
| django | 2,972 | 41 | 3.52 s | 86 MB |
| openssl | 2,249 | 3,627 | 10.42 s | 27 MB |
| gitea | 3,232 | 45 | 0.68 s | 14 MB |
| kubernetes | 13,139 | 364 | 2.13 s | 79 MB |

Worst pathological case (openssl with `--include-unknown`, regex fallback over all
5,972 files): 27.8 s. Even a 5M-LOC monorepo scans in ~2 s; cloning the code takes
longer than scanning it.

## Running locally

```sh
git clone --depth 1 https://github.com/Smiduweorc/Cephalote.git cephalote-src
(cd cephalote-src && CGO_ENABLED=1 go build -tags treesitter -o ../cephalote ./cmd/cephalote)
BIN=./cephalote bash scripts/bench.sh
```

Knobs (env vars): `RUNS` (default 5), `BUDGET_S` (default 90), `WORK_DIR` (target
clone cache). The workflow additionally accepts a `cephalote_ref` input to benchmark
any branch or tag, and runs weekly to catch upstream perf regressions.
