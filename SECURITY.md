# Security Policy (`blood-eth-abi`)

> **Pre-Alpha / Unaudited:** `blood-eth-abi` is experimental and has not undergone an independent security audit.

## Security Scope

High-priority security issues for `blood-eth-abi` include:
- Non-canonical RLP acceptance (malleable single-byte encodings, leading-zero length prefixes, non-minimal long prefixes, or trailing-byte smuggling)
- Solidity ABI v2 malleability (dirty high-byte padding on `bool`/`address`/`uint64`, dirty trailing padding on `bytes`/`string`, or invalid UTF-8 accepted in `string`)
- ABI offset-bomb or DoS bypasses (overlapping/aliased dynamic offsets, unaligned/OOB offsets, smuggled gaps between tails, or bypassing `MAX_ABI_BYTES` / `MAX_ABI_DEPTH` / `MAX_ABI_ELEMS` / `MAX_RLP_BYTES` / `MAX_RLP_DEPTH` / `MAX_RLP_ITEMS`)
- Incorrect Keccak-256 function selector derivation or verification
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
