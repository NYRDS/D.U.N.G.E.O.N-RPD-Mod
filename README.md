# D.U.N.G.E.O.N (RPD mod)

RU post-apocalyptic (S.T.A.L.K.E.R-flavored) town-hub mod: a hub-and-branch
map of predesigned locations — Kordon (town), Bar, Apteka, ATP, poseloks,
labs, sewers — with gun-wielding mobs, custom tiles and RU strings.
Author: Naркодил (2022). Mirrored and maintained here by NYRDS.

- **Distributed version:** v9 (zip `D.U.N.G.E.O.N_v9.zip`; repo == zip after
  the 2026-12-20 cleanup)
- **Layout:** NESTED — content lives under `D.U.N.G.E.O.N/` (the zip's inner
  directory). The engine `--mod` name is `D.U.N.G.E.O.N`.
- **Engine requirement:** old (`rpd 929` era) — runs on current engines via
  the data-driven level format.

## Live-testing

```bash
bash ../../mod_compat_sweep.sh                # boot + construct all kinds
TARGETS=d_u_n_g_e_o_n bash /path/to/remixed-dungeon/tools/mod_levels_test.sh
```

## Directory structure (under `D.U.N.G.E.O.N/`)

| Path | Role |
|---|---|
| `version.json` | mod manifest |
| `Dungeon.json` | level registry (at content root, not in levelsDesc/): `Levels` id → `{kind, depth, size, file, music, treasury}`; `Graph` hub-and-branch adjacency; `Entrance: "0"` |
| `levelsDesc/*.json` | predesigned locations: `Kordon.json` (48×48 town), `predbannic.json` (96×96 start yard), `Bar`, `Apteka`, `ATP`, `lab`, `mini_lab`, `poseloks`, `post`, `sovet`, `svalka`, `Novikov_Shop`, `Treasury*`, `Bestiary`, test floors. Fields: `width,height,map[],tiles,water,entrance,exit,objects[],items[],mobs[],multiexit` |
| `levelsDesc/Kordon.json` `objects[]` | `Sign` objects (story texts) — the only kind this mod places explicitly |
| `tiles_*.png` | per-location tilesets (`tiles_kordon`, `tiles_predbannic`, `tiles_stalker_inside`, …); `tiles0..4.png` generic; `*_x.png` are the engine-generated atlas inputs |
| `mobsDesc/`, `mobs/*.png` | 2 mob kinds + sheets |
| `spritesDesc/` | 13 sprite descs (mobs + hero layers) |
| `scripts/items`, `scripts/lib` | 12 lua files (custom guns/ammo item classes) |
| `sound/` | location music (`Agroprom.mp3` etc.) |
| `strings_ru.json` | RU strings, `[key, value]` per line |
| `hero/`, `items/`, `ui/`, `effects/` | art |
| `items.png`, `specks.png`, mob pngs at root | sprite sheets referenced by bare filename from descs |

## Engine integration notes

- **Statue rendering (fixed 2026-12-20):** `predbannic.json`'s map contains
  233 cells of deprecated terrain 35 (`Terrain.STATUE`); the engine converts
  each into a `statue` level object. The engine statue script, in the xyz
  (isometric) tilemap mode, draws from `levelObjects/objects.png` frame
  `128` — this mod shipped a stale 16-frame `levelObjects/objects.png` (and
  `barrels.png`) that shadowed the engine's 144-frame sheet →
  `ModError: bad index 128 … for statue` on scene creation = **the mod was
  unbootable** (GameScene died before the first frame). Both stale sheets
  deleted; the engine sheets serve statue/barrel art again.
- Junk backup files (`tiles0 (6).png`, `beta.matras (4).png`,
  `tiles_shablon (5).png`, `levelsDesc/Kordon (3).json`, `items/chaosBow
  (1).png`, `items/ranged (2).png`) deleted 2026-12-20.
- `Lab.mp3` (lab/mini_lab music) ships nowhere — engine logs
  `Internal file not found` and plays no music there. Harmless; left as-is.

## Fix history (local maintenance line)

- 2026-09-10: JSON strictification + lua formatting normalization
  (trailing whitespace, EOF newlines, BOMs).
- 2026-12-20 QA round: removed stale `levelObjects/` engine-sheet shadows
  (boot-fatal) + 6 junk backup files. Boot gate now PASSes (all kinds
  construct, game state initializes).
