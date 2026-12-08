# `PORT-66`: Feasibility Report — No-CHDK Movie Continuation and LCD Backlight-Off (`GM1.10C`)

- **Target hardware / firmware**: Canon PowerShot G3 X, `GM1.10C` (public `1.1.0.0`, Platform ID `0x32A8` / `12968`, DIGIC 6 / DryOS R57) (`docs/FIRMWARE_ACQUISITION_PLAN.md:18-22`, `docs/PORT_READINESS.md:35`)
- **Task / scope**: `PORT66-FEASIBILITY-REPORT` — Phase 0 read-only offline feasibility assessment using permitted repository and documented evidence only (`0` new ROM reads, `0` firmware builds or modifications, `0` Ghidra/REA/MCP/hardware/SD operations) (`AGENTS.md:17-22, 38-44`; `docs/SAFETY.md:3-8`).
- **Explicit exclusion of `PORT-65`**: **`PORT-65` (`G3X_MOVIE_CONTINUATION_REPAIR=1` in `docs/PORT65_OFFLINE_REPAIR.md:9-13, 48-52`) is explicitly out of scope as a solution to this owner requirement**, because `PORT-65` is a patch inside CHDK's `G3X_MOVIE_STANDALONE=1` + `G3X_MOVIE_SCREEN_OFF=1` profile (`chdk-port/` + `full_build/g3x/`) that gates execution on CHDK's `core_spytask()` startup flag `chdk_started_flag`, CHDK's `CreateTask_my` / `mykbd_task` runtime, and CHDK's Option A boot restart.

---

## 1. Executive Summary & Feasibility Verdicts

Implementing automatic continuation across Canon movie segment limits and LCD backlight-off **without relying on CHDK source, runtime, or internal startup state** requires replacing CHDK's execution carrier (`boot()`, `CreateTask_my`, `core_spytask`, `mykbd_task`, `chdk_started_flag`) with a non-CHDK DryOS execution mechanism:

| Requested Behavior / Carrier | Feasibility Verdict (No CHDK) | Primary Technical Basis & Blocking Gap |
|---|---|---|
| **Carrier A: One-shot / synchronous Canon Basic (`task_Script`)** | **`NOT FEASIBLE`** | Canon Basic only triggers in Playback mode; holding `task_Script` retains semaphore `0x00015AC0` and freezes mode switching (`docs/VIDEO001A_EXECUTION_CONTEXT_MATRIX.md:62-74`). |
| **Carrier B: Canon Basic `"exec"` spawning an independent DryOS task (`CreateTask`)** | **`CONDITIONALLY FEASIBLE` (Unverified on hardware)** | Completely independent of CHDK source/runtime/startup state; `BOOT-001A` proved DRAM execution via `"exec"`, but `CreateTask` has never run on `GM1.10C` hardware and `PORT-31` left allocator/stack-alignment/tick unknowns (`docs/PORT31_CREATETASK_FINAL.md:35`). |
| **Carrier C: Non-CHDK `DISKBOOT.BIN` without DryOS restart (return to `StartDiskboot`)** | **`BLOCKED / UNPROVEN`** | Runs after stock heap init (`0xFC05B3CA`) and `0xFC0D9C9C` IRQ/MPU changes; `0x003489B4` collides with stock heap (`docs/CHDK_PORT2C_ARCHITECTURE_DECISION.md:48-55`); returning to `0xFC05BC7F` is unproven. |
| **Carrier D: Clean-room non-CHDK `DISKBOOT.BIN` with minimal DryOS restart** | **`CONDITIONALLY FEASIBLE` (High complexity / Unverified)** | Must re-implement ROM copy loops, heap shift, power-on bypass, and `SD1stInit` without CHDK code, and still inherits `PORT-3C` warm-restart IRQ/SD unknowns (`docs/PORT3C_RESTART_READINESS_MATRIX.md:18-46`). |
| **1. Automatic continuation across movie segment limits (No CHDK)** | **`PARTIALLY FEASIBLE / BLOCKED ON TRIGGER CONTRACT`** | Monitoring movie RAM (`0x0000C078..0x0000C2AF`), `playrec_mode` (`0x0000C4D4`), `GetKbdState` (`0xFC08EF67`), and patching `mr_max_frames` (`0x0000C274`) are feasible without CHDK. **However**, without CHDK's `mykbd_task` / `wrap_kbd_p1_f` hook, restarting the next segment lacks a verified, race-free non-CHDK trigger (`PostLogicalEventToUI`, `UIFS_StartMovieRecord_FW`, and `MovieRecorder_RequestSegmentSplit` have `UNKNOWN` runtime contracts; direct `physw_status[0]` writes race with stock `task_PhySw`). |
| **2. LCD backlight-off (No CHDK)** | **`CONDITIONALLY FEASIBLE` (Higher feasibility; key-suppression caveat)** | `TurnOffBackLight` (`0xFC37C449`) and `TurnOnBackLight` (`0xFC37C3EF`) are CHDK-independent `0`-arg ROM routines callable from any DryOS task context (`docs/PORT64_MOVIE_SCREEN_OFF.md:47-48`). Without hooking `task_PhySw`, manual `DISP.` presses still reach Canon UI (`levent 0x0D`), and Canon wake callers during recording remain `UNKNOWN`. |

---

## 2. Scope Exclusion: CHDK Dependencies and `PORT-65`

In the existing `PORT-62/63/64/65` standalone movie builds (`docs/PORT62_MOVIE_STANDALONE.md:48-55`, `docs/PORT64_MOVIE_SCREEN_OFF.md:45-51`, `docs/PORT65_OFFLINE_REPAIR.md:9-13, 35-52`), both behaviors depend directly on CHDK source, runtime, and internal startup state:
- **CHDK source & build overlay**: `chdk-port/core/{main.c,kbd_common.c,kbd_process.c,shooting.c}`, `chdk-port/platform/generic/wrappers.c`, `full_build/g3x/loader/main.c`, `full_build/g3x/sub/110c/boot.c`, and `full_build/g3x/kbd.c` (`docs/PORT62_MOVIE_STANDALONE.md:106-111`).
- **CHDK runtime & hooks**: Option A DryOS restart with shifted heap (`new_sa = &_end`), ATCM `hook_CreateTask` (`0xBFE14A3C`) patching `CreateTask` to `CreateTask_my`, replacement of `task_InitFileModules` (`0xFC0BD071`) and `task_PhySw` (`0xFC1283AD` $\to$ `mykbd_task`), `wrap_kbd_p1_f` key-state override in `physw_status[0]` (`0x00040DAC`), and `PORT-41/52` short-press power-on bypass (`full_build/g3x/sub/110c/boot.c:66-152, 398-490`; `full_build/g3x/kbd.c:116-172`).
- **CHDK internal startup state**: `spytask_can_start`, `chdk_started_flag` (`chdk-port/core/main.c:136, 156, 373`), and `camera_info.state.mode_play` (`docs/PORT65_OFFLINE_REPAIR.md:36-40`).
- **`PORT-65` out of scope**: `PORT-65` (`G3X_MOVIE_CONTINUATION_REPAIR=1`) specifically gates `g3x_autocont_sync_mode_play()` on `!chdk_started_flag` inside `chdk-port/platform/g3x/sub/110c/movie_rec.c:357-361` (`docs/PORT65_OFFLINE_REPAIR.md:11, 50-52`). It cannot satisfy a no-CHDK requirement and is excluded from the solution space.

---

## 3. Verified Facts (`VERIFIED` / `STATIC_VERIFIED` / `FINSIG` / `ROM_VERIFIED` / `HARDWARE_VERIFIED` / `OWNER_VERIFIED`)

### 3.1 Non-CHDK Execution Mechanisms, CPU/MPU, and Task Primitives
- **CPU/MPU & executable DRAM (`ROM_VERIFIED` & `HARDWARE_VERIFIED`)**: `GM1.10C` early boot (`0xFC00457A..0xFC004654`) configures Cortex-R4 MPU Region 0 (`0x00000000`, 4 GiB) and Region 1 (`0x40000000`, 1 GiB uncached) with `XN=0` (executable), and no post-boot routine sets `XN=1` on DRAM (`docs/PHASE4_NATIVE_RUNTIME_FEASIBILITY.md:16-17, 45-57`; `docs/BOOT001_NATIVE_ENTRY_VERIFICATION.md:113-119`).
- **Canon Basic `"exec"` native bridge (`HARDWARE_VERIFIED`)**: `System.Create()` registers `"exec"` (`0xFC557821` $\to$ `0xFC602448`), which branches via `blx r5` to a Thumb-2 DRAM payload buffer allocated by `AllocateMemory` after cache maintenance (`0xFC127A85` DCCSW clean + `0xFC127B2B` ICIALLU invalidate), proven on physical `GM1.10C` hardware in `BOOT-001A` (`docs/BOOT001_NATIVE_ENTRY_VERIFICATION.md:22-33`; `docs/BOOT001A_HARDWARE_RESULT.md:16-25, 68-99`), `BOOT-001B-DIAG` (`docs/BOOT001B_DIAG_HARDWARE_RESULT.md:16-31, 78-93`), `UI-001A` (`docs/PROJECT_STATE.md:448`), `UI-001B-0` (`docs/PROJECT_STATE.md:422`), and `UI-001B-1` (`docs/UI001B1_HARDWARE_RESULT.md:8, 22, 40-52`).
- **Canon Basic playback & semaphore constraint (`STATIC_VERIFIED` / `VERIFIED`)**: Canon Basic runs from Playback mode via `FUNC./SET`, holds interpreter semaphore `0x00015AC0` while `task_Script` is active (blocking Playback-to-Shooting mode transitions during synchronous loops), and Playback UI tasks terminate/suspend when leaving Playback (`docs/CANON_BASIC_ACTIVATION_INVESTIGATION.md:45-53`; `docs/VIDEO001A_EXECUTION_CONTEXT_MATRIX.md:20-21, 68-73`; `docs/PHASE4_NATIVE_RUNTIME_FEASIBILITY.md:165`).
- **`DISKBOOT.BIN` loader contract (`STATIC_VERIFIED`)**: `StartDiskboot` (`0xFC05BBEA`) loads `A/DISKBOOT.BIN` only from FAT12/FAT16/FAT32 (`BOOTDISK` at VBR `0x1E0` for FAT32, `0x40` for FAT12/16; `exFAT` unsupported), requires leading byte `0x00` + DancingBits Row 13 (`0xFC7C0F8C`), and branches via `sub_fc0d9c9c` (`bl` sets `lr = 0xFC05BC7F`) $\to$ `sub_fc0007c0` to `0x8001` after disabling interrupts (`blx 0xFC31BEFC`) and reprogramming MPU Region 7 (`docs/PORT19_DISKBOOT_ENCODING.md:14-21, 138-151, 271-320`; `docs/PROJECT_STATE.md:685`). `StartDiskboot` executes after stock DryOS heap init (`0xFC05B3CA`) sets the stock heap at `0x003489B4..0x00600014` (`docs/CHDK_PORT2C_ARCHITECTURE_DECISION.md:48-51`).
- **`CreateTask`, `SleepTask`, and `ExitTask` (`FINSIG` & `ROM_VERIFIED`)**:
  - `CreateTask` (`0xBFE14A3D`, ROM source `0xFCEF3488..0xFCEF34F9`, veneer `0xFC31BBC4`) forwards `r0` to `[TCB + 0x24]`, validates priority `1 <= r1 <= 32` (`[TCB + 0x8]`, `[TCB + 0x46]`, ready-queue enqueue verified), forwards `r2` as a byte count to watermark `0xBFE11E04` and allocator wrapper `0xBFE11E62` (loading pool `0x000403A4` and tail-calling `0xBFE1452E`), stores entry `r3` to `[TCB + 0xC]`, and stores `sp[0]` to `[TCB + 0x10]` (`reference/finsig_gm110c/stubs_entry.S:200`; `docs/PORT31_CREATETASK_FINAL.md:35, 82-120`).
  - `SleepTask` (`0xBFE14969`, veneer `0xFC31BF84`, ROM source `0xFCEF33A0..0xFCEF345F`) yields via timer dispatch (`reference/finsig_gm110c/stubs_entry.S:279`; `docs/PORT31_CREATETASK_FINAL.md:55-56`).
  - `ExitTask` (`0xBFE14C1F`) and `AllocateUncacheableMemory` (`0xFC144471`) are present in FINSIG (`reference/finsig_gm110c/stubs_entry.S:197, 209`; `docs/PHASE4_NATIVE_RUNTIME_FEASIBILITY.md:63`).

### 3.2 Movie Recording Limits, State Variables, and Controls
- **Per-recording reinitialization (`ROM_VERIFIED`)**: `MovieRecorder_CmdStartPipeline` (`0xFC09A956`) calls `MovieRecorder_SetupModeAndLimits` (`0xFC097D72`) at `0xFC09A97C` on every recording start, writing `mr_max_frames` to `*(uint32_t *)0x0000C274` (`0xFC098692`, from `#1799` s at `0xFC09853E` for FHD/HD or `#3599` s at `0xFC09859A` for VGA) and `mr_warn_sec` (`max_sec - 10`) to `*(uint32_t *)0x0000C0E4` (`0xFC09869C`) (`docs/VIDEO001_RECORDING_LIMITS.md:30, 38-55`; `docs/PORT56_MOVIE_TIMELIMIT.md:46-47, 109-110, 119`).
- **Movie state & stop-limit predicates (`ROM_VERIFIED`)**: Bounded ROM slices `PORT55-ROM-GET-ELAPSED-SECONDS-STATE-CHECK` (`0xFC09B416..0xFC09B436`) and `PORT57-ROM-CHECK-LIMITS-WINDOW` (`0xFC098B00..0xFC098DFF`, `docs/port34_evidence_manifest.json:121-134`) verify:
  - `mr_rec_state` (`0x0000C0C8`, `uint32_t`, `1` = active recording).
  - `mr_stop_reason` (`0x0000C0C0`, `uint32_t`): `2` = storage full (`0xFC098C3A..3C`), `3` = `4 GiB` size policy (`projected > segment_index * 0xFFFFFFFF`, `0xFC098C46..5C`), `4` = frame-count limit (`cur_frames >= max_frames`, unsigned `blo` at `0xFC098B22..28`).
  - Read-only telemetry fields: `mr_segment_index` (`0x0000C078`, `uint8_t`), `mr_fs_cluster_size` (`0x0000C0D4`, `uint32_t`), `mr_fs_reserve_size` (`0x0000C0D8`, `uint32_t`), `mr_cur_frames` (`0x0000C278`, `uint32_t`), `mr_avail_space_bytes` (`0x0000C290`, `uint64_t`), `mr_stream_bytes` (`0x0000C298`, `uint64_t`), `mr_projected_size` (`0x0000C2A0`, `uint64_t`), `mr_projected_base_off` (`0x0000C2A8`, `uint64_t`) (`docs/PORT57_MOVIE_AUTOCONT.md:48-58`).
- **Physical button & mode inputs (`FINSIG`, `ROM_VERIFIED`, `HARDWARE_VERIFIED`)**:
  - `GetKbdState` (`0xFC08EF67`) is a read-only leaf function reading 5 MMIO switch registers into `dest[0..2]` with zero locks or side effects (`docs/UI001_ROM_RESEARCH.md:30-69`; `reference/finsig_gm110c/stubs_entry.S:234`).
  - `UI-001B-1` hardware-observed active-low Port 0 masks matching ROM table `0xFC66C948` (`docs/UI001B1_HARDWARE_RESULT.md:42-51, 63-76, 88-92`), including `KEY_VIDEO` (`0x00000008`, bit 3, `levent 0x02` at `0xFC66C960`) and `KEY_DISPLAY` (`0x00001000`, bit 12, `levent 0x0D` at `0xFC66C9A0`) (`reference/finsig_gm110c/physw_bits.txt:6, 14`).
  - `playrec_mode` (`0x0000C4D4`) is identified by FINSIG (`reference/finsig_gm110c/stubs_entry.S:177`; `get_playrec_mode = 0xFC2D7297` in `reference/finsig_gm110c/funcs_by_name.csv:493`).
- **Stock `task_PhySw` cadence (`FINSIG` & `ROM_VERIFIED`)**: `task_PhySw` (`0xFC1283AD`) polls via `kbd_p1_f` (`0xFC12868D`) / `kbd_p1_f_cont` (`0xFC128695`) into `physw_status` (`0x00040DAC`) paced by `physw_sleep_delay` (`0x000082C4`) and dispatches events via `_kbd_p2_f` (`0xFC12811F`) (`reference/finsig_gm110c/stubs_entry.S:172-173, 303-304, 340`; `docs/port34_evidence_manifest.json:91-118`; `docs/PORT34_KBD_ADDRESSES.md:35-40`).
- **2026-11-26 CHDK baseline observation (`OWNER_VERIFIED`)**: On the CHDK-based `PORT-63` candidate (`fdef85db...`), standalone residence and movie-dial automatic continuation were verified by the owner, while stills-mode Movie-button start failed to arm continuation and exact split count / gap duration were not recorded (`docs/PORT64_MOVIE_SCREEN_OFF.md:14-19, 51`).

### 3.3 LCD Backlight Firmware Primitives
- **`TurnOnBackLight` & `TurnOffBackLight` (`FINSIG` & `ROM_VERIFIED`)**: `PORT64-ROM-BACKLIGHT-CORE-WINDOW` (`0xFC37C3E0..0xFC37C4FF`, 288 B) and `PORT64-ROM-DISPCON-BACKLIGHT-WINDOW` (`0xFC37CD20..0xFC37CE1F`, 256 B) in `docs/port34_evidence_manifest.json:136-164` verify (`docs/PORT64_MOVIE_SCREEN_OFF.md:46-48`):
  - `TurnOnBackLight` (`0xFC37C3EF`, body `0xFC37C3EE..0xFC37C447`) and `TurnOffBackLight` (`0xFC37C449`, body `0xFC37C448..0xFC37C48D`) take `0` arguments (`void`), acquire DispCon semaphore `[r4, #0x4C]` (`10000` ms timeout via `0xFC31BEC4`), check/toggle `[r4, #0x10]` (`1`/`0` idempotent backlight flag) while leaving `[r4, #0x14] == 1` (display active) intact, and release `[r4, #0x4C]` (`0xFC31BECC` / `0xFC31B8E8`). Both require DryOS task context.
  - `DispCon_TurnOffBackLight_FW` (`0xFC37CD27`) wraps `bl 0xfc37c448` (`0xFC37CD26..0xFC37CD2F`) (`docs/port34_evidence_manifest.json:163`; `reference/finsig_gm110c/funcs_by_name.csv:301, 304`).

---

## 4. Inferences (`INFERRED`)

- **Independent DryOS task survival across mode switches (`INFERRED`)**: Because DryOS schedules tasks preemptively by priority (`1..32`) and only `task_Script`/Playback UI tasks suspend on leaving Playback mode, an independent DryOS task spawned via `CreateTask` (`0xBFE14A3D`) with its own stack and pinned DRAM code/state is inferred to survive Playback-to-Shooting/Movie transitions once `extend.m` returns and frees semaphore `0x00015AC0` (`docs/PHASE4_NATIVE_RUNTIME_FEASIBILITY.md:164-168`; `docs/UI001C_ARCHITECTURE.md:28-57`).
- **`SleepTask` delay unit & `r0` string role (`INFERRED`)**: `SleepTask` (`0xFC31BF84` $\to$ `0xBFE14969`) delay arguments represent milliseconds (from `task_WdtReset` `SleepTask(2000)`), and `CreateTask` `r0` represents a C-string task name (from stock `"Startup"` call site `0xFC05B98E`) (`docs/PORT32_RESIDENT_CANDIDATE.md:24, 32`).
- **4 GiB vs. 29:59 mode applicability (`INFERRED`)**: With stock bitrates (`MovieRecorder_SetupModeAndLimits`), Full HD hits the `4 GiB` cap (Reason 3) in ~16m20s (`60p/50p`) or ~23m50s (`30p/25p/24p`), whereas HD `720p` (`~8 Mbps`) hits `29:59` (Reason 4) first (~1.93 GiB) and VGA (`~3 Mbps`) hits `59:59` first (~1.45 GiB); VBR variation can shift exact split times (`docs/VIDEO001_RECORDING_LIMITS.md:21-26, 89-101`; `docs/PORT56_MOVIE_TIMELIMIT.md:60-68`).
- **Non-CHDK polling & backlight control (`INFERRED`)**: A standalone non-CHDK DryOS task polling `0x0000C0C8`, `0x0000C4D4`, and `GetKbdState` (`0xFC08EF67`) can detect active recording (`mr_rec_state == 1`), optionally extend frame limits by writing `0xFFFFFFFFU` to `0x0000C274` (`docs/PORT56_MOVIE_TIMELIMIT.md:28-30, 82-91`), call `TurnOffBackLight()` (`0xFC37C449`) after start, periodically refresh against asynchronous wakes, and call `TurnOnBackLight()` (`0xFC37C3EF`) on exit (`docs/PORT64_MOVIE_SCREEN_OFF.md:49, 89-94`).
- **Stock `task_PhySw` contention (`INFERRED`)**: If `task_PhySw` (`0xFC1283AD`) is left stock (not hooked/replaced), writing `physw_status[0]` (`0x00040DAC`) from another task races with `task_PhySw` overwriting `physw_status` from hardware every `10 ms` (`docs/PORT34_KBD_ADDRESSES.md:35-40`), and pressing `KEY_DISPLAY` (`0x00001000`) leaks `levent 0x0D` to Canon UI (`docs/UI001B1_RISK_REGISTER.md:119`; `docs/PORT64_MOVIE_SCREEN_OFF.md:49`).
- **Non-CHDK `DISKBOOT.BIN` restart requirements (`INFERRED`)**: Any clean-room `DISKBOOT.BIN` that performs a DryOS soft restart without CHDK must still replicate early-boot copy loops, heap-base shift (`new_sa`) above its static footprint, `SD1stInit` gating, and power-on check handling (`docs/CHDK_PORT2C_ARCHITECTURE_DECISION.md:26-39`; `docs/PORT52_SHORTPRESS.md:19-25`).

---

## 5. Unknowns (`UNKNOWN`)

1. **Canon Basic `CreateTask` & `SleepTask` remaining runtime gaps (`UNKNOWN`)**:
   - Internal stack heap allocator `0xBFE1452E` (called by `0xBFE11E62` via pool `0x000403A4`), stack buffer / SP 8-byte alignment enforcement, `sp[0]` delivery from `[TCB + 0x10]` to the spawned entry point, `SleepTask` tick conversion (`0xFCEF3A60`), and pinned DRAM allocation survival after `extend.m` exits (`docs/PORT31_CREATETASK_FINAL.md:35`; `docs/PORT32_RESIDENT_CANDIDATE.md:26-32`; `docs/PROJECT_STATE.md:405`).
   - Zero `CreateTask` background tasks have been tested on physical `GM1.10C` hardware (`docs/PORT31_CREATETASK_FINAL.md:11`; `docs/PORT28_PORT27_OUTCOME.md:32-34`).
2. **Non-CHDK movie restart triggers (`UNKNOWN`)**:
   - **`PostLogicalEventToUI` (`0xFC35B93D` / `0xFC354494`)**: Absent from `reference/finsig_gm110c/stubs_entry.S:260`; event validity, task context, and queue/lifecycle preconditions for starting movie recording via `levent 0x02` from a non-`PhySw` task are `UNKNOWN` (`docs/CHDK_PORT0C_CODEX_INCREMENTAL_REVIEW.md:163, 195`; `docs/PORT62_MOVIE_STANDALONE.md:48, 69`).
   - **`UIFS_StartMovieRecord_FW` (`0xFC0B2AFF` $\to$ `0xFC34E38F`) / `SsMovieRec_ValidateAndStart` (`0xFC0703C6`)**: Argument ABI, required UI state/locks, and whether they work safely from an arbitrary DryOS task across shooting modes are `UNKNOWN` (`docs/VIDEO001_MOVIERECORD_MAP.md:47, 49`; `docs/VIDEO001_FINAL_CROSS_REVIEW.md:97`; `reference/finsig_gm110c/funcs_by_name.csv:1436, 2645`).
   - **`MovieRecorder_RequestSegmentSplit` (`0xFC09B62A`)**: Only known ROM caller is `SsMovieRec` (`0xFC070CDA`) on return `0xD`; whether calling it near `4 GiB` safely splits MP4 files (`moov` finalization, no buffer overflow stall) is `UNKNOWN` (`docs/VIDEO001_RECORDING_LIMITS.md:186`; `docs/PORT59_MOVIE_COMBINED.md:54, 201`).
   - **`exFAT >4 GiB` MP4 emission**: Whether `MovieRecorder` emits valid `co64` MP4 files `>4 GiB` without truncation/corruption is `UNKNOWN` (`docs/VIDEO001_RECORDING_LIMITS.md:31`).
3. **Movie lifecycle & hardware behavior outside bounded ROM slices (`UNKNOWN`)**:
   - Reset/clear timing of `mr_stop_reason` (`0x0000C0C0`) in `MovieRecorder_StartRecording` (`0xFC09B080`), Command 1 stop (`0xFC09A668`), and `MovieRecorder_FinalizeStop` (`0xFC099DC4`), as well as post-`IDLE` digest/settle duration in `SsMovieRec_HandleStopAndDigest` (`0xFC070AFA`) and secondary duration check (`0xFC098A6E`) (`docs/PORT59_MOVIE_COMBINED.md:54`; `docs/PORT62_MOVIE_STANDALONE.md:96`).
   - Physical camera split count, inter-segment gap duration, and Canon RAM transitions when starting from stills mode (`docs/PORT64_MOVIE_SCREEN_OFF.md:17-19, 51`).
   - Thermal/battery emergency-stop linkage to `MovieRecorder` (`GetCCDTemperature` `0xFC12DA34`, `GetBatteryTemperature` `0xFC12DA90`, `GetOpticalTemperature` `0xFC12DAEA`, `VbattGet` `0xFC0BB590`) (`docs/VIDEO001_RECORDING_LIMITS.md:137-144`).
4. **LCD backlight runtime interactions & Canon Basic registration (`UNKNOWN`)**:
   - Asynchronous Canon firmware callers of `TurnOnBackLight` (`0xFC37C3EF`) during active recording or at clip split, and physical hardware `TurnOffBackLight` / `TurnOnBackLight` behavior during movie recording (`docs/PORT64_MOVIE_SCREEN_OFF.md:20, 49, 123`).
   - Whether `DispCon_TurnOffBackLight_FW` (`0xFC37CD27`) is registered as a callable Canon Basic event procedure by `System.Create()` / `UI.CreatePublic()` (`UNKNOWN` in tracked evidence).
5. **Non-CHDK `DISKBOOT.BIN` unknowns (`UNKNOWN`)**:
   - Whether a minimal `DISKBOOT.BIN` can safely return from `0x8001` to `StartDiskboot` (`0xFC05BC7F`) without DryOS restart after `0xFC0D9C9C` disables IRQs and alters MPU Region 7 (`docs/PORT19_DISKBOOT_ENCODING.md:140-151, 300-313`).
   - Warm-restart IRQ delivery in `0xD401xxxx` during earliest unmask (`0xFC267BF2`) and SD `CMD0` recovery from `TRAN` state (`docs/PORT3C_RESTART_READINESS_MATRIX.md:26-46`; `docs/PROJECT_STATE.md:146-153`).

---

## 6. Separate Feasibility Assessments

### 6.1 Automatic Continuation Across Canon Movie Segment Limits (No CHDK)
- **What is feasible without CHDK**:
  1. **Carrier**: Either a Canon Basic `"exec"` loader spawning a pinned-DRAM DryOS task via `CreateTask` (`0xBFE14A3D`) and exiting immediately (`extend.m` releases `0x00015AC0`), or a clean-room non-CHDK `DISKBOOT.BIN` binary.
  2. **State & stop-reason attribution**: Reading `mr_rec_state` (`0x0000C0C8`), `mr_stop_reason` (`0x0000C0C0`), `0x0000C078..0x0000C2AF` limit operands, `playrec_mode` (`0x0000C4D4`), and physical `KEY_VIDEO` (`0x00000008` via `GetKbdState` `0xFC08EF67`) requires **zero CHDK code or `chdk_started_flag`**.
  3. **Optional 29:59 / 59:59 duration extension**: Periodically writing `0xFFFFFFFFU` to `0x0000C274` while `mr_rec_state == 1` requires no CHDK runtime, though FHD modes still hit the `4 GiB` Reason 3 stop (`docs/PORT56_MOVIE_TIMELIMIT.md:9-11`).
- **Where no-CHDK currently breaks down (Trigger Gap)**:
  - In CHDK builds (`PORT-57..64`), continuation restarts recording by injecting `KEY_VIDEO` into `physw_status[0]` inside `mykbd_task` / `wrap_kbd_p1_f` (`docs/PORT57_MOVIE_AUTOCONT.md:20-21`).
  - **Without CHDK**, a background task spawned by Canon Basic runs alongside *unhooked* stock `task_PhySw` (`0xFC1283AD`). None of the four non-CHDK restart triggers—(a) `PostLogicalEventToUI(0x02)`, (b) `UIFS_StartMovieRecord_FW` / `SsMovieRec_ValidateAndStart`, (c) `MovieRecorder_RequestSegmentSplit` (`0xFC09B62A`), or (d) post-boot ATCM/RAM hook on `task_PhySw` / `kbd_p1_f`—has verified ROM preconditions or runtime safety. Writing `0x00040DAC` (`physw_status[0]`) from an external task races with stock `task_PhySw`'s `10 ms` hardware poll.
  - Alternatively, a clean-room non-CHDK `DISKBOOT.BIN` *could* install a minimal `task_PhySw` replacement at `task_Startup` (`sub_fc1283d2` `0xFC1283D2`), which avoids `chdk-port/` source and `chdk_started_flag`, but essentially re-creates a custom boot-time `DISKBOOT` runtime and still requires resolving `PORT-3C` restart assumptions or hardware validation.
- **Verdict**: **`PARTIALLY FEASIBLE / CURRENTLY BLOCKED`** — state monitoring and `0x0000C274` patching are feasible without CHDK, but automated segment-restart triggering requires additional bounded ROM evidence and hardware verification before implementation.

### 6.2 LCD Backlight-Off (No CHDK)
- **What is feasible without CHDK**:
  1. **Direct firmware control**: `TurnOffBackLight` (`0xFC37C449`) and `TurnOnBackLight` (`0xFC37C3EF`) are self-contained `0`-argument Canon ROM routines with verified semaphore locking (`[r4, #0x4C]`, `10000` ms timeout) and idempotent state checks (`[r4, #0x10]`) (`docs/PORT64_MOVIE_SCREEN_OFF.md:47-48`). Calling them from a non-CHDK DryOS background task (`CreateTask` `0xBFE14A3D`) requires **zero CHDK source, `kbd_common.c`, or `chdk_started_flag`**.
  2. **Automatic blanking & fail-safe restore**: Polling `mr_rec_state` (`0x0000C0C8`), `playrec_mode` (`0x0000C4D4`), and `GetKbdState` (`0xFC08EF67`) via `SleepTask` (`0xFC31BF84`) allows a non-CHDK task to call `TurnOffBackLight()` after recording starts, issue bounded periodic re-assertions if Canon wakes the backlight, and call `TurnOnBackLight()` immediately upon recording stop, playback entry, or physical `KEY_VIDEO` / `KEY_POWER` press.
- **No-CHDK limitations**:
  1. **No button masking without `task_PhySw` hook**: Without `wrap_kbd_p1_f` masking `KEY_DISPLAY` (`0x00001000`) in `physw_status[0]`, pressing `DISP.` to toggle backlight manually also triggers Canon's `levent 0x0D` OSD cycle (`docs/PORT64_MOVIE_SCREEN_OFF.md:49, 93`). A Canon Basic task must either omit manual `DISP.` toggling (relying on automatic blanking during `mr_rec_state == 1` and restore on stop), use a non-interfering trigger, or accept Canon's `DISP.` cycling.
  2. **Unknown Canon wake triggers**: Whether Canon tasks call `TurnOnBackLight` (`0xFC37C3EF`) during recording or at segment boundaries is `UNKNOWN` until observed on hardware (`docs/PORT64_MOVIE_SCREEN_OFF.md:20, 49`).
- **Verdict**: **`CONDITIONALLY FEASIBLE`** — substantially more feasible without CHDK than movie continuation, provided the carrier (`CreateTask` via Canon Basic `"exec"`, or clean-room `DISKBOOT.BIN`) is verified and `DISP.` passthrough behavior is accepted or masked.

---

## 7. Additional Evidence Needed Before Implementation

1. **Non-CHDK Resident Task Carrier Evidence (if using Canon Basic `"exec"` + `CreateTask`)**:
   - Bounded ROM verification of remaining `PORT-31` items: stack allocator `0xBFE1452E`, stack alignment guarantees, `sp[0]` delivery to task entry, and `SleepTask` tick scaling (`0xFCEF3A60`) (`docs/PORT31_CREATETASK_FINAL.md:35, 325-336`).
   - Verified persistent heap allocation strategy surviving `extend.m` exit (`AllocateMemory` vs `AllocateUncacheableMemory` `0xFC144471`) (`docs/UI001C_DESIGN_REVIEW` summary at `docs/PROJECT_STATE.md:405`).
   - *(If instead pursuing non-restart `DISKBOOT.BIN`)*: Bounded ROM inspection confirming whether returning from `0x8001` to `StartDiskboot` (`0xFC05BC7F`) after `0xFC0D9C9C` can safely restore IRQs/MPU and allocate persistent heap.
2. **Non-CHDK Movie Restart Trigger Evidence (Required for Continuation)**:
   - Bounded ROM verification of **at least one** non-CHDK start path:
     - `PostLogicalEventToUI` (`0xFC35B93D` / `0xFC354494`) signature, task-context constraints, and `levent 0x02` dispatch path (`docs/CHDK_PORT0C_CODEX_INCREMENTAL_REVIEW.md:163, 195`); **or**
     - `UIFS_StartMovieRecord_FW` (`0xFC34E38F`) / `SsMovieRec_ValidateAndStart` (`0xFC0703C6`) argument ABI, UI-lock preconditions, and safe caller context (`docs/VIDEO001_MOVIERECORD_MAP.md:47, 49`); **or**
     - `MovieRecorder_RequestSegmentSplit` (`0xFC09B62A`) callers, `moov` finalization, and ring-buffer latency (`docs/VIDEO001_RECORDING_LIMITS.md:186`); **or**
     - Post-boot / boot-time `task_PhySw` (`0xFC1283AD`) / `kbd_p1_f` (`0xFC12868D`) minimal clean-room hook safety (`docs/port34_evidence_manifest.json:91-118`).
   - Bounded ROM verification of `mr_stop_reason` (`0x0000C0C0`) clearing sites (`0xFC09B080`, `0xFC09A668`, `0xFC099DC4`) and post-`IDLE` digest timing (`0xFC070AFA`) (`docs/PORT59_MOVIE_COMBINED.md:54`).
3. **LCD Backlight Evidence (Required for Backlight-Off)**:
   - Optional bounded check of `TurnOnBackLight` (`0xFC37C3EF`) callers during movie recording, and whether `DispCon_TurnOffBackLight_FW` (`0xFC37CD27`) is exposed to Canon Basic (`docs/PORT64_MOVIE_SCREEN_OFF.md:49`).
   - Controlled owner hardware observation verifying `TurnOffBackLight` / `TurnOnBackLight` behavior across recording, idle, and playback (`docs/PORT64_MOVIE_SCREEN_OFF.md:20, 177-210`).

---

## 8. Owner-Approved Phase Transitions Required Before Implementation

Repository governance enforces a strict **Phase 0 read-only boundary** (`AGENTS.md:17-22, 38-44`; `docs/SAFETY.md:3-8`; `docs/RESEARCH_PLAN.md:18-19`), under which firmware binary modification, Ghidra/REA/MCP setup, payload builds for hardware deployment, SD card writes, and camera execution are prohibited (`STRICT NO-GO`). Any phase transition requires **explicit human owner approval**:

1. **Transition 1 — Phase 0 $\to$ Phase 1 (Offline Firmware Analysis) (`docs/PHASE1_ENTRY_CHECKLIST.md:12-39, 99-106`)**:
   - **Required before** performing any new bounded ROM reads or static disassembly on `GM1.10C` `PRIMARY.BIN` (to resolve the `UNKNOWN` `CreateTask` allocator/tick details, non-CHDK movie-restart triggers, `mr_stop_reason` lifecycle, and `TurnOnBackLight` callers listed in Section 7), as well as before building/running offline tools such as `capdis` or Ghidra/REA against the local `PRIMARY.BIN` (`docs/PHASE1_ENTRY_CHECKLIST.md:15-18, 37-39`).
   - **Exit criteria before leaving Phase 1**: Reviewed, manifest-validated static contracts (`tools/port11c_evidence_validator.py`) for the selected non-CHDK task carrier, restart trigger, and backlight control path (`docs/PHASE1_ENTRY_CHECKLIST.md:99-106`).
2. **Transition 2 — Phase 1 $\to$ Implementation & Owner-Approved Hardware Evaluation Phase (`docs/SAFETY.md:7`, `docs/PHASE1_ENTRY_CHECKLIST.md:106`, `docs/PHASE4_NATIVE_RUNTIME_FEASIBILITY.md:13`)**:
   - **Required before** writing, assembling, or building any new non-CHDK executable payload (`extend.m` + native `.bin` or clean-room `DISKBOOT.BIN`) for physical camera testing, and before any SD card preparation or on-camera trial.
   - **Mandatory pre-trial gates (`docs/SAFETY.md:7`; `docs/VIDEO001A_EXECUTION_CONTEXT_MATRIX.md:112-133`)**: Verified `GM1.10C` (`0x32A8`) target match, reliable power (full NB-10L / AC adapter), strictly RAM-only reversible loading (no flash/NVRAM writes), documented battery-pull and SD-unlock recovery path, staged test plan (e.g., `CreateTask` + `SleepTask` + `TurnOffBackLight`/`TurnOnBackLight` smoke test *before* unattended multi-segment movie recording), independent offline review, and explicit written owner sign-off.
