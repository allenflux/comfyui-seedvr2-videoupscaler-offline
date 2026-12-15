# SeedVR2 Video Upscaler · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### SEEDVR2

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SeedVR2 (Down)Load DiT Model](ports-01.md#node-1) | `SeedVR2LoadDiTModel` | 2 / 6 | `SEEDVR2_DIT` |
| [SeedVR2 (Down)Load VAE Model](ports-01.md#node-2) | `SeedVR2LoadVAEModel` | 2 / 10 | `SEEDVR2_VAE` |
| [SeedVR2 Torch Compile Settings](ports-01.md#node-3) | `SeedVR2TorchCompileSettings` | 6 / 0 | `TORCH_COMPILE_ARGS` |
| [SeedVR2 Video Upscaler (v2.5.24)](ports-01.md#node-4) | `SeedVR2VideoUpscaler` | 9 / 6 | `IMAGE` |
