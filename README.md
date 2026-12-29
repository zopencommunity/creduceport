# creduce for z/OS (zopen community port)

[![Build](https://github.com/zopencommunity/creduceport/badge.svg)](https://github.com/zopencommunity/creduceport/actions/workflows/build.yml)

[C-Reduce](https://github.com/csmith-project/creduce) (v2.10.0) — the
C/C++ program reducer — for z/OS.

Since there is no standalone LLVM dev package in zopen, this port builds
a minimal LLVM 21.1.8 + Clang from source first (the same tree the
clangd/clang-format zopen ports build on z/OS), then builds C-Reduce's
`clang_delta` against it. Four pure-perl runtime dependencies
(Exporter::Lite, File::Which, Getopt::Tabular, Regexp::Common) are
vendored into the install prefix.

Verified end-to-end on z/OS: the perl driver, `clang_delta` (all
transformation passes), `clex`, `strlex`, `topformflat` and `unifdef`
all run; a test program was successfully reduced while preserving a
runtime property.

Note: the LLVM build makes this a long port build (~1 hour on a typical
z/OS box).
