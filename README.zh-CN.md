# svg

[English](README.md) | 简体中文

纯 Lin SVG 1.1/Tiny DOM 解析与序列化库（`v0.1.5`，`Lin >= 0.22.0`）：基于 `lin-community/xml`，内置零 DOM 流式严格 XSS/SSRF 净化器、完整 Path `d` 指令解析（`M/L/H/V/C/S/Q/T/A/Z`）、2D 仿射变换、线性/径向渐变以及 `draw2d`/`image` RGBA 与 PNG 光栅化。

## 核心特性

- **DOM 解析与序列化**：基于 `lin-community/xml`（`>=0.1.5`）提供 `ParseSvg(input, sanitize)`、`ParseSvgSlice(input, sanitize)`、`SvgDocument.ToSvgString()`、`ToSafeSvgString()`、`ToSvgInto(dst)` 与 `ToSafeSvgInto(dst)`，内置硬性资源上限（`MAX_SVG_DEPTH = 64`、`MAX_SVG_NODES = 8192`、`MAX_PATH_COMMANDS = 16384`、`MAX_RASTER_DIM = 4096`）。
- **加固的零 DOM 流式 XSS / SSRF 净化器**：`SanitizeSvg` 与 `SanitizeSvgInto(input, dst)` 直接基于 `xml.XmlSliceReader` 流式输出，剥离禁用标签（`<script>`、`<foreignObject>`、`<image>`、SMIL `<animate>`/`<set>` 等）、`on*` 事件属性与不安全的 `href`/`xlink:href`/`src`/`url(...)`/`-moz-binding` 属性。`IsUnsafeHref` / `IsUnsafeAttr` 在匹配前剥离内嵌 ASCII 控制字符与空白（`<= 0x20`、`0x7F`），安全属性路径零分配，仅放行空值或以 `#` 开头的文档内锚点引用。
- **完整 Path `d` 引擎**：`ParsePathData`、`ParsePathDataInto(d, dst)`、`FlattenPath` 与 `FlattenPathInto(cmds, mat, dst)` 支持绝对与相对 `M/L/H/V/C/S/Q/T/A/Z` 指令，内置零分配精确十进制扫描与增量旋转圆弧扁平化。
- **变换与渐变**：提供 `Affine2D`（`Translate`、`Scale`、`RotateDeg`、`SkewXDeg`、`SkewYDeg`、`Mul`、`Apply`）、零分配 `ParseTransform`、零分配 `ParseSvgColor`、`ParseSvgNumberListInto` 与线性/径向 `SvgGradient` 采样。
- **光栅化渲染**：通过 `lin-community/draw2d` SIMD 扫描线/矩形填充与 `lin-community/image` 提供 `RasterizeSvgRgba`、`RasterizeSvgIntoCanvas`、`RenderSvgToImage` 与 `RenderSvgToPng`。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
"lin-community/svg" = "0.1.5"
```

## 快速上手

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

## 基准测试

在 `aarch64-macos` 使用 **Lin `0.22.0`**（`lin bench --opt speed --time 100ms --samples 3`，100% 纯 Lin、零 `unsafe`、保留全部 XSS/SSRF/XML/深度/节点上限校验）实测对比：

| 基准项 | `0.1.4` 基线 | `0.1.5` 优化后 | 变化 | B/op（`0.1.4` -> `0.1.5`） | allocs/op（`0.1.4` -> `0.1.5`） |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchSvgParseAndSanitize` | `6.7 us` | **`5.4 us`** | **-19.0%** | `1.3 KB` -> **`1.1 KB`** | `11` -> **`9`** |
| `BenchSvgSanitizeInto`（复用缓冲） | `6.1 us`（`31.8 MB/s`） | **`4.8 us`**（`40.3 MB/s`） | **-20.9%** | `750 B` -> **`653 B`** | `8` -> **`6`** |
| `BenchSvgRasterize32x32` | `12.4 us` | **`10.0 us`** | **-19.3%** | `9.1 KB` -> **`8.1 KB`** | `12` -> **`4`** |
| `BenchSvgRasterizeIntoCanvas32x32` | `11.3 us` | **`9.0 us`** | **-20.1%** | `1020 B` -> **`0 B`** | `8` -> **`0`** |
| `BenchSvgPathParseAndFlatten` | `6.3 us`（`14.8 MB/s`） | **`3.5 us`**（`26.8 MB/s`） | **-44.8%** | `4.1 KB` -> **`1.4 KB`** | `7` -> **`3`** |
| `BenchSvgParseColor` | `157.6 ns` | **`88.5 ns`** | **-43.9%** | **`0 B`** | **`0`** |
| `BenchSvgParseTransform` | `602.9 ns`（`91.7 MB/s`） | **`509.1 ns`**（`108.6 MB/s`） | **-15.6%** | **`0 B`** | **`0`** |

## 跨目标支持与说明

- 已通过 `native --include-tests`、`x86_64-linux --include-tests`、`x86_64-windows --include-tests`、`wasm32-wasi` 与 `js-none` 零警告检查，18/18 测试在普通与 `--race` 模式下全部通过。
- 依赖：`lin-community/xml`（`>=0.1.5`）、`lin-community/draw2d`（`>=0.2.3`）、`lin-community/image`（`>=0.2.4`）。聚焦 SVG 1.1/Tiny 几何渲染，不包含完整 CSS 级联、滤镜与内嵌文本排版。

## 验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
