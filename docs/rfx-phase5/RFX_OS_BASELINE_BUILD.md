# RFX OS — Baseline Build Report (Rerun)

## Result

**COMPLETE for the approved Clang AMD64 baseline build.** The unmodified LiberNT source at commit `072b4734884dff7010da25c570c46b21bc759987` built successfully with the official Clang toolchain. Both a bootable disk image and a bootable ISO were generated.

This result does not include an independent clean second build or a full installation test.

Note: This report documents an isolated sandbox run. Absolute `/workspace/...` paths and evidence filenames refer to that sandbox and are not included in this repository.

## Source integrity

- Repository: [LiberNT/LiberNT](https://github.com/LiberNT/LiberNT)
- Commit: `072b4734884dff7010da25c570c46b21bc759987`
- Commit subject: `[D2D1][D2D1_APITEST] Draw recorded command lists (#4850)`
- Build worktree: `/workspace/rfx-phase5/source-clang`
- Source changes: none; the worktree had no source modifications after the build.
- Configuration: `./configure.sh -a amd64 --clang`
- Build type: Debug

## Build logs

| Target | Log | Result |
|---|---|---|
| `liberntimg` | `logs/build-amd64-clang-rerun.log` | Completed; `LiberNT.img` created |
| `liberntiso` | `logs/build-amd64-clang-rerun-iso.log` | Completed; `LiberNT.iso` created |
| Final `liberntimg` check | `logs/build-amd64-clang-rerun-final-check.log` | Exit status 0 |

The rerun log contains no `FAILED:` or `ninja: build stopped` diagnostics. Warnings and debug diagnostics remain preserved in the sandbox logs.

## Artifacts

| Artifact | Size | SHA-256 |
|---|---:|---|
| `LiberNT.img` | 1,610,612,736 bytes (1.5 GiB virtual disk) | `4824b3f71c6c8186eb1e7b568e5764e53d7ea0c7800fba582b617376346f9d10` |
| `LiberNT.iso` | 924,518,400 bytes (882 MiB) | `d7f050d5a57f930a0db0aa7d74dc8fd32a9758b695600e962a9a72a5c423b561` |

`LiberNT.img` is a raw disk image with two partitions. The ISO build tool reported BIOS and GPT EFI system-partition boot support; only the BIOS boot path was tested.

## Earlier GCC blocker

An earlier GCC build was not used for the approved baseline. It failed in the WoW64 i386 test target with:

```text
modules/rostests/tests/emulation/main.c:1262
error: missing braces around initializer [-Werror=missing-braces]
SECURITY_MANDATORY_LABEL_AUTHORITY
_wow64_i386/sdk/include/psdk/winnt.h:8261:50
cc1: all warnings being treated as errors
```

Rafael selected the official Clang toolchain after that blocker. The successful Clang rerun is the baseline reported here; the GCC failure is retained as historical evidence, not hidden.

## Verification limits

- The rerun was a fresh sandbox build, but no independent clean second-build comparison was performed.
- No claim of bit-for-bit reproducibility is made.
- A successful build does not establish hardware compatibility or Windows application compatibility.
- No upstream source files were modified and no upstream repository was forked.

## Reproduction commands

```sh
cd /workspace/rfx-phase5/source-clang
./configure.sh -a amd64 --clang
cd output-Clang-amd64-debug
export PATH="$HOME/.local/opt/rosbe/llvm/bin:$HOME/.local/opt/rosbe/mingw-gcc/x86_64-w64-mingw32/bin:$HOME/.local/opt/rosbe/mingw-gcc/i686-w64-mingw32/bin:$PATH"
export CCACHE_DISABLE=1
ninja -j3 liberntimg
ninja -j3 liberntiso
sha256sum LiberNT.img LiberNT.iso
```
