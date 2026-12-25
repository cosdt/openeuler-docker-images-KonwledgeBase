<!-- oe-app-note:auto:1.0.1/24.03-lts-sp4 -->
## 自动沉淀：1.0.1 / 24.03-lts-sp4

tokenizers 1.0.x 要求 Python >= 3.11（openEuler 24.03-lts-sp4 自带 3.11.6），PyPI 提供 cp311-abi3 manylinux2014 x86_64/aarch64 wheel，可直接 pip 安装；1.0 移除了 tokenizers.trainers Python API，功能验证需使用 Tokenizer(...).compile() 后的 CompiledTokenizer.encode/decode/tokenize。
<!-- /oe-app-note:auto -->
