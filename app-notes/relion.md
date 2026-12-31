<!-- oe-app-note:auto:5.0.1/24.03-lts-sp4 -->
## 自动沉淀：5.0.1 / 24.03-lts-sp4

RELION 5.0.1 的 CMake 仍支持 `-DFETCH_WEIGHTS=OFF` 与 `-DBUILD_TESTS=OFF`；CPU 构建依赖 openmpi-devel、fftw-devel、fltk-devel 及 TIFF/PNG/JPEG 开发包，运行期依赖 openmpi、fftw-libs-double/single、fltk 等。构建后可用 `relion --version` 确认版本与精度。
<!-- /oe-app-note:auto -->
