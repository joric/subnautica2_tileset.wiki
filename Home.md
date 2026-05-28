Welcome to the subnautica2_tileset wiki!

* Live demo: https://joric.github.io/subnautica2_tileset
* Source code: https://github.com/joric/subnautica2_tileset
* Experimental map: https://joric.github.io/subnautica

## Tilesets

### Capture V1

* Alpha version. Uses `TileCaptureRT_v1.lua`, `montage_16x16.cmd`, `make_tiles_vips.cmd` (see [scripts](https://github.com/joric/subnautica2_tileset/tree/main/scripts) directory).
* Source tile size 2048p, grid 16x16, chunk size 25600. Centered on observatory.
* Map bounds in chunks (multiply by 25600): `{left:-17, top:8, right: -1, bottom: 24}`
* Destination tile size 512p, 6 zoom levels (32k map).
* See https://github.com/joric/subnautica/wiki/ for details.

### Capture V2

* Captured in 128k resolution (16 gigapixels), 403 Mb. 32x15 9375u chunks, 4096p tiles, hand-drawn mask, see scripts.
* Map bounds in 9375u chunks: grid 32x15, left: -41, top: 39.