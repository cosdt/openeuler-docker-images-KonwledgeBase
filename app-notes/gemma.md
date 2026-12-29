<!-- oe-app-note:auto:1.0.1/24.03-lts-sp4 -->
## 自动沉淀：1.0.1 / 24.03-lts-sp4

GEMMA v1.0.1 has no upstream Dockerfile; default `make` builds `bin/gemma` and generates `src/version.h` from VERSION via bash scripts/gen_version_info.sh. Optional htslib (`WITH_HTSLIB=1`) and pgenlib (`WITH_PGEN=1`, needs SIMDe on arm64) features remain disabled by default; the standard build needs only gcc-c++, make, gsl-devel, openblas-devel and zlib-devel.
<!-- /oe-app-note:auto -->
