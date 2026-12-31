<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-eth-abi — Anti-malleability Solidity ABI v2 & canonical Ethereum RLP codec" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Anti-malleability Solidity ABI v2 &amp; canonical Ethereum RLP codec.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-100.00%25-238636?style=flat-square" alt="Mutation kill rate 100.00%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · zero floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 12/12 VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (119 cases, 8 corpus, **1,075 edges** observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **100.00%** (130/130 viable killed, **0 survived**, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_decode_erc20_transfer`: **186.6 ns/iter** (p95 191.5 ns) · `bench_rlp_roundtrip_tx`: **248.6 ns/iter** (p95 252.2 ns) |

## Features (`v0.1.0`)

- **Strict Canonical Ethereum RLP (`rlp.blood`):**
  - Recursive `RlpItem` (`Bytes(Vec<u8>)`, `List(Vec<RlpItem>)`), `encode_rlp`, `decode_rlp`, `encode_u64_minimal`, and `decode_u64_minimal`.
  - Enforces strict canonical decoding: rejects non-minimal single bytes (`0x81 < 0x80`), leading zeros in big-endian length prefixes, non-minimal long-string/long-list prefixes (`len < 56`), leading-zero minimal integers, truncated inputs, and trailing bytes.
  - Enforces bounded resource budgets on both encode and decode: `MAX_RLP_DEPTH = 32`, `MAX_RLP_BYTES = 1_048_576` (1 MiB), and `MAX_RLP_ITEMS = 16_384`.
  - Verified against Ethereum Yellow Paper vectors and a full 111-byte EIP-1559 unsigned transaction + Keccak-256 signing hash reference vector.
- **Strict Solidity ABI v2 & Keccak-256 Function Selectors (`abi.blood`):**
  - `function_selector(sig)` powered by zero-allocation `std.crypto.keccak256` (verified against `transfer(address,uint256)` = `0xa9059cbb`, `approve`, `transferFrom`, `balanceOf`).
  - `AbiType` (`Uint256`, `Uint64`, `Bool`, `Address`, `Bytes32`, `Bytes`, `String`, `Array(AbiType)`, `Tuple(Vec<AbiType>)`), `AbiValue`, `uint256_from_u64`, `encode_params`, `decode_params`, `encode_call`, and `decode_call`.
  - Hardened anti-malleability & anti-offset-bomb decoding: enforces 32-byte word alignment, rejects dirty padding on `bool`/`address`/`uint64` and trailing `bytes`/`string` padding, validates UTF-8 on `String`, enforces strict monotonic non-overlapping tight-packed dynamic offsets (zero aliasing, zero gaps, zero OOB offsets), and bounds `MAX_ABI_BYTES = 1_048_576`, `MAX_ABI_DEPTH = 16`, and `MAX_ABI_ELEMS = 4_096`.

## Install

```sh
blood pkg add github:blood-finance/blood-eth-abi@v0.1.0 --name blood_eth_abi
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_eth_abi"
        source: .Git {
            url: "https://github.com/blood-finance/blood-eth-abi"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_eth_abi
```

## Quick Example

```blood
namespace demo

pub fn encode_erc20_transfer(
    recipient: [u8; 20],
    amount: u64,
) -> Vec<u8> fails { blood_eth_abi.Error } {
    blood_eth_abi.encode_call(
        "transfer(address,uint256)",
        [blood_eth_abi.AbiType.Address, blood_eth_abi.AbiType.Uint256],
        [
            blood_eth_abi.AbiValue.Address(recipient),
            blood_eth_abi.AbiValue.Uint256(blood_eth_abi.uint256_from_u64(amount)),
        ],
    )?
}
```

> Star `blood-eth-abi` to keep canonical RLP encoding and strict Solidity ABI v2 decoding handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_eth_abi.bench_decode_erc20_transfer` | **186.6 ns/iter** | 191.5 ns/iter | 1.8 MiB | Keccak-256 selector check + strict 68-byte ERC-20 `transfer(address,uint256)` decode (~5.36M calls/sec) |
| `blood_eth_abi.bench_rlp_roundtrip_tx` | **248.6 ns/iter** | 252.2 ns/iter | 1.8 MiB | Canonical RLP encode + decode roundtrip of 111-byte EIP-1559 unsigned transaction (~4.02M roundtrips/sec) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
