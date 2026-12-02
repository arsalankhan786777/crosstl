# CrossTL translation matrix: Metal to GLSL

Measured on commit [`973611f`](https://github.com/CrossGL/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T09:40:49Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature GLSL has too straight to GLSL, and glslangValidator checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.3 %: 421 supported, 1 refused, 2 wrong, 3 untested.

## Gaps

<details>
<summary>3 gaps: 1 refused, 2 wrong</summary>

Wrong, by cause:

- `the translation loses Capability.ShaderNonUniform`: `array-of-textures-nonuniform-index`
- `the translation loses OpTypeSampler`: `shared-sampler`

Refused, by diagnostic:

- `project.translate.opengl-lowering-unsupported: OpenGLLoweringRefused: OpenGL cannot lower N construct: storage buffer 'slots': member 'tex' of its element type 'Slot' is the opaque type 'sampler2D', which a GLSL interface block cannot hold (GLSL N.N section N.N.N); declare the resources as an array of textures or samplers instead of a buffer of structures (target ope`: `unsized-array-of-textures`

</details>

<details>
<summary>3 untested: graphics 2, stage 1</summary>

- `Metal sets a patch's partitioning and winding on the render pipeline (MTLRenderPipelineDescriptor's tessellationPartitionMode and tessellationOutputWindingOrder, pow2 and clockwise by default), while GLSL states the spacing and the vertex order only in the evaluation shader's input layout, as equal, fractional even or fractional odd spacing, with no pow2 spacing (GLSL 4.60 and GLSL ES 3.20, secti…` (3): `tessellation-domain-quads`, `tessellation-evaluation`, `tessellation-patch-input`

</details>
