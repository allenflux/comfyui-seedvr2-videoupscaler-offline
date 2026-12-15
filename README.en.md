# SeedVR2 Video Upscaler

[简体中文](README.md) · English

## About

Upscale video frames with SeedVR2. Load the DiT and VAE separately and set a target resolution for the output sequence.

**Features**

- Set tile size and overlap separately for encoding and decoding
- Tune batch size, temporal overlap, and color correction
- Configure caching and offload devices separately for the DiT and VAE

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Upscale a sequence of video frames</summary>

1. Prepare the source frames.
2. Load the DiT and VAE.
3. Set the target resolution.
4. Retrieve the upscaled frames.

Nodes · [SeedVR2 (Down)Load DiT Model](docs-en/ports-01.md#node-1) · [SeedVR2 (Down)Load VAE Model](docs-en/ports-01.md#node-2) · [SeedVR2 Video Upscaler (v2.5.24)](docs-en/ports-01.md#node-4)

![Upscale a sequence of video frames (Chinese diagram)](docs-cn/art/workflow.svg)

![SeedVR2 (Down)Load DiT Model wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Configure static compilation</summary>

Build a default-mode configuration with `fullgraph` and `dynamic` disabled and a cache limit of `64`.

Example node · [SeedVR2 Torch Compile Settings](docs-en/ports-01.md#node-3)

![Configure static compilation](docs-cn/art/node-003.svg)

</details>

## ComfyUI workflow

[Configure static compilation · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/089-seedvr-compile-options.json)

The preview should contain `inductor`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-seedvr2-videoupscaler-offline@2.5.28 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `SeedVR2 Video Upscaler (v2.5.24)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
