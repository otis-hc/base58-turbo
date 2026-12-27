# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Pre-1.0, a minor bump (`0.x`) is where breaking changes land; patch releases stay
compatible.

## 0.4.4

### Added

- `alloc` feature: the `String` and `Vec` functions without `std`, which now only
  enables it.

## [0.4.3] - 2026-12-07

### Changed

- Encoding of 1 to 63 bytes uses Base 58^4 digits, each written as two
  `lut_58_squared` entries, so one kernel covers every length below 64.
  Measured 13–23% faster at 16, 32 and 48 bytes; 64 bytes and up are unchanged.

## [0.4.2] - 2026-11-27

### Changed

- License changed from `0BSD` to `0BSD OR Apache-2.0`.
- `Engine::decode` sends inputs over 1398 characters, the longest that always
  fit the 1024-byte stack path, straight to the heap path. Inputs of 1399 to
  2048 characters used to be decoded twice and are now about 2x faster.
- docs.rs labels `std`-only items, and every public encode/decode function has
  an example.
- The headline speed claim now matches the benchmarks: ~1 GiB/s decode, with
  only the `xmr` module past 1.4 GiB/s.

### Fixed

- The crate docs' license badge linked to the removed `LICENSE` file.
- `Engine::decoded_len` docs gave the wrong reason for the bound.

## [0.4.1] - 2026-11-26

### Changed

- The `repository` field links to
  [tee-git.com/hacer-bark/base58-turbo](https://tee-git.com/hacer-bark/base58-turbo).
- A shorter README.

## [0.4.0] - 2026-09-26

### Removed

- **Breaking:** the `unsafe-simd` feature and its AVX2 kernels. The crate is now
  `#![forbid(unsafe_code)]` on every target and feature combination.
- **Breaking:** the `serde` feature, the `base58_turbo::serde` module, and the
  `Serialize`/`Deserialize` impls for `Config` and `Engine`.
- **Breaking:** the public `encode` and `decode` modules (`encode_slice`,
  `decode_slice` and their `_unbounded` variants). Use the `Engine` methods.

### Added

- `Config::alphabet()` and `Config::decode_map()` read-only accessors.
- Experimental Kani proof harnesses for the encoder kernels (`cargo kani`).

### Changed

- **Breaking:** `Error` is `#[non_exhaustive]`.
- **Breaking:** `BITCOIN`, `MONERO`, `RIPPLE`, and `FLICKR` are `static` instead
  of `const`, so every use shares one copy of the 11 KB lookup tables.
- `Error` implements `core::error::Error` without the `std` feature.
- `Config`'s and `Engine`'s `Debug` output shows only the alphabet instead of
  ~35 KB of lookup tables.
- **Breaking:** `Config` fields are private; use `Config::new` and the new
  accessors. A hand-built `Config` with inconsistent tables could make the
  decoder overflow (a panic in debug builds) or return wrong output.
- License changed from `MIT OR Apache-2.0` to `0BSD`.
- Faster scalar encoder and decoder. Encoding above 64 bytes gained another
  10-30% (1 KiB: 51k -> 37k cycles on an i7-8750H).
- 32-byte inputs encode through the u64 small-input matrix kernel instead of a
  dedicated u128 kernel.
- `xmr` converts each 8-byte block directly instead of through the general
  engine: 4-5x faster encode and decode.
- `Engine::encode_32_batch` no longer requires the `std` feature.
- `Error::WrongAlphabet` now displays as "alphabet has a duplicate or non-ASCII
  char", since it also covers non-ASCII alphabets.

### Fixed

- `xmr::encoded_len` was documented as an upper bound; it is exact.
- On 32-bit targets, `Engine::encoded_len` saturated for inputs over ~31 MB,
  so `Engine::encode` panicked, and `Engine::decode` overflowed its scratch
  sizing past ~733 K characters.
- On 32-bit targets, `Engine::encode` and `xmr::encode` panicked with a capacity
  overflow for inputs of roughly 1 GB and up; they now return
  `Error::InputTooBig`.
- `Engine::decode_into` docs omitted the 1024-byte decoded-size limit and that
  `output` must be at least as long as `input`.
- Builds on the 1.87 MSRV again (a const only used in assertions tripped
  `dead_code`).
- Documentation, README benchmark figures, CI jobs, and the fuzz target no longer
  describe the removed `unsafe-simd` feature or the old 1024-byte limit on the
  allocating API.

## [0.3.0] - 2026-08-15

### Added

- `unsafe-simd` feature, on by default: AVX2 encode and decode kernels on x86 and
  x86-64, chosen after a runtime CPU check. Builds without it stayed
  `#![forbid(unsafe_code)]`.
- `Engine::encode_32_batch` for batches of 32-byte inputs.
- A matrix encode kernel for short inputs and a weight-matrix decode path for
  payloads up to 24 characters.

## [0.2.0] - 2026-08-05

### Added

- `xmr` module: Monero's block-chunked Base58 (`encode`, `decode`, `encode_into`,
  `decode_into`, `encoded_len`, `decoded_len`).
- Public `encode` and `decode` modules exposing the `encode_slice` / `decode_slice`
  kernels and their `_unbounded` heap-scratch variants.

### Changed

- The whole crate is safe Rust under `#![forbid(unsafe_code)]`.
- `Engine::encode` and `Engine::decode` no longer have a size limit; inputs past the
  zero-allocation ceiling fall back to heap scratch.

### Removed

- **Breaking:** the public `unsafe` kernels `encode_slice_unsafe` and
  `decode_slice_unsafe`.

## [0.1.0] - 2026-04-27

### Added

- `Engine` with the `BITCOIN`, `MONERO`, `RIPPLE`, and `FLICKR` alphabets, plus
  custom alphabets through `Engine::new`.
- Allocating `encode` / `decode` (up to 1024 bytes / 2048 characters) and
  zero-allocation `encode_into` / `decode_into`.
- `no_std` support by disabling the default `std` feature.
- Optional `serde` feature.
- MSRV: Rust 1.87.

[0.4.3]: https://crates.io/crates/base58-turbo/0.4.3
[0.4.2]: https://crates.io/crates/base58-turbo/0.4.2
[0.4.1]: https://crates.io/crates/base58-turbo/0.4.1
[0.4.0]: https://crates.io/crates/base58-turbo/0.4.0
[0.3.0]: https://crates.io/crates/base58-turbo/0.3.0
[0.2.0]: https://crates.io/crates/base58-turbo/0.2.0
[0.1.0]: https://crates.io/crates/base58-turbo/0.1.0
