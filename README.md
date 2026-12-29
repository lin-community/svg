# svg

Pure-Lin SVG 1.1/Tiny DOM parser & serializer (built on `xml`), strict XSS/SSRF sanitizer (strips `<script>`, `on*`, `javascript:`/`vbscript:`/`data:`/`http(s)://`/`file:` hrefs, `<foreignObject>`, `<image>`, and enforces `MAX_SVG_DEPTH=64`), full Path `d` command parser (`M/L/H/V/C/S/Q/T/A/Z` abs+rel with Bezier/arc flattening), basic shapes, 2D affine transforms, linear/radial gradients, and `draw2d`/`image` RGBA & PNG rasterization.

## License

Apache-2.0 — see [LICENSE](LICENSE).
