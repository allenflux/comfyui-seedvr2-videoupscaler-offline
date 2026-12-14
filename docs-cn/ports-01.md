# ComfyUI-SeedVR2\_VideoUpscaler · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SeedVR2 (Down)Load DiT Model](#node-1) | `SeedVR2LoadDiTModel` | 2 / 6 | `SEEDVR2_DIT` |
| [SeedVR2 (Down)Load VAE Model](#node-2) | `SeedVR2LoadVAEModel` | 2 / 10 | `SEEDVR2_VAE` |
| [SeedVR2 Torch Compile Settings](#node-3) | `SeedVR2TorchCompileSettings` | 6 / 0 | `TORCH_COMPILE_ARGS` |
| [SeedVR2 Video Upscaler (v2.5.24)](#node-4) | `SeedVR2VideoUpscaler` | 9 / 6 | `IMAGE` |

<a name="node-1"></a>

### SeedVR2 (Down)Load DiT Model

工作流标识 `SeedVR2LoadDiTModel`　·　菜单 `SEEDVR2`

```mermaid
flowchart LR
    N["SeedVR2 (Down)Load DiT Model"]
    A["model · COMBO<br/>device · COMBO"] -->|必填| N
    B["blocks_to_swap · INT<br/>swap_io_components · BOOLEAN<br/>offload_device · COMBO<br/>cache_model · BOOLEAN<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["SEEDVR2_DIT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 可选 | `blocks_to_swap` | `INT` | 0 ～ 36 |
| 可选 | `swap_io_components` | `BOOLEAN` | 布尔值 |
| 可选 | `offload_device` | `COMBO` | 下拉选项 |
| 可选 | `cache_model` | `BOOLEAN` | 布尔值 |
| 可选 | `attention_mode` | `COMBO` | 下拉选项 |
| 可选 | `torch_compile_args` | `TORCH_COMPILE_ARGS` | — |
| 输出 1 | `SEEDVR2_DIT` | `SEEDVR2_DIT` | — |

<a name="node-2"></a>

### SeedVR2 (Down)Load VAE Model

工作流标识 `SeedVR2LoadVAEModel`　·　菜单 `SEEDVR2`

```mermaid
flowchart LR
    N["SeedVR2 (Down)Load VAE Model"]
    A["model · COMBO<br/>device · COMBO"] -->|必填| N
    B["encode_tiled · BOOLEAN<br/>encode_tile_size · INT<br/>encode_tile_overlap · INT<br/>decode_tiled · BOOLEAN<br/>另有 6 项"] -->|可选| N
    N -->|输出| Z["SEEDVR2_VAE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 可选 | `encode_tiled` | `BOOLEAN` | 布尔值 |
| 可选 | `encode_tile_size` | `INT` | 整数 |
| 可选 | `encode_tile_overlap` | `INT` | 整数 |
| 可选 | `decode_tiled` | `BOOLEAN` | 布尔值 |
| 可选 | `decode_tile_size` | `INT` | 整数 |
| 可选 | `decode_tile_overlap` | `INT` | 整数 |
| 可选 | `tile_debug` | `COMBO` | 下拉选项 |
| 可选 | `offload_device` | `COMBO` | 下拉选项 |
| 可选 | `cache_model` | `BOOLEAN` | 布尔值 |
| 可选 | `torch_compile_args` | `TORCH_COMPILE_ARGS` | — |
| 输出 1 | `SEEDVR2_VAE` | `SEEDVR2_VAE` | — |

<a name="node-3"></a>

### SeedVR2 Torch Compile Settings

工作流标识 `SeedVR2TorchCompileSettings`　·　菜单 `SEEDVR2`

```mermaid
flowchart LR
    N["SeedVR2 Torch Compile Settings"]
    A["backend · COMBO<br/>mode · COMBO<br/>fullgraph · BOOLEAN<br/>dynamic · BOOLEAN<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["TORCH_COMPILE_ARGS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `backend` | `COMBO` | 下拉选项 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `fullgraph` | `BOOLEAN` | 布尔值 |
| 必填 | `dynamic` | `BOOLEAN` | 布尔值 |
| 必填 | `dynamo_cache_size_limit` | `INT` | 0 ～ 1024 |
| 必填 | `dynamo_recompile_limit` | `INT` | 0 ～ 1024 |
| 输出 1 | `TORCH_COMPILE_ARGS` | `TORCH_COMPILE_ARGS` | — |

<a name="node-4"></a>

### SeedVR2 Video Upscaler (v2.5.24)

工作流标识 `SeedVR2VideoUpscaler`　·　菜单 `SEEDVR2`

```mermaid
flowchart LR
    N["SeedVR2 Video Upscaler (v2.5.24)"]
    A["image · IMAGE<br/>dit · SEEDVR2_DIT<br/>vae · SEEDVR2_VAE<br/>seed · INT<br/>另有 5 项"] -->|必填| N
    B["temporal_overlap · INT<br/>prepend_frames · INT<br/>input_noise_scale · FLOAT<br/>latent_noise_scale · FLOAT<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `dit` | `SEEDVR2_DIT` | — |
| 必填 | `vae` | `SEEDVR2_VAE` | — |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `resolution` | `INT` | 16 ～ 16384 |
| 必填 | `max_resolution` | `INT` | 0 ～ 16384 |
| 必填 | `batch_size` | `INT` | 1 ～ 16384 |
| 必填 | `uniform_batch_size` | `BOOLEAN` | 布尔值 |
| 必填 | `color_correction` | `COMBO` | 下拉选项 |
| 可选 | `temporal_overlap` | `INT` | 0 ～ 16 |
| 可选 | `prepend_frames` | `INT` | 0 ～ 32 |
| 可选 | `input_noise_scale` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `latent_noise_scale` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `offload_device` | `COMBO` | 下拉选项 |
| 可选 | `enable_debug` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)
