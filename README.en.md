# PlagueKind Sparse

[简体中文](README.md) · English

## About

Apply block-sparse attention to MiniMax H3. Configure sparsity, block size, and the number of final steps that use dense attention.

**Features**

- Set the sparsity ratio, block size, and minimum sequence length
- Reserve the final steps for dense attention with `dense_last_steps`
- Keep the audio path intact with `protect_audio`

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Configure sparse attention for video sampling</summary>

Nodes · [H3 SLA Attention](#node-1)

![Configure sparse attention for video sampling (Chinese diagram)](docs-cn/art/workflow.svg)

![H3 SLA Attention wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [H3 SLA Attention](#node-1).

1. Connect the video model.
2. Set sparsity and block size.
3. Choose final dense steps.
4. Sample with the modified model.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-plaguekind-nodes-only-sparse-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `H3 SLA Attention`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>H3 SLA Attention</summary>

Workflow ID `H3SLAAttention` · Menu `PlagueKind/model_patches/minimax`

![H3 SLA Attention · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `sparsity_ratio` | `FLOAT` | 0.0 to 0.95 |
| Required | `block_size` | `COMBO` | Dropdown |
| Optional | `min_seq_len` | `INT` | 0 to 1000000 |
| Optional | `dense_last_steps` | `INT` | 0 to 8 |
| Optional | `protect_audio` | `BOOLEAN` | Boolean |
| Optional | `enabled` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
