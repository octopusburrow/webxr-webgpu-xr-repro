# three.js WebGPU XR pose-drift repro (desktop PCVR)

Minimal repro for velocity-proportional pose drift ("world crawl") in immersive-vr
sessions rendered by `WebGPURenderer` on desktop PCVR (SteamVR/OpenXR), three r185.

**Chrome flags required:** `#webxr-projection-layers`, `#webxr-webgpu-binding`, `#webxr-incubations`

- Live: https://raw.githack.com/octopusburrow/webxr-webgpu-xr-repro/main/index.html
- WebGL control (stable on same scene): append `?webgl=1`

Frame-cadence instrumentation logs `[timing]` lines to the console every 3s while presenting.
Observed on our hardware: locked 11.1ms median / 11.1ms p95 (90 Hz) while drift is visible.
