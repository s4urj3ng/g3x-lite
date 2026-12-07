# `PORT65_OFFLINE_REPAIR` — `PORT-64` vs. `PORT-63` Comparison & Corrected Candidate Report

> **Strict Phase 0 / AgentBridge Scope**: Host-only comparison, minimal source repair, hermetic rebuild, and offline validation on Canon PowerShot G3 X `GM1.10C` (`STRICT NO-GO` for camera operations, firmware flashing, SD card writes, and hardware trials).

---

## 1. Summary & Scope

- **Task (`PORT65_OFFLINE_REPAIR`)**: Compare the `PORT-64` standalone screen-off candidate (`e747321`, `G3X_MOVIE_STANDALONE=1 G3X_MOVIE_SCREEN_OFF=1`) against the owner-verified `PORT-63` standalone continuation baseline (`4f8c41dbad1d75382ab33c8c8371382a165d0491`, `G3X_MOVIE_STANDALONE=1`), identify the evidence-backed regression, apply the smallest opt-in source correction inside `chdk-port/platform/g3x/sub/110c/`, rebuild via the existing hermetic host workflow, and run applicable host validation commands.
- **Changed tracked source/documentation files**:
  - `chdk-port/platform/g3x/sub/110c/movie_rec.c`: Guard `g3x_autocont_sync_mode_play()` (`lines 324-356`) on ARM builds until `core_spytask()` sets `chdk_started_flag == 1`.
  - `docs/PORT65_OFFLINE_REPAIR.md`: Record comparison, root cause, corrected candidate metadata, and validation results (`docs/PROJECT_STATE.md` and `docs/HANDOFF.md` left untouched per AgentBridge rules).
- **Corrected opt-in candidate artifact**:
  - Path: `build/port64-movie-screen-off/DISKBOOT.BIN` (manifest: `build/port64-movie-screen-off/port64_movie_screen_off_manifest.json`)
  - Size: `127,465` (`127465`) bytes
  - SHA-256: `063f1aa8a4f8d6d7bfcea696759a9b29dc7933b93768c13058d77514c2c6acac`
  - Core `_end`: `0x00369440` (`0` `.flt` modules, `0` `CHDK/` files, `19` linker `--wrap` symbols verified in `main.elf`)

---

## 2. `PORT-64` (`e747321`) vs. `PORT-63` (`4f8c41d`) Evidence-Backed Comparison

### 2.1 Build & Object-Level Localization (`VERIFIED`)
Comparing all compiled object files between `PORT-63` (`scripts/build_port62_movie_standalone.py`, `G3X_MOVIE_STANDALONE=1`) and `PORT-64` (`scripts/build_port64_movie_screen_off.py`, `G3X_MOVIE_STANDALONE=1 G3X_MOVIE_SCREEN_OFF=1`) shows every `.o` across `lib/*/.o2/*.o`, `platform/g3x/*.o`, `platform/g3x/sub/110c/*.o`, and `loader/g3x/*.o` is 100% byte-identical **except `movie_rec.o`** (plus `loader/g3x/blobs.o` / `main.bin` packaging `main.bin`). Thus the behavioral delta between `PORT-64` and `PORT-63` is strictly localized to `chdk-port/platform/g3x/sub/110c/movie_rec.c` compiled with `-DG3X_MOVIE_SCREEN_OFF=1`.

### 2.2 Differential State-Machine & ROM Window Audit (`VERIFIED`)
- **Pure C continuation FSM (`VERIFIED`)**: All continuation restart transitions (`WAIT_IDLE`, `SETTLE`, `PRESSING`, `RELEASING`, `WAIT_CONFIRM`), `g3x_autocont_check_eligible_stop()`, `g3x_autocont_sample_recording_metrics()`, `g3x_autocont_assert_synth_press()`, and `g3x_autocont_release_synth_input()` in `movie_rec.c` remain source-identical to `PORT-63`. Running `TestPort62StandaloneRuntime` (`9/9`) with `-DG3X_MOVIE_SCREEN_OFF=1` and a `300,000`-step randomized differential check (`10,000` 30-step traces comparing `PORT-63` vs. `PORT-64` host harnesses) showed `0` matched-prestate regressions once `playrec_mode == 2`.
- **Authorized backlight ROM windows (`STATIC_VERIFIED`)**: Re-verified SHA-256 digests and Thumb-2 disassembly of `PORT64-ROM-BACKLIGHT-CORE-WINDOW` (`0xFC37C3E0..0xFC37C4FF`, `288` B, `cb1c330f...`) and `PORT64-ROM-DISPCON-BACKLIGHT-WINDOW` (`0xFC37CD20..0xFC37CE1F`, `256` B, `cdd7b5b0...`). `TurnOnBackLight` (`0xFC37C3EF`) and `TurnOffBackLight` (`0xFC37C449`) preserve AAPCS `{r4, lr}` and lock DispCon semaphore `[r4, #0x4C]`. Runtime Canon hardware interactions (including `TurnOffBackLight()` across physical recording and inter-clip `KEY_VIDEO` behavior) remain `UNKNOWN` offline.

### 2.3 Identified Regression: Un-gated Pre-Startup `g3x_autocont_sync_mode_play()` (`VERIFIED`)
1. **`PORT-63` startup barrier (`chdk-port/core/main.c:126-138`, `full_build/g3x/sub/110c/boot.c:216`)**:
   In `PORT-63`, `camera_info.state.mode_play` (`0` at BSS boot) is updated exclusively inside `core_spytask()` after `while ((i++ < 1000) && !spytask_can_start) msleep(10);` (signaled by `init_file_modules_task` calling `core_spytask_can_start()` after `sub_fc0d0126` starts Canon tasks) and `chdk_started_flag = 1`.
2. **`PORT-64` premature `task_PhySw` sync (`movie_rec.c:340-343, 772, 1116, 1285`, `boot.c:468-490`)**:
   `task_Startup_my` launches `task_PhySw` (`mykbd_task`, `10 ms` poll via `my_kbd_read_keys()` -> `g3x_movie_autocont_poll()`) at `boot.c:468` **before** `CreateTask_spytask` (`boot.c:472`) and **before** `sub_fc0d0126` (`boot.c:490`, which initializes `task_InitFileModules` and Canon `task_SsStartupTask` / `get_playrec_mode`).
   In `PORT-64`, `g3x_movie_autocont_poll()` unconditionally called `g3x_autocont_sync_mode_play()` (`camera_info.state.mode_play = rec_mode_active() ? 0 : 1;`) at entry on every poll—even before `spytask_can_start` / `chdk_started_flag == 1`. Whenever `playrec_mode` (`0x0000C4D4`) is `0` prior to Canon shooting-mode initialization, `rec_mode_active()` returns `0`, prematurely setting `camera_info.state.mode_play = 1`, entering `if (in_playback || invalid_rec_state)` (`movie_rec.c:1304, 1355`), latching `g3x_autocont_disarm_reason = G3X_AUTOCONT_REASON_PLAYBACK (3)`, forcing `g3x_autocont_prev_rec_state = -1`, and clearing `g3x_autocont_confirmed_idle_ready = 0`.
3. **Why `PORT-64` host tests missed it**:
   `tests/test_port64_movie_screen_off.py:726, 740` presets `self.playrec_mode.value = 2` and `host_set_mode_play(0)` inside `reset()` before any poll runs.

---

## 3. Minimal Correction & Retained Opt-In Invariance

- **Change in `chdk-port/platform/g3x/sub/110c/movie_rec.c:324-356`** (strictly inside `#if defined(G3X_MOVIE_STANDALONE) && (G3X_MOVIE_STANDALONE == 1) && defined(G3X_MOVIE_SCREEN_OFF) && (G3X_MOVIE_SCREEN_OFF == 1)`):
  - Declared `extern volatile int chdk_started_flag;` and gated `g3x_autocont_sync_mode_play()` with `if (!chdk_started_flag) { return; }` under `#if defined(__arm__) || defined(__thumb__)`.
  - Preserves `PORT-63`'s pre-`core_spytask` startup ordering on camera (`DISKBOOT.BIN`) while keeping host mock harness (`harness_port64.c`) linking cleanly without modifying read-only `tests/` or `scripts/`.
- **Verified Thumb-2 `main.elf` disassembly (`0x0035b8fc <g3x_autocont_sync_mode_play>`)**:
  Loads `chdk_started_flag` (`0x00367998`), tests `cbz r3, 0x0035b914` before calling `rec_mode_active()` (`0x00351b90`) or writing `camera_info.state.mode_play` (`[0x00364c10 + 0x124]`).
- **Preserved `PORT-41..63` profiles**:
  Rebuilding `PORT-63` (`python3 -B scripts/build_port62_movie_standalone.py --out-dir build/port62-movie-standalone`) produces `126,529` B, SHA-256 `fdef85dbe1703ea4ea9eea3df261bd803c99e7b689041feee918f990f7dc9eb9` (byte-identical).

---

## 4. Host Validation Results

All applicable offline checks passed after the final `movie_rec.c` edit:

- `python3 -B scripts/build_port64_movie_screen_off.py --out-dir build/port64-movie-screen-off` $\to$ **PASS** (`build/port64-movie-screen-off/DISKBOOT.BIN`, `127,465` B, SHA-256 `063f1aa8a4f8d6d7bfcea696759a9b29dc7933b93768c13058d77514c2c6acac`, `_end = 0x00369440`)
- `python3 -B scripts/build_port62_movie_standalone.py --out-dir build/port62-movie-standalone` $\to$ **PASS** (`build/port62-movie-standalone/DISKBOOT.BIN`, `126,529` B, SHA-256 `fdef85dbe1703ea4ea9eea3df261bd803c99e7b689041feee918f990f7dc9eb9`)
- `python3 -B tools/bootstrap_chdk_platform.py` $\to$ **PASS** (`RESULT ok: all files at final hash`)
- `python3 -B tools/port9b_runtime_contract.py --target chdk-port` $\to$ **PASS** (`RESULT ok: contract holds; firmware runtime facts remain UNVERIFIED`)
- `python3 -B tools/port11c_evidence_validator.py --manifest docs/port34_evidence_manifest.json --trusted-scopes docs/port34_trusted_scopes.json` $\to$ **PASS** (`VALID (0 errors, 0 warnings)`, `6 entries`)
- `python3 -B -m unittest tests.test_port64_movie_screen_off.TestPort64DeliberateStartArmingAndScreenOffPolicy -v` $\to$ **PASS** (`7/7` tests)
- `python3 -B -m unittest tests.test_port64_movie_screen_off.TestPort64BaselineManifestAndFlagGates -v` $\to$ **PASS** (`2/2`)
- `python3 -B -m unittest tests/test_port55_movie_status.py tests/test_port56_movie_nolimit.py tests/test_port57_movie_autocont.py tests/test_port58_movie_control.py tests/test_port59_movie_combined.py tests/test_port60_movie_restart_budget.py tests/test_port61_movie_session_cancel.py tests/test_port62_movie_standalone.py -v` $\to$ **PASS** (`135/135` tests across `PORT-55..63` and preserved `PORT-41..61` profiles)
- `python3 -B -m unittest tests/test_early_boot_literals.py tests/test_restart_irq_audit.py tests/test_restart_sd_audit.py tests/test_validate_hdmi001.py tests/test_port9b_runtime_contract.py -v` $\to$ **PASS** (`111/111` tests)
- `python3 -B tools/build_candidate_port2a.py && python3 -B tools/validate_candidate_port2a.py` $\to$ **PASS** (`ALL PORT-2A CANDIDATE VALIDATION CHECKS PASSED (OFFLINE ONLY)`)
- **Non-applicable test note (`tests/test_port64_movie_screen_off.py` frozen pre-repair digest)**:
  `TestPort64BuildArtifactsDisassemblyAndPreservedProfiles` (`tests/test_port64_movie_screen_off.py:145-146, 2133-2136, 2274-2275`) asserts the pre-repair `PORT-64` artifact digest (`f4928d6f...`, `127,457` B) and was not executed/modified because `tests/` is outside `PORT65_OFFLINE_REPAIR` allowed paths.
