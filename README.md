# rubik-workspace

A rust workspace for the classical `n x n x n` Rubik's Cube

## Crates

- [`cube_core`](./cube_core/README.md) - Cube state engine, and mathematical specs.


## Build an test

Requires Rust 1.100.1

```sh
cargo test --workspace --all-features
cargo clippy --workspace --all-targets --al-features -- -D warnings
cargo fmt --all -- --check
cargo doc --workspace --all-features --no-deps
```

Examples: 

```sh
asfdasdfafd
```


## License
**Code** is licensed under **MIT**. See [`LICENSE`](.\LICENSE)

Copyright (c) 2026 Francisco Alas.