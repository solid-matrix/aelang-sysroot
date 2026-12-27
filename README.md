# aelang-sysroot

Prebuilt, zero-symlink open-source target sysroots for the [aelang](https://github.com/solid-matrix/aelang) toolchain (`$AE_HOME/sysroot/`).

All 11 targets contain zero symlinks so the directory can be shared identically across Windows (NTFS), Linux/WSL, and macOS.

## Included Targets

| Target Triple | Contents | Upstream Baseline |
| --- | --- | --- |
| `linux-x86_64-musl` | `crt1.o`, `crti.o`, `crtn.o`, `libc.a`, `libclang_rt.builtins.a` | musl 1.2.5 + LLVM 22.1.8 `compiler-rt` |
| `linux-aarch64-musl` | `crt1.o`, `crti.o`, `crtn.o`, `libc.a`, `libclang_rt.builtins.a` | musl 1.2.5 + LLVM 22.1.8 `compiler-rt` |
| `linux-x86-musl` | `crt1.o`, `crti.o`, `crtn.o`, `libc.a`, `libclang_rt.builtins.a` | musl 1.2.5 + LLVM 22.1.8 `compiler-rt` |
| `linux-x86_64-gnu` | `Scrt1.o`, `crti.o`, `crtn.o`, versioned stub DSOs (`libc.so.6`, `libm.so.6`, `libpthread.so.0`, `libdl.so.2`, `librt.so.1`), `libclang_rt.builtins.a` | glibc 2.28 `.abilist` + LLVM 22.1.8 `compiler-rt` |
| `linux-aarch64-gnu` | Same as above | glibc 2.28 `.abilist` + LLVM 22.1.8 `compiler-rt` |
| `linux-x86-gnu` | Same as above | glibc 2.28 `.abilist` + LLVM 22.1.8 `compiler-rt` |
| `windows-x86_64-gnu` | `crt2.o`, `dllcrt2.o`, `crtbegin.o`, `crtend.o`, 36 core Win32/UCRT import libraries, `libclang_rt.builtins.a` | mingw-w64 v12.0.0 (UCRT) + LLVM 22.1.8 `compiler-rt` |
| `windows-aarch64-gnu` | Same as above | mingw-w64 v12.0.0 (UCRT) + LLVM 22.1.8 `compiler-rt` |
| `windows-x86-gnu` | Same as above | mingw-w64 v12.0.0 (UCRT) + LLVM 22.1.8 `compiler-rt` |
| `macos-aarch64-darwin` | `usr/lib/libSystem.tbd` (sanitized for LLVM 22 TextAPI), `libclang_rt.builtins.a` | Zig `libSystem.tbd` + LLVM 22.1.8 `compiler-rt` |
| `macos-x86_64-darwin` | Same as above | Zig `libSystem.tbd` + LLVM 22.1.8 `compiler-rt` |

## Reproducing

Regenerate from upstream sources using `compiler/scripts/build-sysroot.py` in the main `aelang` repository:

```bash
python3 compiler/scripts/build-sysroot.py \
  --llvm-src compiler/build/llvm-work/windows-x86_64/llvm-project-22.1.8.src \
  --out-dir sysroot
```

## Upstream Licenses

- **musl**: MIT License
- **mingw-w64**: Zope Public License (ZPL) 2.1 / Public Domain
- **glibc ABI metadata & CRT stubs**: LGPL-2.1-or-later (link-time stubs / CRT startup objects with GCC/glibc runtime exception)
- **LLVM compiler-rt builtins**: Apache-2.0 WITH LLVM-exception
- **Darwin `libSystem.tbd`**: MIT (via Zig project)
