# Contributing to `blood-eth-abi`

`blood-eth-abi` is a pure, deterministic, zero-capability (`caps: []`) canonical Ethereum RLP and Solidity ABI v2 codec library written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floats:** Never introduce IEEE-754 floating-point types or operations.
- **Strict canonical RLP:** Preserve canonical prefix/length checks (reject non-minimal single bytes `0x81 < 0x80`, leading zeros in length prefixes, non-minimal long prefixes `< 56`, trailing bytes) and resource caps (`MAX_RLP_DEPTH = 32`, `MAX_RLP_BYTES = 1_048_576`, `MAX_RLP_ITEMS = 16_384`).
- **Strict Solidity ABI v2:** Preserve 32-byte alignment, dirty-padding rejection (`bool`/`address`/`uint64`/trailing `bytes`/`string`), UTF-8 validation, strict monotonic non-overlapping offset-bomb checks, and resource caps (`MAX_ABI_BYTES = 1_048_576`, `MAX_ABI_DEPTH = 16`, `MAX_ABI_ELEMS = 4_096`).

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --workers 4 --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly under `blood check`. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
