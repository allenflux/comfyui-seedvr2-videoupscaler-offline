# SeedVR2 Video Upscaler · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SeedVR2 (Down)Load DiT Model](#node-1) | `SeedVR2LoadDiTModel` | 2 / 6 | `SEEDVR2_DIT` |
| [SeedVR2 (Down)Load VAE Model](#node-2) | `SeedVR2LoadVAEModel` | 2 / 10 | `SEEDVR2_VAE` |
| [SeedVR2 Torch Compile Settings](#node-3) | `SeedVR2TorchCompileSettings` | 6 / 0 | `TORCH_COMPILE_ARGS` |
| [SeedVR2 Video Upscaler (v2.5.24)](#node-4) | `SeedVR2VideoUpscaler` | 9 / 6 | `IMAGE` |

<a name="node-1"></a>

### SeedVR2 (Down)Load DiT Model

Workflow ID `SeedVR2LoadDiTModel` · Menu `SEEDVR2`

![SeedVR2 (Down)Load DiT Model · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Required | `device` | `COMBO` | Dropdown |
| Optional | `blocks_to_swap` | `INT` | 0 to 36 |
| Optional | `swap_io_components` | `BOOLEAN` | Boolean |
| Optional | `offload_device` | `COMBO` | Dropdown |
| Optional | `cache_model` | `BOOLEAN` | Boolean |
| Optional | `attention_mode` | `COMBO` | Dropdown |
| Optional | `torch_compile_args` | `TORCH_COMPILE_ARGS` | — |
| Output 1 | `SEEDVR2_DIT` | `SEEDVR2_DIT` | — |

<a name="node-2"></a>

### SeedVR2 (Down)Load VAE Model

Workflow ID `SeedVR2LoadVAEModel` · Menu `SEEDVR2`

![SeedVR2 (Down)Load VAE Model · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Required | `device` | `COMBO` | Dropdown |
| Optional | `encode_tiled` | `BOOLEAN` | Boolean |
| Optional | `encode_tile_size` | `INT` | Integer |
| Optional | `encode_tile_overlap` | `INT` | Integer |
| Optional | `decode_tiled` | `BOOLEAN` | Boolean |
| Optional | `decode_tile_size` | `INT` | Integer |
| Optional | `decode_tile_overlap` | `INT` | Integer |
| Optional | `tile_debug` | `COMBO` | Dropdown |
| Optional | `offload_device` | `COMBO` | Dropdown |
| Optional | `cache_model` | `BOOLEAN` | Boolean |
| Optional | `torch_compile_args` | `TORCH_COMPILE_ARGS` | — |
| Output 1 | `SEEDVR2_VAE` | `SEEDVR2_VAE` | — |

<a name="node-3"></a>

### SeedVR2 Torch Compile Settings

Workflow ID `SeedVR2TorchCompileSettings` · Menu `SEEDVR2`

![SeedVR2 Torch Compile Settings · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `backend` | `COMBO` | Dropdown |
| Required | `mode` | `COMBO` | Dropdown |
| Required | `fullgraph` | `BOOLEAN` | Boolean |
| Required | `dynamic` | `BOOLEAN` | Boolean |
| Required | `dynamo_cache_size_limit` | `INT` | 0 to 1024 |
| Required | `dynamo_recompile_limit` | `INT` | 0 to 1024 |
| Output 1 | `TORCH_COMPILE_ARGS` | `TORCH_COMPILE_ARGS` | — |

<a name="node-4"></a>

### SeedVR2 Video Upscaler (v2.5.24)

Workflow ID `SeedVR2VideoUpscaler` · Menu `SEEDVR2`

![SeedVR2 Video Upscaler (v2.5.24) · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `dit` | `SEEDVR2_DIT` | — |
| Required | `vae` | `SEEDVR2_VAE` | — |
| Required | `seed` | `INT` | Integer |
| Required | `resolution` | `INT` | 16 to 16384 |
| Required | `max_resolution` | `INT` | 0 to 16384 |
| Required | `batch_size` | `INT` | 1 to 16384 |
| Required | `uniform_batch_size` | `BOOLEAN` | Boolean |
| Required | `color_correction` | `COMBO` | Dropdown |
| Optional | `temporal_overlap` | `INT` | 0 to 16 |
| Optional | `prepend_frames` | `INT` | 0 to 32 |
| Optional | `input_noise_scale` | `FLOAT` | 0.0 to 1.0 |
| Optional | `latent_noise_scale` | `FLOAT` | 0.0 to 1.0 |
| Optional | `offload_device` | `COMBO` | Dropdown |
| Optional | `enable_debug` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md)
