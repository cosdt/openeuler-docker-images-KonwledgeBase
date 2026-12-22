<!-- oe-app-note:auto:5.12.4/24.03-lts-sp4 -->
## 自动沉淀：5.12.4 / 24.03-lts-sp4

3dslicer 5.12.4 x86_64 full SuperBuild takes ~40 minutes on 16 cores / 30 GiB with CMAKE_BUILD_TYPE=None, -O0 -DNDEBUG and MEMORY_PER_JOB_MB=2048; single heaviest TU (Libs/vtkITK) peaks around 4.8 GiB RSS. System Qt 5.15.10 from openEuler satisfies all required modules; explicit Slicer_USE_SYSTEM_QT=ON is safe and should live in build-Slicer.sh rather than being applied via Dockerfile sed. Release version string from the pinned tag is 5.12.4-YYYY-MM-DD (date suffix), so exact-version checks must allow the optional date. tests/test.sh version and core NRRD+ThresholdScalarVolume CLI pipeline both pass within the 180s limit.
<!-- /oe-app-note:auto -->
