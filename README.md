# ski.js

Zero-dependency JavaScript Canvas2D and WebGL2 drawing library inspired by Processing.js. **13.8 KB minified**, targeting 60 FPS in the browser with 250,000+ jsDelivr CDN downloads.

## Features

- Compact 2D drawing API modeled after Processing.js (`requestAnimationFrame` loop, transforms, shapes, text layout)
- Built-in vector math, circle-line collision utilities, points helpers, and offscreen canvas caching
- WebGL2 / GLSL image filter add-ons with no runtime dependencies

## Quick Start

Load via jsDelivr:

```html
<script src="https://cdn.jsdelivr.net/gh/thelegendski/ski.js/src/mini.js"></script>
<script>
  size(600, 400);
  function draw() {
    background(20, 24, 34);
    fill(240, 120, 80);
    circle(mouseX, mouseY, 24);
  }
</script>
```

## Contributing

Bug reports and pull requests are welcome. See [CREDITS.md](./CREDITS.md) for contributors and acknowledgments.

## License

MIT — see [LICENSE](./LICENSE).
