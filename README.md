# base58-turbo

[![crates.io](https://img.shields.io/crates/v/base58-turbo)](https://crates.io/crates/base58-turbo)
[![docs.rs](https://img.shields.io/docsrs/base58-turbo)](https://docs.rs/base58-turbo)
[![MSRV](https://img.shields.io/crates/msrv/base58-turbo)](https://crates.io/crates/base58-turbo)
[![License](https://img.shields.io/crates/l/base58-turbo)](https://crates.io/crates/base58-turbo)

**A Base58 codec that decodes at ~1 GiB/s (Monero blocks past 1.4 GiB/s), in 100% safe Rust.**

* **Fast.** 80–95% faster than `bs58` and `base58` at every payload size, and faster than
  `five8` on decode.
* **Safe.** `#![forbid(unsafe_code)]` on every target and feature combination. The speed
  comes from the base-conversion algorithm, not from pointer tricks.
* **Every common alphabet.** Bitcoin, Monero, Ripple and Flickr, or your own. Monero's
  block-chunked format has its own `xmr` module.
* **`no_std`.** The `_into` APIs need no allocator.

## Quick start

```rust
use base58_turbo::BITCOIN;

let encoded = BITCOIN.encode(b"Hello World").unwrap(); // String
assert_eq!(encoded, "JxF12TrwUP45BMd");

let decoded = BITCOIN.decode(&encoded).unwrap(); // Vec<u8>
assert_eq!(decoded, b"Hello World");
```

### Without allocating

```rust
use base58_turbo::BITCOIN;

let mut output = [0u8; 64];
let len = BITCOIN.encode_into(b"Hello World", &mut output).unwrap();
assert_eq!(&output[..len], b"JxF12TrwUP45BMd");
```

### Monero

Monero splits the input into 8-byte blocks, each padded to 11 characters:

```rust
use base58_turbo::xmr;

let encoded = xmr::encode(b"Hello World").unwrap();
assert_eq!(xmr::decode(&encoded).unwrap(), b"Hello World");
```

`xmr::encode_into` and `xmr::decode_into` don't allocate.

### Engines

`BITCOIN`, `MONERO`, `RIPPLE` and `FLICKR` are built in. `Engine::new(&[u8; 58])` takes a
custom alphabet.

## Benchmarks

`cargo bench` on an AWS `c8a.large` (AMD EPYC 9R45, Zen 5). Throughput is the median; the
"faster" figures compare time per operation and are rounded in the competitor's favor.
`five8` only does fixed 32- and 64-byte inputs.

| Payload | Encode | vs `bs58` | vs `five8` | Decode | vs `bs58` | vs `five8` |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 16 B | 528 MiB/s | ~85% | — | 890 MiB/s | ~80% | — |
| 32 B | 663 MiB/s | ~95% | ~10% slower | 868 MiB/s | ~85% | ~25% |
| 64 B | 757 MiB/s | ~95% | ~10% | 1,011 MiB/s | ~90% | ~55% |
| 128 B | 365 MiB/s | ~95% | — | 958 MiB/s | ~95% | — |

`base58` lands within ~10 points of `bs58` at every size. Monero's `xmr` module encodes at
0.9–1.5 GiB/s and decodes at 1.4–2.4 GiB/s, 85–90% faster than `base58-monero` in both
directions.

<details>
<summary>Reproducing</summary>

From a checkout, with nothing else running:

```bash
RUSTFLAGS="-C target-cpu=native" BENCH_TARGET=all cargo bench
```

</details>

## Safety

`#![forbid(unsafe_code)]` is unconditional: no feature, target or configuration brings
`unsafe` back. The hot loops are shaped so the compiler can drop bounds checks on its own.

Tests cover conformance vectors, every kernel-dispatch and scratch-buffer boundary, and
randomized cross-checks against `bs58`, `base58`, `five8` and `base58-monero`.

**Not constant-time.** Running time depends on the data, and stack scratch isn't zeroed.
Don't use it on secrets such as private keys where timing or memory disclosure matters.

## FAQ

**MSRV?** Rust 1.87.

**`no_std`?** Disable the default features, and enable `alloc` for the `String` and `Vec`
functions. The `_into` APIs need neither.

**Stability?** Semantic Versioning. While at `0.x`, breaking changes bump the minor
version.

## License

Licensed under either [0BSD](https://opensource.org/license/0bsd) or
[Apache-2.0](https://opensource.org/license/apache-2-0), at your option. Unless
you explicitly state otherwise, any contribution intentionally submitted for
inclusion in this crate shall be licensed as above, without any additional
terms or conditions.
