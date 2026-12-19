# bobgl

**bobgl — the standalone graphics library of the BDK family.**

Status: **STAGING (2026-12-18)** — created under Robert's Dec 18, 2026 ruling
that bobgl **stands alone**: it is its own member of the family and is NOT
folded into bobgfx (2D rendering / image stack) or bobgpu (GPU compute /
shader stack). Reference submodules + builder prompt only; no build cycles
(per the standing BDK staging rule).

Where bobgpu covers the Vulkan/wgpu line and bobgfx the 2D/image line, bobgl
covers the **GL-style API layer only** (Robert's refinement ruling, Dec 18,
2026): the API specification/registry and GL loading/bindings — nothing
else. Windowing/context (GLFW) and implementations (Mesa) are OUT of bobgl's
scope; both were in the first staging set and were removed by that ruling
(they remain ordinary upstream projects, simply not bobgl references).

## Reference submodules (`refs/`)

| Path | Source | Pin |
|---|---|---|
| refs/glad | Dav1dde/glad | 77b3de37c6ab0bb4ceec49927e1fc8b30634f7a6 |
| refs/opengl-registry | KhronosGroup/OpenGL-Registry | 6af574a14089ccfee87efe230ebcdd8742859813 |

All pins verified against live upstream HEADs at staging time (Dec 18, 2026).
