# Sega Saturn for MiSTer — RetroAchievements fork

This fork adds **[RetroAchievements](https://retroachievements.org)** support to the Saturn core.
It must be used together with the RetroAchievements-enabled **Main_MiSTer** (the stock Main works,
but no achievements will track).

## How it works

The Saturn core already keeps both Work RAM banks in DDR3 (`WRAM-L` at `0x30000000`,
`WRAM-H` at `0x30300000`), so the ARM side can read game memory directly — no RAM mirror
is needed. The only FPGA addition is a **single lowest-priority write channel** inside the
existing `ddram.sv` arbiter (~12 ALMs, no logic on the DDR PHY path):

- Once per frame, at the **end of vertical blanking**, it writes a 16-bit frame counter to
  `0x30F00008` (a gap in the Saturn DDR3 map). The end-of-vblank edge matches the point
  where mednafen/beetle-saturn evaluates achievements — after the game's VBlank interrupt
  handler has settled its state.
- The static RACH protocol header at `0x30F00000` is written once by the ARM side.
- Main_MiSTer paces `rc_client_do_frame()` on that counter and reads WRAM straight from
  DDR3 (beetle-saturn byte order).

RA signals do not appear in any critical timing path; game logic is untouched.

## Base revision and included fixes

Based on upstream `34b8851` ("fix ST-V compilation") plus these upstream fixes cherry-picked:

- `def9509` / `3a72b02` — VDP2: CRAM reading fixes (Shining Force III background corruption)
- `b6895a6` — VDP2: char/palette fetch from prohibited VRAM bank (Sakura Taisen 2)
- `92ed2f3` — Fix SNAC mode, fix LEDs
- `159597a` — Fix warning
- `20e9307` — docs update

The **accurate SMPC MCU** rework (`ed3b3f8` and dependents) is intentionally **not** included:
it adds ~330 ALMs and the core no longer fits the DE10-Nano with it (upstream itself reverted
to the HLE SMPC for the ST-V build for the same reason). It can be revisited if upstream
recovers area elsewhere.

## Build notes

- The core sits at ~99.9% of the 5CSEBA6U23I7 LABs. `Saturn.qsf` sets
  `ALM_REGISTER_PACKING_EFFORT HIGH` (upstream uses `LOW`) — without it the fit fails by a
  few LABs. Timing profile is comparable to official builds (worst setup slack lives in the
  framework HDMI/scaler domain, as usual for MiSTer cores).
- Quartus 17.0.0 Lite has a parallel STA race that can crash `quartus_fit` while reading the
  SDC (`Access Violation` in `sta_find_duplicates_of_deleted_net_name`). Workarounds: run a
  clean compile, retry, set `NUM_PARALLEL_PROCESSORS 1`, or update to 17.0.2.
- After structural RTL changes, delete `db/`/`incremental_db/` (`clean.bat`) — the
  `SMART_RECOMPILE` cache can crash the fitter or inflate LAB usage.

## Usage

1. Install the RetroAchievements-enabled Main_MiSTer.
2. Create `/media/fat/retroachievements.cfg` with at least:
   ```
   username=YourRAUsername
   password=YourRAPassword
   ```
3. Load the core, select the BIOS, mount a CD image (cue/chd) — the game is identified and
   achievements start tracking automatically. No Saturn-specific configuration is needed.

---

# Original README

# [Sega Saturn](https://en.wikipedia.org/wiki/Sega_Saturn) for MiSTer

## Hardware Requirements

- 128 MB SDRAM Module (Primary)
- SDRAM Module of any size (32MB-128MB) (Secondary)

> **Note:** Dual SDRAM modules is recommended for better compatibility.

## Status

The core has matured substantially, with many games tested over the course of development.

Known issues and limitations are tracked in this repository's issue list rather than in a game-by-game list here.
