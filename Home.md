Welcome to the subnautica2_tileset wiki!

* Live demo: https://joric.github.io/subnautica2_tileset
* Source code: https://github.com/joric/subnautica2_tileset
* Experimental map: https://joric.github.io/subnautica

## General Info

* The whole process is described on the wiki here: https://github.com/joric/subnautica/wiki/

TL;DR: I've made a UE4SS script that moves the camera around and captures the RenderTarget into tiles.

* Script in question: https://github.com/joric/subnautica2_tileset/blob/main/scripts/TileCaptureRT_v2.lua
* Building tiles: https://github.com/joric/subnautica2_tileset/blob/main/scripts/CaptureConvert_V2.cmd
* Reddit: https://www.reddit.com/r/subnautica/comments/1tqt0uz/subnautica_2_map_in_full_128k_resolution

## Tilesets

### Capture V1

* Alpha version. Uses `TileCaptureRT_v1.lua`, `montage_16x16.cmd`, `make_tiles_vips.cmd` (see [scripts](https://github.com/joric/subnautica2_tileset/tree/main/scripts) directory).
* Source tile size 2048p, grid 16x16, chunk size 25600. Centered on observatory.
* Map bounds in chunks (multiply by 25600): `{left:-17, top:8, right: -1, bottom: 24}`
* Destination tile size 512p, 6 zoom levels (32k map).
* See https://github.com/joric/subnautica/wiki/ for details.

### Capture V2

* Hand-drawn mask, (see scripts), map bounds in 9375u chunks: grid 32x15, left: -41, top: 39.
* Map image: 131072x131072 pixels, 512x512 tiles (webp+alpha, 75% compresion), 38397 files, 403 MB total.
* Map size: 32x15 chunks (captured at 4096x4096 px), 9375 units each, 300000x140625 units, 3.0x1.406 km.
* Total map size (approx.): map coverage vs biome texture ~150px/1024 = 6.82%, about 20x20 km.
* To fix alpha edges use resize instead of thumbnail, `vips resize a.v alpha.v 32` (force pushed on Jun 1 2026).
