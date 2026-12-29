# svg

[English](README.md) | 简体中文

纯 Lin SVG 1.1/Tiny DOM 解析与序列化库（`v0.1.2`，`Lin >= 0.22.0-rc.1`）：基于 `lin-community/xml`，内置零 DOM 流式严格 XSS/SSRF 净化器、完整 Path `d` 指令解析（`M/L/H/V/C/S/Q/T/A/Z`）、2D 仿射变换、线性/径向渐变以及 `draw2d`/`image` RGBA 与 PNG 光栅化。

## 核心特性

- **DOM 解析与序列化**：基于 `lin-community/xml`（`>=0.1.5`）提供 `ParseSvg(input, sanitize)`、`ParseSvgSlice(input, sanitize)`、`SvgDocument.ToSvgString()`、`ToSafeSvgString()`、`ToSvgInto(dst)` 与 `ToSafeSvgInto(dst)`，内置硬性资源上限（`MAX_SVG_DEPTH = 64`、`MAX_SVG_NODES = 8192`、`MAX_PATH_COMMANDS = 16384`、`MAX_RASTER_DIM = 4096`）。
- **加固的零 DOM 流式 XSS / SSRF 净化器**：`SanitizeSvg` 与 `SanitizeSvgInto(input, dst)` 直接基于 `xml.XmlSliceReader` 流式输出，剥离禁用标签（`<script>`、`<foreignObject>`、`<image>`、SMIL `<animate>`/`<set>` 等）、`on*` 事件属性与不安全的 `href`/`xlink:href`/`src`/`url(...)`/`-moz-binding` 属性。`IsUnsafeHref` / `IsUnsafeAttr` 在匹配前剥离内嵌 ASCII 控制字符与空白（`<= 0x20`、`0x7F`），安全属性路径零分配，仅放行空值或以 `#` 开头的文档内锚点引用。
- **完整 Path `d` 引擎**：`ParsePathData`、`ParsePathDataInto(d, dst)`、`FlattenPath` 与 `FlattenPathInto(cmds, mat, dst)` 支持绝对与相对 `M/L/H/V/C/S/Q/T/A/Z` 指令，内置零分配精确十进制扫描与增量旋转圆弧扁平化。
- **变换与渐变**：提供 `Affine2D`（`Translate`、`Scale`、`RotateDeg`、`SkewXDeg`、`SkewYDeg`、`Mul`、`Apply`）、零分配 `ParseTransform`、零分配 `ParseSvgColor`、`ParseSvgNumberListInto` 与线性/径向 `SvgGradient` 采样。
- **光栅化渲染**：通过 `lin-community/draw2d` SIMD 扫描线/矩形填充与 `lin-community/image` 提供 `RasterizeSvgRgba`、`RasterizeSvgIntoCanvas`、`RenderSvgToImage` 与 `RenderSvgToPng`。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0-rc.1"`）：

```toml
[dependencies]
"lin-community/svg" = "0.1.2"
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

在 `aarch64-macos` 使用 **Lin `0.22.0-rc.1`**（`lin bench --opt speed --samples 5 --time 200ms`，100% 纯 Lin、零 `unsafe`、保留全部 XSS/SSRF/XML/深度/节点上限校验）实测对比：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | B/op（`0.1.1` -> `0.1.2`） | allocs/op（`0.1.1` -> `0.1.2`） |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchSvgParseAndSanitize` | `27.3 us` | **`6.1 us`** | **4.48×** | `7.7 KB` -> **`1.2 KB`**（-84%） | `150` -> **`11`**（-92.7%） |
| `BenchSvgSanitizeInto`（复用缓冲） | — | **`5.7 us`**（`33.7 MB/s`） | **4.79×** | **`773 B`** | **`8`** |
| `BenchSvgRasterize32x32` | `31.6 us` | **`13.6 us`** | **2.32×** | `10.1 KB` -> **`9.1 KB`** | `48` -> **`12`**（-75.0%） |
| `BenchSvgRasterizeIntoCanvas32x32` | — | **`10.5 us`** | **3.01×** | **`1001 B`**（-90%） | **`8`**（-83.3%） |
| `BenchSvgPathParseAndFlatten` | — | **`5.8 us`**（`16.2 MB/s`） | — | **`4.1 KB`** | **`7`** |
| `BenchSvgParseColor` | — | **`150.9 ns`** | — | **`0 B`** | **`0`** |
| `BenchSvgParseTransform` | — | **`774.8 ns`**（`71.4 MB/s`） | — | **`0 B`** | **`0`** |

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
