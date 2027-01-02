# svg

English | [简体中文](README.zh-CN.md)

Pure-Lin SVG 1.1/Tiny DOM parser and serializer (`v0.1.5`, `Lin >= 0.22.0`), built on `lin-community/xml`, with a strict streaming zero-DOM XSS/SSRF sanitizer, full Path `d` command parser (`M/L/H/V/C/S/Q/T/A/Z`), 2D affine transforms, linear/radial gradients, and `draw2d`/`image` RGBA & PNG rasterization.

## Features

- **DOM Parser & Serializer**: `ParseSvg(input, sanitize)`, `ParseSvgSlice(input, sanitize)`, `SvgDocument.ToSvgString()`, `ToSafeSvgString()`, `ToSvgInto(dst)`, and `ToSafeSvgInto(dst)` backed by `lin-community/xml` (`>=0.1.5`), enforcing hard resource bounds (`MAX_SVG_DEPTH = 64`, `MAX_SVG_NODES = 8192`, `MAX_PATH_COMMANDS = 16384`, `MAX_RASTER_DIM = 4096`).
- **Hardened Streaming XSS / SSRF Sanitizer**: `SanitizeSvg` and `SanitizeSvgInto(input, dst)` stream directly over `xml.XmlSliceReader` with zero DOM allocations, stripping forbidden tags (`<script>`, `<foreignObject>`, `<image>`, SMIL `<animate>`/`<set>`, etc.), `on*` event handlers, and unsafe `href`/`xlink:href`/`src`/`url(...)`/`-moz-binding` attributes. `IsUnsafeHref` / `IsUnsafeAttr` strip embedded ASCII control characters and whitespace (`<= 0x20`, `0x7F`) before matching with zero allocations on safe attributes and allow only empty values or internal `#id` fragment references.
- **Full Path `d` Engine**: `ParsePathData`, `ParsePathDataInto(d, dst)`, `FlattenPath`, and `FlattenPathInto(cmds, mat, dst)` support absolute and relative `M/L/H/V/C/S/Q/T/A/Z` commands with zero-alloc exact decimal scanning and incremental-rotation arc flattening.
- **Transforms & Gradients**: `Affine2D` (`Translate`, `Scale`, `RotateDeg`, `SkewXDeg`, `SkewYDeg`, `Mul`, `Apply`), zero-alloc `ParseTransform`, zero-alloc `ParseSvgColor`, `ParseSvgNumberListInto`, and linear/radial `SvgGradient` sampling.
- **Rasterization**: `RasterizeSvgRgba`, `RasterizeSvgIntoCanvas`, `RenderSvgToImage`, and `RenderSvgToPng` using `lin-community/draw2d` SIMD span/rect primitives and `lin-community/image`.

## Installation

Add `svg` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
"lin-community/svg" = "0.1.5"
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

Measured on `aarch64-macos` with **Lin `0.22.0`** (`lin bench --opt speed --time 100ms --samples 3`, 100% pure Lin, zero `unsafe`, all XSS/SSRF/XML/depth/node limits active):

| Benchmark | `0.1.4` Baseline | `0.1.5` Optimized | Delta | B/op (`0.1.4` -> `0.1.5`) | allocs/op (`0.1.4` -> `0.1.5`) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchSvgParseAndSanitize` | `6.7 us` | **`5.4 us`** | **-19.0%** | `1.3 KB` -> **`1.1 KB`** | `11` -> **`9`** |
| `BenchSvgSanitizeInto` (reusable buffer) | `6.1 us` (`31.8 MB/s`) | **`4.8 us`** (`40.3 MB/s`) | **-20.9%** | `750 B` -> **`653 B`** | `8` -> **`6`** |
| `BenchSvgRasterize32x32` | `12.4 us` | **`10.0 us`** | **-19.3%** | `9.1 KB` -> **`8.1 KB`** | `12` -> **`4`** |
| `BenchSvgRasterizeIntoCanvas32x32` | `11.3 us` | **`9.0 us`** | **-20.1%** | `1020 B` -> **`0 B`** | `8` -> **`0`** |
| `BenchSvgPathParseAndFlatten` | `6.3 us` (`14.8 MB/s`) | **`3.5 us`** (`26.8 MB/s`) | **-44.8%** | `4.1 KB` -> **`1.4 KB`** | `7` -> **`3`** |
| `BenchSvgParseColor` | `157.6 ns` | **`88.5 ns`** | **-43.9%** | **`0 B`** | **`0`** |
| `BenchSvgParseTransform` | `602.9 ns` (`91.7 MB/s`) | **`509.1 ns`** (`108.6 MB/s`) | **-15.6%** | **`0 B`** | **`0`** |

## Cross-Target Support & Scope

- Checked with zero warnings on `native --include-tests`, `x86_64-linux --include-tests`, `x86_64-windows --include-tests`, `wasm32-wasi`, and `js-none`, with 18/18 tests passing under both normal and `--race`.
- Dependencies: `lin-community/xml` (`>=0.1.5`), `lin-community/draw2d` (`>=0.2.3`), `lin-community/image` (`>=0.2.4`). Targets SVG 1.1/Tiny geometry rather than full CSS cascade, filters, or embedded text shaping.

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
