# svg

[English](README.md) | 简体中文

纯 Lin SVG 1.1/Tiny DOM 解析与序列化库（`v0.1.0`，`Lin >= 0.22.0`）：基于 `lin-community/xml`，内置严格 XSS/SSRF 净化器、完整 Path `d` 指令解析（`M/L/H/V/C/S/Q/T/A/Z`）、2D 仿射变换、线性/径向渐变以及 `draw2d`/`image` RGBA 与 PNG 光栅化。

## 核心特性

- **DOM 解析与序列化**：基于 `lin-community/xml` 提供 `ParseSvg(input, sanitize)` 与 `SvgDocument.ToSvgString()`，内置硬性资源上限（`MAX_SVG_DEPTH = 64`、`MAX_SVG_NODES = 8192`、`MAX_PATH_COMMANDS = 16384`、`MAX_RASTER_DIM = 4096`）。
- **加固的 XSS / SSRF 净化器**：`SanitizeSvg` 剥离禁用标签（`<script>`、`<foreignObject>`、`<image>` 等）、`on*` 事件属性与不安全的 `href`/`xlink:href`/`src` 属性。自提交 `6bafad3` 起，`IsUnsafeHref` / `IsUnsafeAttr` 在匹配前剥离内嵌 ASCII 控制字符与空白（`<= 0x20`、`0x7F`），并且仅放行空值或以 `#` 开头的文档内锚点引用。
- **完整 Path `d` 引擎**：`ParsePathData` 与 `FlattenPath` 支持绝对与相对 `M/L/H/V/C/S/Q/T/A/Z` 指令及贝塞尔曲线/圆弧扁平化。
- **变换与渐变**：提供 `Affine2D`（`Translate`、`Scale`、`RotateDeg`、`SkewXDeg`、`SkewYDeg`、`Mul`、`Apply`）、`ParseTransform`、`ParseSvgColor` 与线性/径向 `SvgGradient` 采样。
- **光栅化渲染**：通过 `lin-community/draw2d` 与 `lin-community/image` 提供 `RasterizeSvgRgba`、`RenderSvgToImage` 与 `RenderSvgToPng`。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
"lin-community/svg" = ">=0.1.0"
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

在 `Lin 0.22.0-dev` 快照（native）上实测：

| 基准项 | 耗时 | 内存 / 分配次数 | 备注 |
| --- | --- | --- | --- |
| `BenchSvgParseAndSanitize` | `19.7 us` | `5.9 KB`，`97 allocs` | 测于 `fa3a323` |
| `BenchSvgRasterize32x32` | `32.0 us` | `10.1 KB`，`48 allocs` | 测于 `fa3a323` |

## 跨目标支持与说明

- 已通过 `native --include-tests`、`x86_64-linux`、`wasm32-wasi`、`js-none` 零警告检查。
- 上述基准数据测于父提交 `fa3a323`（在 `6bafad3` 剥离 ASCII 控制字符与仅放行 `#id` 的 `href` 白名单加固之前）；`6bafad3` 上全部测试（`3/3`）通过。
- 依赖：`lin-community/xml`（`>=0.1.3`）、`lin-community/draw2d`（`>=0.2.3`）、`lin-community/image`（`>=0.2.4`）。聚焦 SVG 1.1/Tiny 几何渲染，不包含完整 CSS 级联、滤镜与内嵌文本排版。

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
