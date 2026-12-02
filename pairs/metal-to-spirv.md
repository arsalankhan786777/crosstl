# CrossTL translation matrix: Metal to SPIR-V

Measured on commit [`973611f`](https://github.com/CrossGL/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T09:40:49Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 94.7 %: 413 supported, 18 refused, 5 wrong, 0 untested.

## Gaps

<details>
<summary>23 gaps: 18 refused, 5 wrong</summary>

Wrong, by cause:

- `the translation loses ExecutionMode.PixelInterlockOrderedEXT, Capability.FragmentShaderPixelInterlockEXT, OpBeginInvocationInterlockEXT` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `the translation calls no NMax and tests no operand for NaN`: `max3`
- `the translation calls no NMin and tests no operand for NaN`: `min3`
- `the translation loses Capability.ShaderNonUniform`: `array-of-textures-nonuniform-index`

Refused, by diagnostic:

- `project.translate.vulkan-atomic-fence-unsupported: SPIRVAtomicFenceLoweringError: Cannot lower CrossGL atomicThreadFence to Vulkan SPIR-V without changing its semantics (flags=mem_device | mem_threadgroup | mem_threadgroup_imageblock | mem_texture | mem_object_data, order=memory_order_seq_cst, scope=thread_scope_device): atomic fence lowering deferred` (10): `atomic_compare_exchange_weak`, `atomic_exchange`, `atomic_fetch_add`, `atomic_fetch_and`, `atomic_fetch_max`, `atomic_fetch_min`, `atomic_fetch_or`, `atomic_fetch_xor`, `atomic_max`, `atomic_min`
- `project.translate.unsupported-feature: UnsupportedSPIRVFeatureError: SPIR-V requires a concrete fixed-array extent for local variable t; could not resolve 'N'`: `constant-array-size`
- `project.translate.vulkan-builtin-unsupported: SPIRVBuiltinLoweringError: Cannot lower call to 'atomicCompareExchangeWeak' to SPIR-V: it is neither a declared function nor a built-in with a SPIR-V lowering`: `atomic_compare_exchange_weak_explicit`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: Constructor mat2 expected N components but got N (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `buffer-row-major-matrix`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: Constructor mat3x2 expected N components but got N (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `buffer-row-major-non-square`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: atomicMax currently supports only int or uint buffer members (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `atomic_max_explicit`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: atomicMin currently supports only int or uint buffer members (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `atomic_min_explicit`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: Constructor mat2 expected N components but got N; Constructor mat2 expected N components but got N (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `buffer-row-major-array`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: Could not find member tex in Slot_std430_9; Failed to evaluate argument for textureLod; textureLod requires a sampled image operand (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `unsized-array-of-textures`

</details>
