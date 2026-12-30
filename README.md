# Android Auto+ (IHU 3.0 & Zero-DLL HUD Fork)

> [!NOTE]
> This is an **IHU 3.0 optimization and zero-DLL Head-Up Display fork** of [aaayd/SensusAndroidAutoPlus](https://github.com/aaayd/SensusAndroidAutoPlus) (based on `v3.8.0`, GPL 3.0). Parts of this code and documentation were developed with AI assistance.

Android Auto on the full screen of Volvo Sensus head units by cable or Wi-Fi, with live DIM driver-display map, music, spoken directions, **IHU 3.0 performance/latency optimizations**, and **live turn-by-turn navigation arrows + lane guidance on the windshield Head-Up Display (HUD)** without DLL injection.

It is an app of its own and changes nothing in the car's firmware.

> [!CAUTION]
> **Installing unofficial software can permanently damage your car's head unit.** This software is provided as is, with no warranty. You use it entirely at your own risk, and the authors accept no responsibility for any damage.
>
> Apps have full access to the head unit. Only install apps from people you trust.

> [!IMPORTANT]
> **This project is not affiliated with Volvo or Google in any way**, and **no Volvo VBF files or firmware are included or will be provided.** "Android Auto" is a trademark of Google.

## Tested Hardware

- **Car platform:** Volvo SPA **IHU 3.0** (`Sensus 4.2.13`)
- **Displays:** 12.3" DIM cluster + Standard Windshield HUD (`GetHeadUpDisplay = 2`)
- **Package format:** Standard VBF (`python build.py car <XX>`, **without** `AAProdigyService.exe`)

> For upstream setup, certificate, and IHU 3.2 details, see [docs/DETAILS.md](docs/DETAILS.md). For deep technical notes on the IHU 3.0 HUD implementation, see [docs/IHU30-HUD.md](docs/IHU30-HUD.md).

## What's New in This Fork

### 1. Zero-DLL Head-Up Display (`Queue` / `Q-Test`)
Instead of injecting a DLL into `DIMManager.exe`, this fork drives the HUD over `DIMManager`'s FunctionDB RPC queue using **read-only dynamic slot discovery** — essential on IHU 3.0 where `DIMManager.exe` sits on **slot 13 (`ebid 0x0d`)** instead of slot 14:

- **Dynamic slot discovery & verification:** Passively scans `UI_FUNCDB_QUEUE_FUNCTION_00..39`, reads `UICommonLib.dll`'s shared-memory server registry, and verifies the slot with read-only 0-arg getters (`Get_HUDStatus`, `Get_DIMScreenSize`, `IsDIMConnected`) before sending any TbT frame.
- **Safety rules:** Never writes to a hardcoded slot, never resets `OFF_SYNC` while `syncWord == 2` (`DoAction` active), and releases pending queue state in the crash handler (`hud_crash_release()`).
- **HUD lane guidance (`hud_lanes`, default `0`):** Maps Android Auto's lane recommendations into `TbTPic_LaneInfo` (white available arrows + cyan recommended arrows), updating smoothly mid-approach. Defaulted off because IHU 3.0's `GetHeadUpDisplay = 2` (`DIMTbT_LHUD.symb`) has no native HUD lane bar (lanes render on the DIM only); kept available for newer V43X HUD units.
- **Directional merges:** Separates `MERGE_LEFT` (slight left) and `MERGE_RIGHT` (slight right) from unspecified merges (straight-up arrow instead of hiding the arrow).
- **Smart 20-character HUD text (`hud_short_text`):** Volvo's HUD ECU reads only a single narrow text field (`itemID 8`). The formatter strips noise (`vers `, ` / ...`), compacts distance (`1,7km`), abbreviates prefixes (`Autoroute ` → `A-`, `Sortie ` → `S`, `Saint-` → `St-`), drops redundant street-type prefixes (`Rue`/`Boul.`/`Av.`) only when over 20 UTF-8 codepoints, and prefers exit/route tokens (`S36`, `A-70`, `QC-372`) over long trailing street names.
- **Reliable rendering & cleanup:** Tightened switch delay (`hud_switch_ms`, default `1800 ms`), fresh re-guide on any maneuver change (direction, merge side, exit angle, road name, lanes, or upward distance jump `> +50 m`), seamless 60 s background self-heal, retry on failed queue calls, and full reaping of superseded `TbTPicMng` slots.
- **Parked `Q-Test` mode:** Cycles Right/Left arrows with sample lanes without a phone connected (never persists across boots).

### 2. IHU 3.0 Video, Touch & DIM Optimizations
- **1080p on IHU 3.0 video plane** with automatic fallback to 720p if the decoder fails or is interrupted.
- **Latency modes (`latency_mode`):**
  - `Standard` (0): upstream behavior (80 ms drag-release hold, max 3 queued frames)
  - `Low lag` (1): deferred frame ACK on `graph30`, 25 ms single-finger drag-release hold
  - `Ultra` (2): immediate drag release (0 ms), skips renderer queue backlog, yields DIM decode briefly during active touches, lowers minimum wireless `unacked` frames
- **Fast DIM decode (`dim_skip_deblock`):** Skips FFmpeg's H.264 deblocking loop filter on IHU 3.0 live DIM map to reduce CPU load (faster, slightly softer).
- **Reduced UI overhead:** 10 ms touch tick with skipped redundant Qt redraws when using the hardware video plane.
- **Scrollable Advanced page** exposing `Latency mode`, `Fast DIM decode`, `DIM theme`, `Live map DPI`, `Hide AA clock`, `Wi-Fi AAC audio`, `Phone bars`, `HUD lane guidance`, `Compact HUD text`, `Sensus DIM media`, and `Sensus DIM nav`.

### 3. Native Sensus DIM Media & Turn-by-Turn Card Suppression
- Suppresses Sensus's native `QVICIFBuiltInDIM::RequestSetNowPlayingInfo` popup while Live Map is active (`dim_media_banner = 0` by default) so album/song popups no longer block the live AA map on the DIM.
- Hides Sensus's redundant stock-nav DIM turn-by-turn card by default (`dim_tbt_mode = 1`, **HUD only**) while keeping HUD text (`itemID 8`) and HUD pictographs (`itemID 9/10`, `0x2A`/`0x2C`), taking effect live.
- Also skips unused `lanes*.bmp` rendering on IHU 3.0, saving extra CPU.
- **Car setting tip:** Make sure Sensus's own **Settings → My Car → Displays → Driver Display Information** is set to **Show Map**.

## Settings Reference

New settings added in this fork (all configurable via `settings.txt` and, except `hud_switch_ms`, on the **Driver Display** / **Advanced** pages):

| Setting | Default | Range | Description |
|---|---:|---|---|
| `hud_guidance` | `0` | `0`, `1`, `2` | `0` Off, `1` Q-Test (parked test, never saved), `2` Queue (live HUD) |
| `hud_lanes` | `0` | `0`–`1` | Show lane guidance arrows under the HUD turn arrow (off by default: IHU 3.0 `GetHeadUpDisplay = 2` has no HUD lane bar; kept for V43X HUD units) |
| `hud_short_text` | `1` | `0`–`1` | Smart 20-codepoint shortening for `itemID 8` on the HUD |
| `hud_switch_ms` | `1800` | `1000`–`4000` | Wait time (ms) after `q_guide` before switching the HUD arrow (`settings.txt` only) |
| `dim_media_banner` | `0` | `0`–`1` | `0` suppress native Sensus media popup over Live Map; `1` allow |
| `dim_tbt_mode` | `1` | `0`–`2` | Sensus DIM stock-nav TbT card (applies live): `1` HUD only (clears DIM items `1`–`6`, keeps HUD `itemID 8` + `9`/`10`), `2` No text (empties DIM `itemID 1/2/3`), `0` Show |
| `latency_mode` | `1` | `0`–`2` | IHU 3.0 latency mode: `0` Standard, `1` Low lag, `2` Ultra |
| `dim_skip_deblock` | `0` | `0`–`1` | Skip FFmpeg H.264 deblocking filter on IHU 3.0 live DIM map |
| `map_theme` | `0` | `0`–`2` | DIM map theme: `0` Auto, `1` Light, `2` Dark |
| `live_map_dpi` | `140` | `80`–`240` | Live DIM map DPI (smaller shows more map) |

## How to Connect

You need a Sensus head unit that has the car's own Android Auto and an Android phone with Android Auto set up.

1. Install the app via [Homebrew](https://github.com/aaayd/SPAppstore) or a self-built VBF.
2. Turn off auto-launch of the car's own Android Auto. On an IHU 3.0 there is also [a build option that does without this](docs/DETAILS.md#beside-the-cars-own-android-auto).
3. **By cable:** plug the phone into the car's Android Auto USB port with a data cable and open Android Auto+.
4. **By Wi-Fi:** connect the car to the phone's hotspot, tap *Start head unit server* in Android Auto developer settings, and open Android Auto+.
5. To enable the HUD: open **Settings → Driver Display → Head-up display → Queue** (use **Q-Test** while parked to verify slot discovery, arrows, and lane bar first).

## Building It Yourself

Requires Python 3.9+ and `ziglang` (`pip install ziglang`).

```bash
# Build standard package folder (build/pkg)
python build.py package

# Build a standard VBF (replace XX with unused version letters higher than installed)
python build.py car XX

# Run host-side core tests
python tests/core_test.py
```

## Credits & Thank You

- **aaayd** — creator of [SensusAndroidAutoPlus](https://github.com/aaayd/SensusAndroidAutoPlus) (GPL 3.0), protocol core, live DIM map, and VBF tooling.
- **Elliot Nash (`elliotnash` / `sensus-oss`)** — for reverse-engineering Volvo's `DIMManager` FunctionDB RPC queue, `DimTbTCreatePicture`/`TbTArea`/`DimTbTDeleteRoutePicture` message layouts, `TbTPic_LaneInfo` bitmask, and per-surface `ambRoadNum` / `itemID 8` split in [sensus-hud-research](https://github.com/elliotnash/sensus-hud-research) (MIT) and [SensusAndroidAutoPlus `feat/hud`](https://github.com/elliotnash/SensusAndroidAutoPlus/tree/feat/hud) (GPL 3.0).
- **Joker** — for the IHU 3.0 and 3.1 implementation and bringing maps to the driver display (DIM).
- [OpenAuto Prodigy](https://github.com/mrmees/openauto-prodigy) and [open-android-auto](https://github.com/mrmees/open-android-auto) by mrmees
- [aasdk](https://github.com/opencardev/aasdk) and [openauto](https://github.com/opencardev/openauto) by opencardev, including the head unit certificate
- [OpenIHU](https://github.com/x119/OpenIHU) by X119 and [sensus-sdk](https://github.com/sls13n/sensus-sdk) by sls13n
- [FFmpeg](https://ffmpeg.org) by its developers
- [BearSSL](https://bearssl.org) by Thomas Pornin, and Google's [Material Symbols](https://github.com/google/material-design-icons)

Everything in full, with licenses: [THIRD-PARTY.md](THIRD-PARTY.md). Android Auto+ and this fork are licensed under the [GPL 3.0](LICENSE).
