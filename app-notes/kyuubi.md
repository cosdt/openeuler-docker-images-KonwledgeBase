<!-- oe-app-note:auto:1.13.0/24.03-lts-sp4 -->
## 自动沉淀：1.13.0 / 24.03-lts-sp4

## Kyuubi healthcheck pitfall

- Port `10009` is the Thrift binary frontend and by default binds to the container hostname, not `localhost`; `curl -f http://localhost:10009/` can never succeed. Do not use an HTTP curl probe on 10009.
- The reliable liveness/readiness check is the upstream `/opt/kyuubi/bin/kyuubi status` (returns 0 while the server pid is alive, <0.1s). Use it for `HEALTHCHECK`.
- Kyuubi's REST frontend listens on `10099` (bound to hostname) and the Prometheus metrics HTTP server on `0.0.0.0:10019` (`/metrics` returns 200); these are alternatives but `kyuubi status` is the simplest and most stable.
- The harness considers the container ready only when the image `HEALTHCHECK` reports `healthy`, so a broken probe fails the whole runtime stage even if the server started fine.
<!-- /oe-app-note:auto -->
