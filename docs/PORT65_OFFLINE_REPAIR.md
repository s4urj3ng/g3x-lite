# `PORT65_OFFLINE_REPAIR` — `PORT-64` vs. `PORT-63` Comparison & Corrected Candidate Report

> **Strict Phase 0 / AgentBridge Scope**: Host-only comparison, minimal opt-in source/build repair, hermetic rebuild, and offline validation on Canon PowerShot G3 X `GM1.10C` (`STRICT NO-GO` for camera operations, firmware flashing, SD card writes, and hardware trials).

---

## 1. Summary & Scope

- **Task (`PORT65_OFFLINE_REPAIR`)**: Compare the `PORT-64` standalone screen-off candidate (`e747321`, `G3X_MOVIE_STANDALONE=1 G3X_MOVIE_SCREEN_OFF=1`) against the owner-verified `PORT-63` standalone continuation baseline (`4f8c41dbad1d75382ab33c8c8371382a165d0491`, `G3X_MOVIE_STANDALONE=1`), identify the evidence-backed regression, apply the smallest opt-in source/build correction inside `chdk-port/platform/g3x/sub/110c/`, rebuild via the existing hermetic host workflow, and run applicable host validation commands.
- **Changed tracked source/documentation files**:
  - `chdk-port/platform/g3x/sub/110c/movie_rec.c`: Gate `g3x_autocont_sync_mode_play()` (`lines 327-362`) behind opt-in `G3X_MOVIE_CONTINUATION_REPAIR=1` (with `lines 2-32` prerequisite/incompatibility preprocessor guards) so ARM builds wait until `core_spytask()` sets `chdk_started_flag == 1`.
  - `chdk-port/platform/g3x/sub/110c/makefile.inc`: Add opt-in `ifeq ($(G3X_MOVIE_CONTINUATION_REPAIR),1)` prerequisite/incompatibility checks (`lines 17-84`) and pass `-DG3X_MOVIE_CONTINUATION_REPAIR=1` via `ARCHFLAGS` (which survives `chdk-port/arm_rules.inc:33` and reaches `chdk-port/build_rules.inc:6`).
  - `docs/PORT65_OFFLINE_REPAIR.md`: Record comparison, root cause, corrected opt-in candidate metadata, and validation results (`docs/PROJECT_STATE.md` and `docs/HANDOFF.md` left untouched per AgentBridge rules).
- **Corrected opt-in candidate artifact (`G3X_MOVIE_CONTINUATION_REPAIR=1`)**:
  - Build command: `G3X_MOVIE_CONTINUATION_REPAIR=1 python3 -B scripts/build_port64_movie_screen_off.py --out-dir build/port65-continuation-repair`
  - Path: `build/port65-continuation-repair/DISKBOOT.BIN` (manifest: `build/port65-continuation-repair/port64_movie_screen_off_manifest.json`)
  - Size: `127,465` (`127465`) bytes
  - SHA-256: `063f1aa8a4f8d6d7bfcea696759a9b29dc7933b93768c13058d77514c2c6acac`
  - Core `_end`: `0x00369440` (`0` `.flt` modules, `0` `CHDK/` files)
- **Preserved `PORT-64` & `PORT-63` baseline artifacts**:
  - `PORT-64` (`build/port64-movie-screen-off/DISKBOOT.BIN`): `127,457` B, SHA-256 `f4928d6f6a3f76a3f1ba51b18b18a82a3e9ab94d832a5ada1f5fd9a779b09963`, `_end = 0x00369440` (byte-identical)
  - `PORT-63` (`build/port62-movie-standalone/DISKBOOT.BIN`): `126,529` B, SHA-256 `fdef85dbe1703ea4ea9eea3df261bd803c99e7b689041feee918f990f7dc9eb9`, `_end = 0x00369070` (byte-identical)

---

## 2. `PORT-64` (`e747321`) vs. `PORT-63` (`4f8c41d`) Evidence-Backed Comparison

### 2.1 Build & Object-Level Localization (`VERIFIED`)
Comparing all compiled `.o` objects across `lib/*/.o2/*.o`, `platform/g3x/*.o`, `platform/g3x/sub/110c/*.o`, and `loader/g3x/*.o` between `PORT-63` (`scripts/build_port62_movie_standalone.py`, `G3X_MOVIE_STANDALONE=1`) and `PORT-64` (`scripts/build_port64_movie_screen_off.py`, `G3X_MOVIE_STANDALONE=1 G3X_MOVIE_SCREEN_OFF=1`) shows every CHDK object file is 100% byte-identical **except `platform/g3x/sub/110c/movie_rec.o`** (plus `loader/g3x/blobs.o` packaging `main.bin` and host `tools/*.o`). Likewise, comparing `PORT-64` against `PORT-65` (`G3X_MOVIE_CONTINUATION_REPAIR=1`) shows only `platform/g3x/sub/110c/movie_rec.o` (and `loader/g3x/blobs.o` / host `tools/*.o`) differs.

### 2.2 Differential State-Machine & ROM Window Audit (`VERIFIED`)
- **Pure C continuation FSM (`VERIFIED`)**: All continuation restart transitions (`WAIT_IDLE`, `SETTLE`, `PRESSING`, `RELEASING`, `WAIT_CONFIRM`), `g3x_autocont_check_eligible_stop()`, `g3x_autocont_sample_recording_metrics()`, `g3x_autocont_assert_synth_press()`, and `g3x_autocont_release_synth_input()` in `movie_rec.c` remain source-identical to `PORT-63`.
- **Authorized backlight ROM windows (`STATIC_VERIFIED`)**: `PORT64-ROM-BACKLIGHT-CORE-WINDOW` (`0xFC37C3E0..0xFC37C4FF`, `288` B, `cb1c330f...`) and `PORT64-ROM-DISPCON-BACKLIGHT-WINDOW` (`0xFC37CD20..0xFC37CE1F`, `256` B, `cdd7b5b0...`) remain validated under `docs/port34_evidence_manifest.json`. Runtime Canon hardware interactions (including `TurnOffBackLight()` across physical recording and inter-clip `KEY_VIDEO` behavior) remain `UNKNOWN` offline.

### 2.3 Identified Regression: Un-gated Pre-Startup `g3x_autocont_sync_mode_play()` (`VERIFIED`)
1. **`PORT-63` startup barrier (`chdk-port/core/main.c:134-156`, `scripts/build_port43_dbuf.py:2724-2742`, `full_build/g3x/sub/110c/boot.c:216`)**:
   In `PORT-63`, `camera_info.state.mode_play` (`0` at BSS boot) is updated exclusively inside `core_spytask()` after `while ((i++ < 1000) && !spytask_can_start) msleep(10);` (signaled by `init_file_modules_task` calling `core_spytask_can_start()` after `sub_fc0d0126` starts Canon tasks) and `chdk_started_flag = 1`.
2. **`PORT-64` premature `task_PhySw` sync (`movie_rec.c:356, 784, 1128, 1297`, `boot.c:468-490`)**:
   `task_Startup_my` launches `task_PhySw` (`mykbd_task`, `10 ms` poll via `my_kbd_read_keys()` -> `g3x_movie_autocont_poll()`) at `boot.c:468` **before** `CreateTask_spytask` (`boot.c:472`) and **before** `sub_fc0d0126` (`boot.c:490`, which initializes `task_InitFileModules` and Canon `task_SsStartupTask` / `get_playrec_mode`).
   In `PORT-64`, `g3x_movie_autocont_poll()` unconditionally called `g3x_autocont_sync_mode_play()` (`camera_info.state.mode_play = rec_mode_active() ? 0 : 1;`) at entry on every poll—even before `spytask_can_start` / `chdk_started_flag == 1`. Whenever `playrec_mode` (`0x0000C4D4`) is `0` prior to Canon shooting-mode initialization, `rec_mode_active()` returns `0`, prematurely setting `camera_info.state.mode_play = 1`, entering `if (in_playback || invalid_rec_state)` (`movie_rec.c:1316, 1367`), latching `g3x_autocont_disarm_reason = G3X_AUTOCONT_REASON_PLAYBACK (3)`, forcing `g3x_autocont_prev_rec_state = -1`, and clearing `g3x_autocont_confirmed_idle_ready = 0`.
3. **Why `PORT-64` host tests missed it**:
   `tests/test_port64_movie_screen_off.py:726, 740` presets `self.playrec_mode.value = 2` and `host_set_mode_play(0)` inside `reset()` before any poll runs.

---

## 3. Minimal Opt-In Correction & Preserved Profile Invariance

- **Opt-in flag (`G3X_MOVIE_CONTINUATION_REPAIR=1`)**:
  - `chdk-port/platform/g3x/sub/110c/makefile.inc:17-84`: Requires `G3X_MOVIE_SCREEN_OFF=1` and all `G3X_MOVIE_STANDALONE=1` prerequisites, rejects `G3X_MOVIE_AUTOCONT_UI=1`, GUI/menu flags, `G3X_CONF_SAVE=1`, and `FULL_HOOKS=1`, and sets `ARCHFLAGS += -DG3X_MOVIE_CONTINUATION_REPAIR=1` only when `G3X_MOVIE_CONTINUATION_REPAIR=1`.
  - `chdk-port/platform/g3x/sub/110c/movie_rec.c:2-32, 327-362`: Enforces the same compile-time preprocessor guards and, under `#if defined(G3X_MOVIE_CONTINUATION_REPAIR) && (G3X_MOVIE_CONTINUATION_REPAIR == 1)` and `#if defined(__arm__) || defined(__thumb__)`, declares `extern volatile int chdk_started_flag;` and returns early from `g3x_autocont_sync_mode_play()` when `!chdk_started_flag`.
- **Verified Thumb-2 `main.elf` disassembly (`0x0035b8fc <g3x_autocont_sync_mode_play>`)**:
  Loads `chdk_started_flag` (`0x00367998`), tests `cbz r3, 0x0035b914` before calling `rec_mode_active()` (`0x00351b90`) or writing `camera_info.state.mode_play` (`[0x00364c10 + 0x124]`).
- **Preserved `PORT-41..64` profiles**:
  When `G3X_MOVIE_CONTINUATION_REPAIR` is unset, `PORT-64` (`build/port64-movie-screen-off/DISKBOOT.BIN`, `127,457` B, `f4928d6f...`), `PORT-63` (`build/port62-movie-standalone/DISKBOOT.BIN`, `126,529` B, `fdef85db...`), and all earlier `PORT-41..61` profiles remain 100% byte-identical.

---

## 4. Host Validation Results

All checks below passed after the final edits to `chdk-port/platform/g3x/sub/110c/movie_rec.c` and `chdk-port/platform/g3x/sub/110c/makefile.inc`:

- `python3 -B scripts/build_port64_movie_screen_off.py --out-dir build/port64-movie-screen-off` $\to$ **PASS** (`127,457` B, SHA-256 `f4928d6f6a3f76a3f1ba51b18b18a82a3e9ab94d832a5ada1f5fd9a779b09963`, `_end = 0x00369440`)
- `G3X_MOVIE_CONTINUATION_REPAIR=1 python3 -B scripts/build_port64_movie_screen_off.py --out-dir build/port65-continuation-repair` $\to$ **PASS** (`build/port65-continuation-repair/DISKBOOT.BIN`, `127,465` B, SHA-256 `063f1aa8a4f8d6d7bfcea696759a9b29dc7933b93768c13058d77514c2c6acac`, `_end = 0x00369440`)
- `PORT-65` disassembly, MovieRecorder read-only / `0x0000C274` store allowlist (`movie_rec.o` & `main.elf`), `0` modules / `0` `CHDK/` check, and `G3X_MOVIE_CONTINUATION_REPAIR=1` `cc -E` / `make -f makefile.inc` prerequisite & incompatibility checks $\to$ **PASS**
- `python3 -B -m unittest tests/test_port64_movie_screen_off.py -v` $\to$ **PASS** (`13/13` tests, `9.348s`)
- Host C state-machine `TestPort64DeliberateStartArmingAndScreenOffPolicy` compiled with `-DG3X_MOVIE_CONTINUATION_REPAIR=1` $\to$ **PASS** (`7/7` tests, `0.366s`)
- `python3 -B -m unittest tests/test_port55_movie_status.py tests/test_port56_movie_nolimit.py tests/test_port57_movie_autocont.py tests/test_port58_movie_control.py tests/test_port59_movie_combined.py tests/test_port60_movie_restart_budget.py tests/test_port61_movie_session_cancel.py tests/test_port62_movie_standalone.py -v` $\to$ **PASS** (`135/135` tests, `25.249s`)
- `python3 -B -m unittest tests/test_port24_breadcrumb_ladder.py tests/test_port50_menu.py tests/test_port51_restore2.py tests/test_port53_playback_menu.py -v` $\to$ **PASS** (`50/50` tests, `61.591s`)
- `python3 -B -m unittest tests/test_early_boot_literals.py tests/test_restart_irq_audit.py tests/test_restart_sd_audit.py tests/test_validate_hdmi001.py tests/test_port9b_runtime_contract.py -v` $\to$ **PASS** (`111/111` tests, `1.714s`)
- `python3 -B tools/bootstrap_chdk_platform.py && python3 -B tools/port9b_runtime_contract.py --target chdk-port && python3 -B tools/port11c_evidence_validator.py --manifest docs/port34_evidence_manifest.json --trusted-scopes docs/port34_trusted_scopes.json && python3 -B tools/build_candidate_port2a.py && python3 -B tools/validate_candidate_port2a.py` $\to$ **PASS**
