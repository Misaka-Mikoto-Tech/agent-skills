---
name: crash-triage-ida
description: Read crash reports from Tencent CrashSight (crashsight.qq.com) and Bugly (bugly.qq.com) in the browser and analyze root causes against local IDA Pro .i64 databases using idalib MCP and IDAPython. Use when the user asks to inspect a CrashSight or Bugly crash page, extract stacks/registers/trace logs/module base addresses, or debug a native iOS/Android crash with an .i64 file.
---

# CrashSight & Bugly + IDA (`.i64`) Crash Triage

Workflow for extracting crash diagnostics from **CrashSight** or **Bugly** web pages and mapping them into a local symbolicated **IDA Pro `.i64`** database via `idalib` MCP / IDAPython.

## 1. Browser Access, Parallel Startup & Login Handling

1. **Parallelize startup**: On the first turn, delegate web inspection to the `browser` subagent (`Model: "flash"`) **in parallel** with checking/opening the local `.i64` via `idalib` (Section 3) so `.i64` loading overlaps with page extraction.
2. **Fast DOM extraction**: Instruct the `browser` subagent to read expanded stacks, registers, and trace logs directly from page DOM text (e.g. via JS evaluation) rather than scrolling screen-by-screen when pages have dozens of threads or thousands of log lines.
3. **Existing tab, new URL, login & connection-failure handoff**:
   - If the user already has the CrashSight/Bugly page open in the sidebar browser, inspect that tab directly.
   - If the user provides a URL to open directly, navigate to it and check whether it redirects to a login page or shows an unauthenticated state.
   - **Manual login handoff**: CrashSight/Bugly login sessions expire every few days. If login is required, **pause immediately and ask the user to complete manual login in the browser pane**, then resume the same `browser` subagent via `send_message` once the user confirms.
   - **Browser connection failure (e.g., `DevToolsActivePort` `ENOENT`)**: If the `browser` subagent fails to connect, **do not detour into unrelated third-party browser bridges**. Pause immediately and ask the user to enable/switch to the built-in browser. Once the user confirms, **invoke a new `browser` subagent** instead of reusing the old one via `send_message` (the old subagent stays bound to its previous toolset).
4. **Default noise-reduction rules**:
   - **Current report only**: Only inspect the crash report currently displayed on the page. Do **not** browse other reports from the same device/issue unless the user explicitly asks or the current report is insufficient (same-device records are usually duplicates).
   - **Skip attachments**: Do **not** download or inspect attachments (`附件下载` / `附件信息`) unless explicitly requested — they are usually empty or duplicate on-page data.
   - **Read-only**: Never click mutating controls (status change, assignee, comments, tags).

## 2. Page Structure & What to Extract

### A. CrashSight (`https://crashsight.qq.com/crash-reporting/crashes/...`)

Extract verbatim from the current report:
1. **基础信息**: 异常进程、异常线程、异常名/异常消息、应用版本、设备机型、系统版本、CPU 架构、运行时长、前后台状态、进程可用内存。
2. **出错堆栈 / 崩溃堆栈**:
   - Default view only shows the crashing thread. **Must click `展开其他线程`** to expand and capture all other thread stacks.
   - Also capture **`加载模块信息`** (`Binary Image Name`, `Binary Arch`, `UUID`, `Load Address`) and **`符号表`** (to verify UUID match against the local `.i64`).
3. **寄存器信息**: Full crashing thread register state (ARM64: `x0`–`x28`, `fp`, `lr`, `sp`, `pc`, `cpsr`, plus `far`/`esr` if present).
4. **跟踪日志**:
   - Last ~50–80 lines immediately before the fatal signal (`signal(...) raised`) for pre-crash context.
   - End of the log where binary image / module load entries (`[bin] ...`) are recorded.

### B. Bugly (`https://bugly.qq.com/v2/crash-reporting/crashes/...`)

Extract verbatim from the current report (`最近一次上报`):
1. **基础信息**: 问题 ID、异常信号、异常进程#线程、应用版本、设备机型、系统版本、ROM、CPU 架构、使用时长、前后台状态。
2. **`出错堆栈` Tab**:
   - Default view only shows the crashing thread. **Must click `展开其他线程`** to view all thread stacks.
   - Top-right has **`解析` / `原始`** toggle: use `解析` for symbolicated frames and switch to `原始` when raw addresses, `.so` paths, or arch/UUID are needed.
3. **`跟踪日志` Tab**: System log (e.g., Android logcat) — capture the last ~50–80 lines leading up to the crash.
4. **`其他信息` Tab**: Rendered as a single numbered table containing two key sections:
   - **`Register infos:`** (top rows): Crashing thread registers (`r0`–`r30`, `sp`, `pc`, `pstate`, etc.).
   - **`System SO infos:`** (remaining rows): `/proc/<pid>/maps`-style memory map listing module load address ranges, permissions, offsets, and `.so`/`.oat`/`.odex` paths.

## 3. Opening `.i64` & Address Mapping (`idalib` / IDAPython)

1. **Check existing sessions & liveness first**: Call `idalib` `idb_list` to see if the target `.i64` is already loaded. If a matching session exists, verify it with `server_health`; if the worker is unreachable/stale, proceed directly to `idb_open`.
2. **Fast headless open**: If not open (or if an idle worker is unreachable), call `idb_open`:
   - `input_path`: absolute path to the `.i64` file
   - `mode`: `"prefer_headless"`
   - `run_auto_analysis`: `false` (skip re-analysis; `.i64` is already analyzed)
   - `build_caches`: `false` (faster startup)
   - `init_hexrays`: `true` (enable decompilation)
   - `idle_ttl_sec`: `1800` (prevent worker auto-exit while waiting for browser extraction or manual login)
3. **Verify binary match**: Check that the module UUID / version in the crash report matches the `.i64` build, and note the IDA `imagebase` (typically `0x100000000` for iOS arm64 Mach-O, `0x0` for Android ELF `.so`).
4. **Address translation** — **never do manual hex arithmetic**; always use `int_convert` or Python:
   - **Runtime addresses** (registers `pc`/`lr`, Bugly frames, and CrashSight **other threads**):
     ```python
     slide = runtime_load_address - ida_imagebase
     ida_ea = runtime_addr - slide
     ```
   - **CrashSight crashing-thread `RVA` column**: already relative to module `Load Address`, so:
     ```python
     ida_ea = ida_imagebase + rva
     ```

## 4. Root-Cause Analysis Workflow in IDA

### Case 1: Intact / Symbolicated Crash Stack (Most Common)
1. Map `pc`, `lr`, and key frames in the target module to `ida_ea`.
2. Call `lookup_funcs`, `disasm`, and `decompile` on the crashing function and its immediate callers.
   - **Sanity-check for symbolicated false top frames (wild jumps)**: If the top frame and its caller have an implausible call relationship (e.g., a VM loop or dispatcher jumping directly into the middle of an unrelated function), compare `fp - sp` against the top frame's vs. caller's stack frame size and check `lr`, jump-table base registers, and callee-saved registers (`x19`–`x28`). A wild jump via a corrupted jump-table/function pointer register often traces back to a **prior callee's stack buffer overflow** overwriting saved `[x28, x27]` without tripping a stack canary.
3. **Inspect faulting instruction & registers**: Match registers (`x0`–`x28` / `r0`–`r15`) against the faulting instruction to determine the immediate failure mode:
   - Null pointer dereference (`base == 0` or small offset like `0x8`/`0x10`)
   - Dangling pointer / Use-After-Free (freed heap address, poison pattern, corrupted vtable on virtual call)
   - Out-of-bounds array/container access or invalid handle/index
   - Unaligned access (`SIGBUS(BUS_ADRALN)`) or abort/assert (`SIGABRT`)
4. **Trace upstream data provenance (don't stop at the immediate crash site)**:
   - When the crash is triggered by an invalid field value, negative/huge length, or corrupted buffer, trace **where that input buffer came from** across callers, queues, and callbacks (e.g., deferred packet replay causing double conversion/deserialization, stale struct cast, or mismatched protocol layout) instead of stopping at a missing local bounds check.
5. **Check for multi-threaded race conditions** (critical — always inspect all expanded threads):
   - Review every other active thread in the expanded all-threads stack (e.g., render thread, main thread, async asset/loading thread, network thread, audio thread).
   - Look for **concurrent access to the same subsystem, manager, container, or resource** (e.g., one thread iterating or reading a `std::vector`/`std::map`/resource pool while another thread inserts, erases, reallocates, or destroys elements).
   - In IDA, decompile both threads' code paths to verify whether they share the same global/member object and whether proper locking (`CCEMutex` / `std::mutex` / `pthread_mutex`) is missing, inconsistent, or unlocked too early.
   - Check lifecycle/teardown races (e.g., object destroyed on main/scene-unload thread while still referenced by an async callback or worker thread).

### Case 2: Corrupted Stack / Unsymbolicated `???` Frames
When `pc` is invalid or frame-pointer unwinding stops at 1–2 `???` frames:
1. **Distinguish `RET` vs. indirect call**:
   - `pc == lr`: crash occurred on `RET` (or `BR X30`) after loading a corrupted `saved_lr` from the stack.
   - `pc != lr`: crash occurred on `BLR Xn` (corrupted function pointer/vtable); map `lr - 4` to find the exact call site.
2. **Check `fp` (`x29`) and `sp`**:
   - If `fp` points into heap/non-stack memory while `sp` is a valid thread stack pointer, `[saved_fp, saved_lr]` on the stack was overwritten (stack buffer overflow / OOB stack write), which also explains why unwinding halted.
3. **Extract clues from residual registers**:
   - Scratch registers (`x8`–`x17`) often preserve the last leaf/library call right before the crash (e.g., `pthread_mutex_unlock` leaves Mach thread port in `x10`, `0xfffffffd` in `x11`, and sequence pairs in `x12`/`x14`/`x15`/`x16`).
   - Callee-saved registers (`x19`–`x28`) and corrupted `fp`/`lr` often reveal structured data (pointer pairs `P` / `P + size`, engine smart-pointer handles, constants).
4. **Search in `.i64`**:
   - Use `xrefs_to`, `func_query`, `find_bytes`, and `insn_query` to locate candidate functions, handle formats, or mutex callers.
   - If custom batch scripting is needed, follow the `idapython` skill (`ida_*` modules only; avoid legacy `idc`).

## 5. Reporting Format

Keep the final report concise and evidence-backed:
1. **Direct Mechanism**: Signal/exception, faulting instruction (`load`/`store`/`BLR`/`RET`/`abort`), and key register evidence.
2. **Mapped Symbols & Code**: Exact IDA addresses, function names, and relevant disassembly/pseudocode (including conflicting thread call paths for race conditions).
3. **Root Cause**: Clear explanation of how the bug occurs (e.g., missing lock / concurrent container mutation / UAF / null deref / stack overflow; explicitly state any gaps if stack memory was destroyed).
4. **Actionable Next Steps**: Concrete code fix (e.g., locking, lifetime/ownership fix, bounds check) or targeted verification (e.g., TSan/ASan, `-fstack-protector-strong`).
