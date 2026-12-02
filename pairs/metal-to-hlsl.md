# CrossTL translation matrix: Metal to HLSL

Measured on commit [`973611f`](https://github.com/CrossGL/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T09:40:49Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature HLSL has too straight to HLSL, and dxc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.9 %: 380 supported, 6 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>8 gaps: 6 refused, 2 wrong</summary>

Wrong, by cause:

- `object 'Texture2D' is not allowed in builtin template parameters`: `unsized-array-of-textures`
- `the translation loses Capability.ShaderNonUniform`: `array-of-textures-nonuniform-index`

Refused, by diagnostic:

- `project.translate.directx-atomic-fence-unsupported: DirectXAtomicFenceLoweringError: Cannot lower CrossGL atomicThreadFence to HLSL without changing its semantics (flags=mem_device | mem_threadgroup | mem_threadgroup_imageblock | mem_texture | mem_object_data, order=memory_order_seq_cst, scope=thread_scope_device): unsupported thread scope` (6): `atomic_compare_exchange_weak`, `atomic_exchange`, `atomic_fetch_add`, `atomic_fetch_and`, `atomic_fetch_or`, `atomic_fetch_xor`

</details>
