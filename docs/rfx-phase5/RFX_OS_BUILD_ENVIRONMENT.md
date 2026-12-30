# RFX OS — Phase 5 Build Environment (Rerun)

## Status

**PARTIALLY COMPLETE.** A fresh sandbox rebuild and QEMU boot tests completed successfully. Independent clean-build reproducibility, mouse input, and a complete installed-system boot remain unverified.

Note: This report documents an isolated sandbox run. Absolute `/workspace/...` paths and evidence filenames refer to that sandbox and are not included in this repository.

## Approved baseline

- Foundation: LiberNT, as approved by Rafael.
- Repository: [LiberNT/LiberNT](https://github.com/LiberNT/LiberNT)
- Commit: `072b4734884dff7010da25c570c46b21bc759987`
- Architecture: AMD64 / x86-64
- Build type: Debug
- Compiler: official RosBE Clang 24.0.0git
- Build worktree: `/workspace/rfx-phase5/source-clang`
- Output directory: `/workspace/rfx-phase5/source-clang/output-Clang-amd64-debug`
- The build worktree had no source changes after the build.

## Host environment

- Debian GNU/Linux 13 (trixie), x86_64.
- 5 logical CPUs and approximately 5.9 GiB RAM.
- Hardware virtualization was unavailable; QEMU used TCG emulation.
- No host physical disk was attached to a VM. Tests used a read-only ISO or a copy-on-write QCOW2 overlay.

## Tools verified

| Tool | Version |
|---|---|
| Git | 2.47.3 |
| CMake | 3.31.6 |
| Ninja | 1.12.1 |
| Bison | 3.8.2 |
| Flex | 2.6.4 |
| Python | 3.12.16 |
| QEMU | 10.0.13 |
| GDB | 16.3 |
| RosBE Clang | 24.0.0git, LLVM commit `720de96891932b393be49926a56b1e532772733b` |
| MinGW-GCC | 16.2.0 for x86-64 and i686 |
| GNU patch | 2.8 |

## Configuration

```sh
cd /workspace/rfx-phase5/source-clang
export PATH="$HOME/.local/opt/rosbe/llvm/bin:$HOME/.local/opt/rosbe/mingw-gcc/x86_64-w64-mingw32/bin:$HOME/.local/opt/rosbe/mingw-gcc/i686-w64-mingw32/bin:$PATH"
export CCACHE_DISABLE=1
./configure.sh -a amd64 --clang
```

The successful log is `logs/configure-amd64-clang-rerun.log` in the Phase 5 sandbox. It ended with `Configure script complete.`

## Build commands

```sh
cd /workspace/rfx-phase5/source-clang/output-Clang-amd64-debug
ninja -j3 liberntimg
ninja -j3 liberntiso
ninja -j3 liberntimg
```

The final incremental check returned exit status 0. The main build log records creation of `LiberNT.img`; the ISO target also completed.

## Reproduction procedure

1. Clone LiberNT and check out commit `072b4734884dff7010da25c570c46b21bc759987`.
2. Preserve the clean upstream clone and use a separate build worktree.
3. Provision the host packages and the official RosBE LLVM and MinGW toolchains.
4. Run `./configure.sh -a amd64 --clang` with the toolchain paths above.
5. Build `liberntimg` and `liberntiso`.
6. Record the commit, tool versions, commands, logs, and artifact hashes.

A separate clean rebuild comparison is still required before claiming reproducibility. The manual toolchain provisioning steps are not captured in one reproducible script.

## VM and rollback procedure

The disk-image test used a QCOW2 overlay. QEMU used TCG, 2 GiB RAM, two virtual CPUs, an IDE virtual disk, user-mode networking, serial logging, and a local monitor socket. The ISO test used a read-only CD and no hard disk.

Rollback was tested with:

```text
savevm rfx-phase5-rerun-baseline
loadvm rfx-phase5-rerun-baseline
```

The snapshot was listed by `info snapshots`, and restoring it returned the VM to the saved Setup language page.

## Evidence retained in the sandbox

- `logs/configure-amd64-clang-rerun.log`
- `logs/build-amd64-clang-rerun.log`
- `logs/build-amd64-clang-rerun-iso.log`
- `logs/build-amd64-clang-rerun-final-check.log`
- `logs/tool-versions-rerun.txt`
- `logs/artifact-hashes-rerun.txt`
- `vm-iso-rerun/serial.log`
- `vm-disk-rerun/serial.log`
- Screen captures under `vm-iso-rerun/` and `vm-disk-rerun/`

These evidence files are not included in this repository.

## Limitations

- No independent clean second build comparison was performed.
- Results are from QEMU TCG, not KVM or physical hardware.
- No UEFI or Secure Boot boot test was performed.
- Mouse input was not verified.
- A full installation to a virtual disk and subsequent installed-desktop boot were not completed.
