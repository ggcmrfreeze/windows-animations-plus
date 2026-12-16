# Renderer benchmarks

**EN** · [RU](BENCHMARKS.ru.md) · [English README](README.en.md)

ReDrag measured the original Windows Animations CPU renderer from 1.2.0 against optimized CPU and warmed GPU development builds of 1.3.0. See the [upstream summary](https://github.com/redrag2105/windhawk-windows-animations-preview/blob/windows-animations-v1.3.0/windows-animations-1.3.0-benchmarks.md#summary) for the aggregate results. The historical comparison informed the hybrid policy in 1.3.1.

## Test setup

Windows 11 Pro build 26200, Windhawk 1.7.3, Intel Core i7-13620H, 15.6 GiB RAM. The system had an Intel UHD Graphics adapter and an NVIDIA RTX 4050 Laptop GPU. The mod used the Intel adapter. The display ran at 1920 × 1200, 125% scaling and 165 Hz, with Windows in Balanced power mode.

## How to read the results

- The main comparison uses a controlled test host. The report lists Microsoft Photos validation separately.
- Samples with reversals are dropped. Each workload skips two clean runs for warm-up and keeps up to ten runs per renderer.
- Frame cost measures rendering and presentation submission on the animation thread. Coverage is the share of refresh opportunities actually presented during the effect, capped at 100%.
- Minimize and restore runs use the taskbar. App launch, Alt+Tab and Win+D were outside the comparison.

These measurements describe the upstream builds on one system. [Original report with per-effect results and validation data](https://github.com/redrag2105/windhawk-windows-animations-preview/blob/windows-animations-v1.3.0/windows-animations-1.3.0-benchmarks.md)
