# PlagueKind Sparse

简体中文 · [English](README.en.md)

## 简介

为 MiniMax H3 接入分块稀疏注意力。

**主要功能**

- 可调节稀疏比例、块大小和最短序列长度
- 用 `dense_last_steps` 指定末段稠密计算步数
- 可通过 `protect_audio` 保留音频路径的原有计算

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>为视频采样设置稀疏注意力</summary>

相关节点　[H3 SLA Attention](#node-1)

![为视频采样设置稀疏注意力](docs-cn/art/workflow.svg)

![H3 SLA Attention 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [H3 SLA Attention](#node-1)。

给视频生成模型接入分块稀疏注意力。可设置启用所需的最短序列长度，并在最后几步恢复稠密计算，观察细节与采样耗时的变化。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-plaguekind-nodes-only-sparse-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `H3 SLA Attention`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>H3 SLA Attention</summary>

工作流标识 `H3SLAAttention`　·　菜单 `PlagueKind/model_patches/minimax`

![H3 SLA Attention · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `sparsity_ratio` | `FLOAT` | 0.0 ～ 0.95 |
| 必填 | `block_size` | `COMBO` | 下拉选项 |
| 可选 | `min_seq_len` | `INT` | 0 ～ 1000000 |
| 可选 | `dense_last_steps` | `INT` | 0 ～ 8 |
| 可选 | `protect_audio` | `BOOLEAN` | 布尔值 |
| 可选 | `enabled` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-plaguekind-nodes-only-sparse-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-PlagueKind-Nodes-only-sparse](https://github.com/ethanfel/ComfyUI-PlagueKind-Nodes-only-sparse.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
