# IHU 3.0 Zero-DLL HUD & Optimization Notes

This document summarizes the architecture, safety invariants, and car-verified findings for running live turn-by-turn navigation on the **Volvo SPA IHU 3.0 (`Sensus 4.2.13`)** windshield Head-Up Display (`GetHeadUpDisplay = 2`) without DLL injection.

Much of the underlying `DIMManager.exe` FunctionDB RPC and `TbT` message format knowledge comes from Elliot Nash's (`elliotnash` / `sensus-oss`) [sensus-hud-research](https://github.com/elliotnash/sensus-hud-research) (MIT) and [SensusAndroidAutoPlus `feat/hud`](https://github.com/elliotnash/SensusAndroidAutoPlus/tree/feat/hud) (GPL 3.0).

---

## 1. Why Hardcoding FunctionDB Slot 14 Crashes IHU 3.0

On IHU 3.2, `DIMManager.exe`'s FunctionDB queue was observed on slot 14 (`ebid 0x0e`).

On **IHU 3.0 (`Sensus 4.2.13`)**:
- **Slot 14 does NOT belong to `DIMManager.exe`** — it belongs to a vehicle-data/telematics service. Injecting TbT messages into slot 14 triggers Sensus's *"Failed to send vehicle data"* notification and can crash/reboot the IHU.
- **`DIMManager.exe` lives on slot 13 (`ebid 0x0d`)**, verified on-car via `funcdb_slots.txt` and live getter calls (`HUDStatus=2/2 DIMSize=2 DIMConn=1` in 12 ms).

Because slot indices can differ across Sensus builds, `src/hud.c` **never hardcodes a slot number**.

---

## 2. Three-Step Read-Only Discovery & Verification Pipeline

Before sending any `TbT` write, `q_open()` runs:

1. **Pass A — Passive read-only queue scan:** Inspects `UI_FUNCDB_QUEUE_FUNCTION_00..39` (using read-only mapping when available) and looks for `DIMManager` UTF-16 signatures (`[DIM-C]`, `TbTArea`, `SoundArea`, `NAVI_Full`, `HUDStt`, `DimSize`, `Android Auto+`).
2. **Pass B — `UICommonLib.dll` server registry scan:** Scans known/discovered shared-memory registry maps read-only for `EVHANDLER_EVNAME_DIMMANAGER.EXE` to map the authoritative `reg_slot`.
3. **Pass C — Live 0-arg read-only getter verification:** Calls `Get_HUDStatus` (`0x0009`), `Get_DIMScreenSize` (`0x000A`), and `IsDIMConnected` (`0x000C`) on the candidate slot (`reg_slot` preferred, else unique `passive_slot`). `Get_HUDStatus` must return a valid 4-byte response matching the unit's `GetHeadUpDisplay` setting before `q_ready` becomes `1`.

### Transport Safety Rules
- **Never reset `OFF_SYNC` when `syncWord == 2`:** `syncWord == 2` means `DIMManager.exe` is actively executing inside `DoAction`. Only states `1` (pending wake) or `4` (completed response) may ever be restored.
- **Crash-handler release:** `hud_crash_release()` in `src/log.c` clears `OFF_SYNC` only if `syncWord` is `1` or `4` while `q_in_inject` is set.
- **No custom DLL injection:** `AAProdigy.exe` communicates directly via the verified shared-memory queue and `EVHANDLER_EVNAME_DIMMANAGER.EXE` wake event.

---

## 3. HUD Lane Guidance (`TbTPic_LaneInfo`)

Defaulted **off (`hud_lanes = 0`)** on IHU 3.0: on-car testing and `DIMManager.exe` inspection confirmed that IHU 3.0 (`GetHeadUpDisplay = 2`) only bundles `DIMTbT.symb` and `DIMTbT_LHUD.symb` (no `DIMTbT_HUD-V43X.symb`), and factory Sensus navigation on this HUD model does not display a HUD lane bar — lanes render on the DIM only. The toggle remains in settings for newer V43X HUD units.

When `hud_lanes = 1`, `q_guide()` populates the 5th by-value object (`TbTPic_LaneInfo`) in `DimTbTCreatePicture` (`funcID 0x000D`) while leaving `ThreeImagesArea` (words `85..149`) untouched:

| Word offset | Field | Meaning |
|---:|---|---|
| `292` | `laneCnt` | Number of lane cells (`0` hides the lane bar, max `12` from AA) |
| `297..312` | `C[0..15]` | Available-arrow bitmask (drawn white) |
| `313..328` | `D[0..15]` | Recommended-arrow bitmask (drawn cyan when `E[i] == 1`) |
| `329..344` | `E[0..15]` | On-route highlight bool (`1` = highlighted cyan) |
| `361` | `IsKeepLeft` | Keep-left flag |

Bitmask (45°/step CW): `0x01` straight, `0x02` slight-R, `0x04` right, `0x08` sharp-R, `0x10` U-turn, `0x20` sharp-L, `0x40` left, `0x80` slight-L.

Because Android Auto often sends lane guidance 2–120 seconds *after* a maneuver begins, any change to `u.lanes` triggers a fresh cross-faded `q_guide()`.

---

## 4. Directional Merges

To keep `enum aa_sign` / `AA_SIGNS` binary-compatible with `src/dim.c`, `src/signs.c`, and `src/strip.c`, merge side is passed via `AA_EV_TURN`'s `b` field:
- Bit `0`: guiding (`1` / `0`)
- Bits `1..2`: `merge_side` (`0` unspecified, `1` left, `2` right)

Mapping in `map_dir()` (`src/hud.c`):
- Merge left (`0x8006` maneuver `27`, or `0x8004` maneuver `10` side `1`) → `rdir = 14`, `cdsp = 7` (slight left)
- Merge right (`0x8006` maneuver `28`, or `0x8004` maneuver `10` side `2`) → `rdir = 2`, `cdsp = 1` (slight right)
- Generic merge (`0x8006` maneuver `29`) → `rdir = 0`, `cdsp = 0` (**straight-up arrow** instead of hiding)

---

## 5. Reliable State Machine & Slot Reaping

- **`hud_switch_ms` (default `1800 ms`, range `1000–4000`):** Tightened from `3500 ms` so close city turns show arrows promptly while keeping >3 full `500 ms` `DIMManager` render-thread polls under 100% IHU 3.0 CPU load.
- **Fresh re-guide triggers:** Re-guides on `!q_active`, `sign`, `merge_side`, `exit_angle`, `road` name, `lanes`, or an upward distance jump `> +50 m` (pure 32-bit `parse_dist_m()` to avoid `__rt_udiv64` on Windows CE ARM32).
- **Self-heal & retry:** Retries failed `enter neutral` / `guide` / `switch` calls after `400 ms` (`HUD_RETRY_MS`) and performs a seamless background re-guide every `60 s` (`HUD_HEAL_MS`) on long unchanged turns in case a car popup interrupted HUD nav layout.
- **20-slot `TbTPicMng` leak prevention:** Tracks `q_reap_min` and deletes **all** superseded sequence IDs via `DimTbTDeleteRoutePicture` (`0x000F`) `1200 ms` after switching, plus any remaining slots on deactivation. Never calls `DeleteAllPicture` (`0x000E`).

---

## 6. Smart 20-Codepoint HUD Text Pipeline (`itemID 8`)

Volvo's windshield HUD reads only `itemID 8` (`NAME_BOTH`); `itemID 1/2/3` are DIM-only. When `hud_short_text = 1` (default), `format_hud_text()` applies 4 stages to `itemID 8` only (counting UTF-8 codepoints so French accents aren't double-counted):

1. **Compact distance:** `"1,7 km"` → `"1,7km"`, `"300 m"` → `"300m"`.
2. **Always strip noise:** Drop leading `"vers "` / `"toward(s) "` and truncate at `" / "`.
3. **Always shorten key prefixes:** `Autoroute ` → `A-`, `Sortie ` → `S` (no space before digits), `Exit ` → `Ex`, `Sainte-` → `Ste-`, `Saint-` → `St-`, `Saint ` → `St `.
4. **Budget guard (`> 20` codepoints only):** Drop redundant street-type prefixes (`Rue`, `Rue de la/du/des/de l'`, `Boulevard`/`Boul.`, `Avenue`/`Av.`, `Chemin`/`Ch.`, `Place`/`Pl.`).
5. **Highway split fallback (if still `> 20` codepoints):** Keep route/exit tokens (`S36`, `Ex36`, `A-70`, `QC-372`, etc. plus trailing cardinal `N`/`S`/`E`/`O`/`W`) over trailing municipal street names.

Examples:
- `"300 m"` + `"Rue Racine"` → `"300m Rue Racine"`
- `"1,3 km"` + `"Autoroute 70 E / Rue Saint-Hubert"` → `"1,3km A-70 E"`
- `"4,1 km"` + `"Rue Saint-Dominique"` → `"4,1km St-Dominique"`
- `"1,7 km"` + `"Sortie 36 QC-372 Boul. René-Lévesque"` → `"1,7km S36 QC-372"`

---

## 7. Sensus DIM Stock-Nav Card Control (`dim_tbt_mode`)

Because Android Auto already renders turn-by-turn cards on the live DIM map, `dim_tbt_mode` (**Advanced → Sensus DIM nav**) hides Sensus's redundant stock-nav TbT card while preserving the windshield HUD. Changes apply live via `dim_tbt != q_last_dim_tbt` in `hud_thread()`:

| Value | Label | `itemID 1/2/3` text | `itemID` type array | Effect |
|---:|---|---|---|---|
| `1` | `HUD only` *(default)* | Emptied | `IT_TYPE_HUD_ONLY` / `IT_TYPE_HUD_NEUTRAL` | Zeroes DIM items `1..6` while keeping HUD text (`itemID 8`, type `1`) and HUD pictographs (`itemID 9/10`, `0x2A`/`0x2C`). |
| `2` | `No text` | Emptied | `IT_TYPE_ARROW` / `IT_TYPE_NEUTRAL` | Empties DIM text (`NAME_NEXT`, `NAME_DIST`, `NAME_ROAD`) while leaving DIM item types unchanged. |
| `0` | `Show` | Populated (`Next:`, distance, road) | `IT_TYPE_ARROW` / `IT_TYPE_NEUTRAL` | Original behavior showing the stock Sensus DIM card alongside the HUD. |

In `DIMManager.exe`, `TbTPic_Check` validates `(routeSeqNo, crossNo)` in the read-table rather than requiring individual DIM `itemID`s, so zeroing `itemID 1..6` while keeping `itemID 8..10` passes the display gate cleanly.

---

## 8. USB Diagnostics (`dump_hud.txt`)

Normally, `src/log.c` treats USB sticks as read-only (except importing `settings.txt` and optional certificates). Placing an empty `AAProdigy\dump_hud.txt` file on a FAT32 USB stick triggers an opt-in diagnostic export containing:
- `hud_diag.txt` — current HUD state, slot numbers, verification values
- `funcdb_slots.txt` — read-only snapshot of FunctionDB slots `00..39` and registry info
- `dim_modules.txt` — loaded modules inside `DIMManager.exe`
- `view.log`, `shared-view*.log`, and recent `data-view-*.log` files
