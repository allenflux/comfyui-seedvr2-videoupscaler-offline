<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="SeedVR2 Video Upscaler · 提高视频帧分辨率并还原画面细节"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/089-seedvr-compile-options.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

用 SeedVR2 对视频帧进行超分辨率处理。分别加载 DiT 和 VAE 后接入放大节点，可独立配置 Torch 编译选项，便于比较不同运行设置。

## 使用示例

![准备待放大的视频帧 → 加载扩散模型和编解码器 → 设置目标分辨率 → 输出超分辨率视频帧](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **2.5.28**　·　**4** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-seedvr2-videoupscaler-offline@2.5.28 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **SeedVR2 (Down)Load DiT Model**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SeedVR2 (Down)Load DiT Model](docs-cn/ports-01.md#node-1) | `SeedVR2LoadDiTModel` | 2 / 6 | `SEEDVR2_DIT` |
| [SeedVR2 (Down)Load VAE Model](docs-cn/ports-01.md#node-2) | `SeedVR2LoadVAEModel` | 2 / 10 | `SEEDVR2_VAE` |
| [SeedVR2 Torch Compile Settings](docs-cn/ports-01.md#node-3) | `SeedVR2TorchCompileSettings` | 6 / 0 | `TORCH_COMPILE_ARGS` |
| [SeedVR2 Video Upscaler (v2.5.24)](docs-cn/ports-01.md#node-4) | `SeedVR2VideoUpscaler` | 9 / 6 | `IMAGE` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-seedvr2-videoupscaler-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-SeedVR2_VideoUpscaler](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
