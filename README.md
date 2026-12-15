# SeedVR2 Video Upscaler

简体中文 · [English](README.en.md)

## 简介

用 SeedVR2 对视频帧进行超分辨率处理。

**主要功能**

- 编码与解码可分别设置分块尺寸和重叠范围
- 支持调整批次大小、时间重叠和颜色校正
- 扩散模型与 VAE 可分别设置缓存和卸载设备

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>提升视频帧分辨率</summary>

分别加载扩散模型和编解码器，将待放大的视频帧接入超分辨率节点。设定目标分辨率后，可以用同一段素材比较不同编译设置下的处理耗时。

相关节点　[SeedVR2 (Down)Load DiT Model](docs-cn/ports-01.md#node-1) · [SeedVR2 (Down)Load VAE Model](docs-cn/ports-01.md#node-2) · [SeedVR2 Video Upscaler (v2.5.24)](docs-cn/ports-01.md#node-4)

![提升视频帧分辨率](docs-cn/art/workflow.svg)

![SeedVR2 (Down)Load DiT Model 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>配置静态编译选项</summary>

生成默认模式的编译配置，关闭 `fullgraph` 和 `dynamic`，将缓存上限设为 `64`。

示例节点　[SeedVR2 Torch Compile Settings](docs-cn/ports-01.md#node-3)

![配置静态编译选项](docs-cn/art/node-003.svg)

</details>

## ComfyUI 工作流

[配置静态编译选项 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/089-seedvr-compile-options.json)

预览文本应包含 `inductor`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-seedvr2-videoupscaler-offline@2.5.28 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `SeedVR2 Video Upscaler (v2.5.24)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
