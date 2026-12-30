# open.colors — latest build

Color conversion and palette generation from the terminal: HEX, RGB, HSL, HCL,
OKLCH and CMYK conversions, tonal palettes from a base color, and random color
picking. Single static Rust binary, fully offline. Commands: `convert`, `rgb`,
`hsl`, `hcl`, `oklch`, `cmyk`, `palette`, `random`, `figma` (closest-match
lookup and palette browsing over bundled Figma palette data). Also includes
**Colors Vision**, a macOS desktop app that reads the colour of objects pointed
at the camera and reports HEX/RGB/OKLab/OKLCH/HSL values.

## Download

| Platform            | Asset                                         |
| ------------------- | --------------------------------------------- |
| Linux x86_64        | `cli-open-colors-x86_64-unknown-linux-gnu`    |
| Linux ARM64         | `cli-open-colors-aarch64-unknown-linux-gnu`   |
| macOS Apple Silicon | `cli-open-colors-aarch64-apple-darwin`        |
| macOS Intel         | `cli-open-colors-x86_64-apple-darwin`         |
| Windows x86_64      | `cli-open-colors-x86_64-pc-windows-msvc.exe`  |
| Windows ARM64       | `cli-open-colors-aarch64-pc-windows-msvc.exe` |

Desktop app — **Colors Vision** camera colour meter:

| Platform            | Asset                                              |
| ------------------- | -------------------------------------------------- |
| macOS (app bundle)  | `desktop-colors-vision-macos.dmg` (`.app` ×2 arch) |
| macOS Apple Silicon | `desktop-colors-vision-aarch64-apple-darwin`       |
| macOS Intel         | `desktop-colors-vision-x86_64-apple-darwin`        |
| Linux x86_64        | `desktop-colors-vision-x86_64-unknown-linux-gnu`   |
| Windows x86_64      | `desktop-colors-vision-x86_64-pc-windows-msvc.exe` |

The DMG contains `arm64/Colors Vision.app` and `x86_64/Colors Vision.app`
(ad-hoc signed — right-click → Open on first launch). Raw binaries install
anywhere on `PATH`; a camera is required at runtime.

No runtime dependencies.

## Install from source

```sh
git clone https://github.com/hieudoanm/open.colors
cd open.colors
cargo build --release     # binary: target/release/open-colors (prints size)
./scripts/install-local.sh # install to ~/.local/bin
./scripts/install.sh --desktop   # install Colors Vision.app to /Applications
```

## Quick start

```sh
open-colors convert "#ff5733"
open-colors palette "#6366f1"
open-colors random 5
open-colors figma "blue"        # closest Figma palette match
```

Global flags: `--json` (`-j`) and `--swatch`. Palette/random commands accept
`--seed` for deterministic output.

## Documentation

- [README](https://github.com/hieudoanm/open.colors#readme)
- [Usage](https://github.com/hieudoanm/open.colors/blob/master/docs/usage.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
