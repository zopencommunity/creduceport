# creduce z/OS patches

## patches/zos.patch

Combined patch against the creduce-2.10.0 release tarball. Contains:

### 1. Upstream LLVM 15..21 backport patches

The same backport chain Homebrew carries for creduce 2.10.0 (they pair it
with llvm@21): `startswith` → `starts_with`, `InclusionDirective`
signature update, `std::string` conversions, `Expr::getSourceRange`
changes, etc. Sources: csmith-project/creduce PRs #198, #246, #254, #270,
#271, #275, #285, #287, #289 and related commits, plus the Debian 289
diff. Without these, clang_delta does not compile against LLVM 21.

### 2. Build system fixes for LLVM 21 + z/OS

- `CMakeLists.txt`: `-std=c++11` → `-std=c++17` (LLVM 21 headers require
  C++17; upstream comment even says to take the flags from LLVM).
- `clang_delta/CMakeLists.txt`:
  - static `CLANG_LIBS` branch extended to the full closure (clangTooling,
    clangSerialization, clangDriver, clangSema, clangEdit, clangAnalysis,
    clangASTMatchers, clangFormat, clangSupport, ...): cmake's automatic
    transitive library tracking does NOT add the needed libraries on z/OS,
    resulting in unresolved clang::CompilerInstance symbols at link time.
  - `llvm_map_components_to_libnames` extended (core, mc, bitreader,
    remarks, symbolize, ...) and `${LLVM_LIBS}` actually linked.
  - dylib branch: `LLVM` removed (libLLVM.so is not supported on z/OS;
    only used when LLVM_LINK_LLVM_DYLIB=ON, which this port does not set).

### 3. unifdef: z/OS <err.h> shim

z/OS LE has no `<err.h>` (BSD err/warn family). `unifdef/err.h` is a new
compatibility shim (err/errx/warn/warnx + v-variants via stdio);
`unifdef/unifdef.h` includes it under `__MVS__`.

## Build notes (see buildenv)

- LLVM 21.1.8 + clang is built from source first (no LLVM dev package
  exists in zopen); the same tree the clangd/clang-format ports build.
- z/OS LE does not export `strnlen` (referenced by LLVMSupport): the
  buildenv compiles a small `strnlen.c` shim and adds it to every LLVM
  link line via `CMAKE_*_LINKER_FLAGS`.
- `-DLIBCLANG_BUILD_STATIC=ON`: the libclang.so link fails on z/OS
  (strnlen + side-deck export issues); the static variant is not needed
  by clang_delta.
- `c-index-test` does not link on z/OS (libclang side-deck) — not needed;
  the LLVM build runs with `ninja -k 0`.
- **ASCII char mode is mandatory**: creduce must compile with
  `-fzos-le-char-mode=ascii` to match the LLVM libraries. IBM clang's
  libc++ encodes the char mode in the ABI inline namespace
  (`std::__1_a` for ASCII vs `std::__1_e` for EBCDIC) — mixing them
  produces unresolved mangled symbols.
- zopen-build's default `-D_OPEN_THREADS=3` conflicts with LLVM's
  `-D_UNIX03_THREADS`; the port replaces ZOPEN_EXTRA_C(XX)FLAGS with just
  `-mzos-target=zosv2r5`.
- Four pure-perl runtime dependencies are vendored into the install
  prefix: Exporter-Lite, File::Which, Getopt-Tabular, Regexp::Common.
