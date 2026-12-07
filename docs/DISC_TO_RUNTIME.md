# From the disc to the running game: what is decrypted, lifted, decompiled

In this port, almost nothing is decompiled into readable source code. The game's code is translated
mechanically into C, the game's data is read as it is, and the GPU shaders are the only part turned
into source a person can read.

Four different steps get mixed up under the word "decompile":

- **Decrypt:** remove Sony's encryption. This needs keys and involves no analysis of the code.
- **Disassemble:** turn machine code into assembly. This works on any code.
- **Lift (recompile):** translate machine code into C that compiles and runs. This is what the port
  does. The output is not meant for reading: CPU registers become variables like `ctx->gpr[3]`, and
  memory is a big-endian byte array.
- **Decompile:** reconstruct readable C with types and variables, using tools like Ghidra or IDA. The
  result is always a reconstruction, never the original source.

## From the disc to the running game

| Piece | What the port does with it | Readable decompile? |
|---|---|---|
| **Disc image** (BLJM60064 ISO) | The player supplies an image that's already decrypted. The installer copies `PS3_GAME` out of it with 7-Zip. | Doesn't apply: it's a container. |
| **PARAM.SFO, icons** | Read as they are (the engine gets the title ID from PARAM.SFO). | Nothing to decompile. |
| **EBOOT.BIN** (Sony-encrypted SELF) | Never decrypted. The installer uses the translation patch's `EBOOT RPCS3.BIN` instead, which is signed but not encrypted. It unwraps it to `EBOOT.elf` and checks its SHA-1 ([install.rs:8](../launcher/src/install.rs#L8)). | Decryption only. |
| **EBOOT.elf's PowerPC (PPU) code** | The 60/120 FPS patches are applied first, producing `EBOOT_60.elf` / `EBOOT_120.elf`. `ppu_lifter.py` then makes one C function per game function, and clang builds the game module (one per frame rate). This includes the code the translation adds in its 64 KB segment at `0xBF0000`. | **Yes**, with Ghidra or IDA. `engine/tools/ghidra_analyze.py` and `ida_analyze.py` exist only to put function names into comments in the lifted C. |
| **SPU programs inside the EBOOT** | `extract_spu_images.py` pulls them out and `spu_lifter` translates them to C. | You can disassemble them. Readable decompiles are poor because few decompilers handle the SPU's SIMD-only instruction set. |
| **`bin/module/ps3/*.ppu.sprx`** (14 minigames + `pxd_shader_ps3`) | Encrypted modules. They're decrypted on the build machine, placed at a fixed address and lifted like the EBOOT. [`link_prx_vars.py`](../tools/link_prx_vars.py) wires up the ~25 variables they import from the EBOOT. | **Yes**, same as the EBOOT. |
| **Game data**, about 21 GB: `.par` archives ~9.5 GB, `.sfd` video ~7 GB, `.cvm`/`.cpk` ~2.4 GB, `.adx`/`.aix` audio, `.dds` textures, `.gmd` models, `.hkx` Havok, `.bin` text | Read unchanged by the recompiled game code. The translation and mods are layered on top, and no file is converted. | **No: it's data, not code.** You unpack and convert it with community tools, which is how the translation and mods are made. |
| **SPURS jobs** (SPU code the game loads from its data files) | These exist only in memory while the game runs. Unknown ones are skipped (logged as `MISS`). With `SPU_DUMP_MISS` set they're saved to disk, then [`lift_spurs_jobs.py`](../tools/lift_spurs_jobs.py) lifts them for the next build ([spu_workload.c:801](../engine/runtime/spu/spu_workload.c#L801)). | Like other SPU code, but only after you capture them from a running game. |
| **GPU shaders** (RSX vertex/fragment programs the game uploads) | Decompiled while the game runs by [`rsx_vp_decompiler.c`](../engine/libs/video/rsx_vp_decompiler.c) / [`rsx_fp_decompiler.c`](../engine/libs/video/rsx_fp_decompiler.c) into HLSL, then compiled to SPIR-V for Vulkan. Releases ship them already translated, and the cache is on disk (Linux: `~/.cache/kenzan-port/`). | **Yes, and this is the only real decompilation in the pipeline.** It produces readable shader source. `tools/vpdiff` (gitignored) is the debug scratch folder for dumps of these. |

The pieces below aren't on the game disc:

| Piece | What the port does | Readable decompile? |
|---|---|---|
| **Most PS3 system libraries** (`cellFs`, `cellPad`, `cellAudio`, `cellGcmSys`, `cellSaveData`, …) | Rewritten in C by the engine. Sony's code never runs. | Not needed: the engine's own code replaces them. |
| **A few system modules** lifted from your own decrypted firmware | The engine docs list `libsre` (SPURS, the SPU job scheduler), `liblv2` and `libsysmodule` ([FIRMWARE_LLE.md:145](../engine/docs/FIRMWARE_LLE.md#L145)). The exact list is the set of folders a lift leaves in `port/lle/`. | Yes, same as game code. |
| **lv2 kernel and lv1 hypervisor** | Not used. The engine reimplements the system calls. | Possible from firmware, but the port never touches them. |
| **The hardware** | The PPU is replaced by your CPU running lifted code, and the SPUs by host threads running lifted SPU code (plus an interpreter for some SPURS tasks). The GPU command stream is read live and redrawn in Vulkan. | Not code: it's reimplemented. |

## What can't be recovered

- **The original source code.** Names, comments, types, classes, macros and inlined functions are
  gone from the binaries. Ghidra output and the lifted C are both reconstructions.
- **Encrypted files without the keys.** EBOOT, SPRX and firmware have to be decrypted before
  anything else can happen.
- **Code that's never in a file.** SPURS jobs only appear at run time. Some switch-table targets are
  missed by static analysis; [`tools/check_jumptables.py`](../tools/check_jumptables.py) finds
  these, and one caused the chapter-1 crash in `func_009E56D0`.
- **The shaders' original Cg source.** The decompiled HLSL does the same thing but isn't the
  original.

## Where the output lives

A lift from your own files leaves the lifted code in `port/recompiled` (PPU), `port/spu` (SPU),
`port/lle` (firmware and the game's own modules) and `port/lle_spu` (firmware SPU code). All four
are gitignored and never committed: they're derived from the game and the firmware. The build
([tools/build.sh](../tools/build.sh), which runs [tools/build_module.py](../tools/build_module.py))
compiles them into the game module.
