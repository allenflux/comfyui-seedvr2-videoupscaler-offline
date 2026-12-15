# SeedVR2 Video Upscaler · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### SEEDVR2

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SeedVR2 (Down)Load DiT Model](ports-01.md#node-1) | `SeedVR2LoadDiTModel` | 2 / 6 | `SEEDVR2_DIT` |
| [SeedVR2 (Down)Load VAE Model](ports-01.md#node-2) | `SeedVR2LoadVAEModel` | 2 / 10 | `SEEDVR2_VAE` |
| [SeedVR2 Torch Compile Settings](ports-01.md#node-3) | `SeedVR2TorchCompileSettings` | 6 / 0 | `TORCH_COMPILE_ARGS` |
| [SeedVR2 Video Upscaler (v2.5.24)](ports-01.md#node-4) | `SeedVR2VideoUpscaler` | 9 / 6 | `IMAGE` |
