# crates/ — open.colors Rust workspace

The Rust workspace behind the color-tooling engine — conversion/manipulation
core consumed by the CLI and wasm surface.

Members of the root Cargo workspace. Clients (CLI, desktop, extensions, landing)
never reimplement shared logic — they consume these crates.

| Crate                                   | Kind                   | Purpose                                                     |
| --------------------------------------- | ---------------------- | ----------------------------------------------------------- |
| [`open-colors-cli`](open-colors-cli/)   | binary (`open-colors`) | Color conversion and palette generation CLI                 |
| [`open-colors-core`](open-colors-core/) | library                | Colour conversions and palette math for the open-colors CLI |
| [`open-colors-wasm`](open-colors-wasm/) | library                | WebAssembly bindings for the colors core library            |

## Layering

```
open-colors-cli  ──┐
open-colors-wasm ──┘
```

`open-colors-core` owns the shared logic; consumers stay thin shells over it.

## Commands

```bash
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all -- --check
cargo run -p open-colors-cli# run the CLI
```

The Rune desktop app under `packages/apps/desktop/rune` is deliberately
**excluded** from this workspace — it pins the Rune framework by git revision
and carries its own lockfile.
