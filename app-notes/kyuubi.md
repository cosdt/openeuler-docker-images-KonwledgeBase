<!-- oe-app-note:auto:1.13.0/24.03-lts-sp4 -->
## 自动沉淀：1.13.0 / 24.03-lts-sp4

- Kyuubi 1.13.0 binary release bundles engine jars built against Spark 3.5.9; quick_start at tag v1.13.0 lists supported engines as Spark 3.5/4.0-4.3, so Spark must move with the Kyuubi version (3.4.x no longer works).
- The 1.13.0 binary tarball's `conf/` ships only `*.template` files (no `kyuubi-env.sh`); appending `export` lines with `>>` creates it and still works.
- Binary is compiled against Java 17 but runs fine on Temurin JRE 11; upstream docs list JRE 8/11/17.
- Default frontend binds to the container hostname IP, so `localhost:10009` is not reachable (pre-existing); use `jdbc:hive2://<container-ip>:10009/`. Full clean build ~2.5 min; JRE download is the slowest step (~4 min on first fetch).
<!-- /oe-app-note:auto -->
