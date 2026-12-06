# Sega Saturn for MiSTer — RetroAchievements fork

This fork adds **[RetroAchievements](https://retroachievements.org)** support to the Saturn core.
It must be used together with the RetroAchievements-enabled **Main_MiSTer** (the stock Main works,
but no achievements will track).

## How it works

The Saturn core already keeps both Work RAM banks in DDR3 (`WRAM-L` at `0x30200000`,
`WRAM-H` at `0x30300000`; `0x30000000` is the BIOS ROM), so the ARM side can read game memory directly — no RAM mirror
is needed. The only FPGA addition is a **single lowest-priority write channel** inside the
existing `ddram.sv` arbiter (~12 ALMs, no logic on the DDR PHY path):

- Once per frame, at the **end of vertical blanking**, it writes one 64-bit word at
  `0x30F00008` (a gap in the Saturn DDR3 map): a 16-bit frame counter, the RA core version
  at `0x30F0000C` (`major << 8 | minor`, currently 2.0) and build flags at `0x30F0000E`
  (bit 0 = dual-SDRAM build, WRAM-H not in DDR3, so RA is disabled). Version and flags are
  constants in the same write, so they cost no extra logic. The end-of-vblank edge matches
  the point where mednafen/beetle-saturn evaluates achievements — after the game's VBlank
  interrupt handler has settled its state.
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
- `526332d` — Fix the reset polarity for the light gun (it was held in reset while the game ran)
- `28adf5c` — VDP1: set the MSB even for 8-bit pixel mode (Derby Analyst menu)
- `c02cd26` — VDP2: interlace flag and sprite shadow fixes; `LIGHT_SATURN` (TVMD mask without exclusive-monitor modes)
- `4de19ae` — VDP1: do not access VRAM for hidden pixels (Revolution X)
- `2dace57` — VDP2: fix display enable condition (Gokujou Parodius Da! Deluxe Pack, Macross)

The **accurate SMPC MCU** rework (`ed3b3f8` and dependents) is intentionally **not** included:
it adds ~330 ALMs and the core no longer fits the DE10-Nano with it.

## Build notes

- The core sits at ~99.9% of the 5CSEBA6U23I7 LABs. `Saturn.qsf` sets
  `ALM_REGISTER_PACKING_EFFORT HIGH` (upstream uses `LOW`) — without it the fit fails by TWO LABs. Timing profile is comparable to official builds 
- `Saturn.qsf` also sets `MISTER_DISABLE_ADAPTIVE=1`, as upstream does since `6964eff`: the HDMI
  scaler drops the adaptive polyphase filters, and the official Saturn core has no adaptive filters either.
  Without it, the 2.0 build failed to fit by 7 LABs (4198 of 4191).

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
