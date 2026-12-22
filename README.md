<p align="center">
  <a href="https://github.com/ajkw7?tab=repositories">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/panel-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/panel-light.svg">
      <img alt="ajkw7 profile panel" src="assets/panel-dark.svg" width="100%">
    </picture>
  </a>
</p>

## Live Demos (Click in 5 Seconds)

| Demo | Stack | Description |
| --- | --- | --- |
| [**3D Data Explorer**](https://ajkw7.github.io/3d-data-explorer/) | Rust · `wgpu` · `iced` · WASM | Zero-install WebAssembly / WebGPU 3D compass graph viewer |
| [**Vanta CIP**](https://ajkw7.github.io/vanta-cip/) | React · TypeScript · X.509/PQC | Read-only cryptographic posture, trust graph & ML-DSA dashboard |
| [**Status Portal**](https://ajkw7.github.io/status-portal/) | Static SPA · 90-Day Uptime | Interactive status page with client-side operator console (`localStorage`) |

## Benchmarks

Measured locally on Windows `x86_64` with release builds. Each project links to its full results and method.

| Project | Measured | Result |
| --- | --- | --- |
| [**ferrite-llm**](https://github.com/ajkw7/ferrite-llm/blob/master/BENCHMARKS.md) | AVX2 kernels vs its own scalar code; prefix cache on vs off | `Q8_0` 2048×2048 matvec: `0.386 ms`, **7.81x** faster (`11.59 GB/s`); shared-prefix workload **4.62x** faster |
| [**sable-sql (`sable-kv`)**](https://github.com/ajkw7/sable-kv/blob/master/BENCHMARKS.md) | Embedded SQL engine on `sable-kv` | Primary key lookup p50 **`8.6 µs`** (`106,797 qps`); 5,500-row insert `37.2 ms`; joins are the weak spot |
| [**aegis-proxy**](https://github.com/ajkw7/aegis-proxy/blob/master/BENCHMARKS.md) | HTTP/1.1 keep-alive over loopback, 32 connections | **`13,757 RPS`**, p50 `1.979 ms`, p99 `5.766 ms`, 0 errors (without the proxy: `31,745 RPS`) |
