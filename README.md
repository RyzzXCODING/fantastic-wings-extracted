# Fantastic Wings — Extracted Assets & Models

Hasil ekstraksi **texture wings** dan **model wings** dari mod Minecraft
[Fuzss/fantastic-wings](https://github.com/Fuzss/fantastic-wings).

- **Sumber:** branch `26.4.x` (mod versi `26.4.2`), commit `b87bcd968773041aaf95c8c34e292039411ecfa5`
- **Lisensi aset:** MIT — Copyright (c) 2018 Paul Fulham (`LICENSE-ASSETS.md`)
- **Lisensi kode:** MIT (`LICENSE.md`)

## Isi folder

| Path | Keterangan |
| --- | --- |
| `assets/fantasticwings/textures/entity/equipment/wings/` | 11 texture wings asli (64×64 RGBA) |
| `assets/fantasticwings/textures/item/` | 12 texture item botol wings (16×16) |
| `assets/fantasticwings/models/` & `items/` | Model JSON item botol wings |
| `data/fantasticwings/fantasticwings/wings/` | Definisi 11 tipe wings (model `avian` / `insectoid`) |
| `models/avian_wings.obj` + `.mtl` | Model 3D wings avian (8 tulang + 8 feather, 64 quad) |
| `models/insectoid_wings.obj` + `.mtl` | Model 3D wings insectoid (2 sayap, 4 quad) |
| `models/wing_parts.json` | Data part, offset, ukuran cube, dan texOffs |
| `previews/` | Render preview tiap wings (PNG transparan) + contact sheet |
| `source/java/` | Source Java model asli (referensi geometri & UV) |
| `extraction_meta.json` | Metadata sumber ekstraksi |
| `fantastic-wings-source.zip` | Arsip zip dari seluruh folder ini |

## Daftar wings

| Wings | Model | Preview |
| --- | --- | --- |
| `angel` | avian | `previews/angel.png` |
| `bat` | avian | `previews/bat.png` |
| `blue_butterfly` | insectoid | `previews/blue_butterfly.png` |
| `dragon` | avian | `previews/dragon.png` |
| `evil` | avian | `previews/evil.png` |
| `fairy` | insectoid | `previews/fairy.png` |
| `fire` | avian | `previews/fire.png` |
| `metallic` | avian | `previews/metallic.png` |
| `monarch_butterfly` | insectoid | `previews/monarch_butterfly.png` |
| `parrot` | avian | `previews/parrot.png` |
| `slime` | insectoid | `previews/slime.png` |

## Catatan teknis

- Di mod ini geometri wings dibuat secara prosedural di Java (`AvianWingsModel`,
  `InsectoidWingsModel`), bukan file model JSON. Script `../extract_wings.py`
  mem-parsing definisi `addOrReplaceChild(...)` / `addBox(...)` / `texOffs(...)`
  dari source Java lalu mengekspornya menjadi OBJ dengan UV layout vanilla
  `ModelPart.Cube` (peta UV 64×64).
- Avian: 4 tulang per sisi (`coracoid`, `humerus`, `ulna`, `carpals`) dan
  4 feather per sisi (`coracoid`, `tertiary`, `secondary`, `primary`).
- Insectoid: 2 bidang sayap tipis (tebal 0), masing-masing memakai dua region
  texture (sisi NORTH dan SOUTH).
- Feather avian diekspor sebagai bidang dua sisi (NORTH + SOUTH); tulang
  diekspor sebagai cube 6 sisi.
- Satuan model 1/16 blok (skala vanilla), sumbu Y sudah di-flip agar cocok
  untuk viewer 3D standar (Y ke atas).
- `*.mtl` mengarah ke texture default (`angel.png` untuk avian,
  `blue_butterfly.png` untuk insectoid); ganti `map_Kd` untuk tipe lain.

## Preview

- Semua wings: `previews/wings_preview_sheet.png`
- Semua texture: `previews/wing_textures_sheet.png`
