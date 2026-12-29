# svg

English | [简体中文](README.zh-CN.md)

Pure-Lin SVG 1.1/Tiny DOM parser and serializer (`v0.1.0`, `Lin >= 0.22.0`), built on `lin-community/xml`, with a strict XSS/SSRF sanitizer, full Path `d` command parser (`M/L/H/V/C/S/Q/T/A/Z`), 2D affine transforms, linear/radial gradients, and `draw2d`/`image` RGBA & PNG rasterization.

## Features

- **DOM Parser & Serializer**: `ParseSvg(input, sanitize)` and `SvgDocument.ToSvgString()` backed by `lin-community/xml`, enforcing hard resource bounds (`MAX_SVG_DEPTH = 64`, `MAX_SVG_NODES = 8192`, `MAX_PATH_COMMANDS = 16384`, `MAX_RASTER_DIM = 4096`).
- **Hardened XSS / SSRF Sanitizer**: `SanitizeSvg` strips forbidden tags (`<script>`, `<foreignObject>`, `<image>`, etc.), `on*` event handlers, and unsafe `href`/`xlink:href`/`src` attributes. At commit `6bafad3`, `IsUnsafeHref` / `IsUnsafeAttr` strip embedded ASCII control characters and whitespace (`<= 0x20`, `0x7F`) before matching and allow only empty values or internal fragment references starting with `#`.
- **Full Path `d` Engine**: `ParsePathData` and `FlattenPath` support absolute and relative `M/L/H/V/C/S/Q/T/A/Z` commands with cubic/quadratic Bezier and arc flattening.
- **Transforms & Gradients**: `Affine2D` (`Translate`, `Scale`, `RotateDeg`, `SkewXDeg`, `SkewYDeg`, `Mul`, `Apply`), `ParseTransform`, `ParseSvgColor`, and linear/radial `SvgGradient` sampling.
- **Rasterization**: `RasterizeSvgRgba`, `RenderSvgToImage`, and `RenderSvgToPng` using `lin-community/draw2d` and `lin-community/image`.

## Installation

Add `svg` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
"lin-community/svg" = ">=0.1.0"
```

## Quick Start

```lin
import svg

let dirty = """
<svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 32 32">
  <script>evil()</script>
  <rect x="2" y="2" width="28" height="28" fill="#22d3ee" onclick="alert(1)"/>
</svg>
"""

let cleanXml = try svg.SanitizeSvg(dirty)
let pngBytes = try svg.RenderSvgToPng(cleanXml, 32, 32, 0x00000000u32)

let cmds = try svg.ParsePathData("M 4 4 L 28 4 A 4 4 0 0 1 28 12 Z")
```

## Benchmarks

Verified on `Lin 0.22.0-dev` snapshot (native):

| Benchmark | Time | Memory / Allocs | Notes |
| --- | --- | --- | --- |
| `BenchSvgParseAndSanitize` | `19.7 us` | `5.9 KB`, `97 allocs` | Measured at `fa3a323` |
| `BenchSvgRasterize32x32` | `32.0 us` | `10.1 KB`, `48 allocs` | Measured at `fa3a323` |

## Cross-Target Support & Scope

- Checked with zero warnings on `native --include-tests`, `x86_64-linux`, `wasm32-wasi`, and `js-none`.
- Benchmarks above were measured at parent commit `fa3a323` prior to the `6bafad3` ASCII control-char stripping and fragment-only `href` allowlist hardening; tests (`3/3`) pass on `6bafad3`.
- Dependencies: `lin-community/xml` (`>=0.1.3`), `lin-community/draw2d` (`>=0.2.3`), `lin-community/image` (`>=0.2.4`). Targets SVG 1.1/Tiny geometry rather than full CSS cascade, filters, or embedded text shaping.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
