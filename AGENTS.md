# `blood-eth-abi` — Agent & Contributor Guide

Anti-malleability Solidity ABI v2 encoder/decoder, 4-byte selectors, and canonical Ethereum RLP (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_eth_abi.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `abi.blood` — Solidity ABI v2 static/dynamic tuple/array codec enforcing tight-packed non-overlapping offsets
- `rlp.blood` — Canonical Ethereum RLP encoder/decoder rejecting non-minimal lengths and leading zeros
- `eth_abi_tests.blood / bench_tests.blood` — Official Solidity/RLP vectors, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero floats.
- Reject malleable ABI offset overlaps/gaps and non-canonical RLP encodings.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
