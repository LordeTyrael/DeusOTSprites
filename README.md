# DeusOT Sprites

Sprite assets from DeusOT (custom Tibia 12 client), exported from the client's LZMA sprite sheets (`sprites-*.bmp.lzma` + `catalog-content.json` + `appearances-*.dat`) into individual PNGs.

Most files are sheets, not single frames. Dimensions are multiples of the sprite cell size, so animation sits inside the same image. An outfit at 256×576 is a 4×9 grid of 64×64 cells, and effects are tall strips of stacked frames.

| Folder   | Files  | Size    | Common size     |
| -------- | ------ | ------- | --------------- |
| itens    | 44,185 | 92.4 MB | 32×32, 64×64    |
| effects  | 276    | 1.3 MB  | 32×256          |
| outfits  | 1,637  | 128 MB  | 256×576         |
| missiles | 80     | 0.2 MB  | 96×96           |

194 items, 2 outfits and 1 effect were empty and were not included.

Names carry the appearance id from `appearances-*.dat`, zero-padded, so they sort the way you'd expect: `item_00100.png`, `outfit_00002.png`, `effect_0001.png`, `missile_001.png`.

Folders on GitHub cap at 1,000 files, split by id range (`itens/00000-00999/`, `outfits/01000-01999/`). `effects` and `missiles` stay flat at 276 and 80.

The PNGs are bare: `IHDR`, `IDAT`, `IEND` and nothing else.

Tibia and all related names, characters, and assets are trademarks and copyrights of CipSoft GmbH.
