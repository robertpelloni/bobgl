# bobgl

**bobgl — the standalone graphics library of the BDK family.**

Status: **STAGING (2026-12-18)** — created under Robert's Dec 18, 2026 ruling
that bobgl **stands alone**: it is its own member of the family and is NOT
folded into bobgfx (2D rendering / image stack) or bobgpu (GPU compute /
shader stack). Reference submodules + builder prompt only; no build cycles
(per the standing BDK staging rule).

Where bobgpu covers the Vulkan/wgpu line and bobgfx the 2D/image line, bobgl
covers the **OpenGL-lineage graphics layer**: API specification and headers,
GL loading, windowing/context, and the Mesa implementation line — the
ingredient set from which bobgl will eventually be combined.

## Reference submodules (`refs/`)

| Path | Source | Pin |
|---|---|---|
| refs/glad | Dav1dde/glad | 77b3de37c6ab0bb4ceec49927e1fc8b30634f7a6 |
| refs/opengl-registry | KhronosGroup/OpenGL-Registry | 6af574a14089ccfee87efe230ebcdd8742859813 |
| refs/glfw | glfw/glfw | 92dcf4ce74f2e2554a98fea09be7c705c17daa5a |
| refs/mesa | gitlab.freedesktop.org/mesa/mesa | d2f5f1ee1ecbc67a38ae11231d993c22c271adf3 |

All pins verified against live upstream HEADs at staging time (Dec 18, 2026).
