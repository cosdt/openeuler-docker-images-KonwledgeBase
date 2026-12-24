<!-- oe-app-note:auto:0.30.0/24.03-lts-sp4 -->
## 自动沉淀：0.30.0 / 24.03-lts-sp4

CI may inject EXPECTED_VERSION as just the image version directory (e.g. 0.30.0) rather than the long README tag, so functional tests must not assume a torch_npu<ver> component is present in EXPECTED_VERSION. vllm_ascend distribution metadata pins torch-npu (0.30.0 pins torch-npu==2.10.0.post7), which is a reliable fallback for runtime backend version checks.
<!-- /oe-app-note:auto -->
