# llmfit：一句命令看你的电脑能跑哪个大模型

> 原项目：[AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)，作者 Alex Jones，MIT 协议。
> 本教程是实测经验分享，项目版权归原作者所有。实测于 2026-12-13，版本 llmfit 1.1.23，环境为 Linux x86_64、无 GPU 的云主机（4 核 / 约 8GB 内存）；Windows / macOS 安装命令来自官方 README，未在本机验证。

## 它解决什么问题

想在自己电脑上跑本地大模型（Ollama、llama.cpp、LM Studio 等），最头疼的是：**我的显卡/内存到底能跑多大的模型、用什么量化、速度大概多少？** 下载几十 GB 权重才发现跑不动，是最常见的坑。

llmfit 自动检测你的 RAM、CPU、GPU（NVIDIA / AMD / Apple Silicon），把模型库里上万个模型按「适配度、预估速度、质量」打分排序，一句命令给出推荐，不用先下载任何模型。

2026-12-13 实测时该项目约 39,980 Star，登上 GitHub Trending 日榜（当日 +193）。用中文关键词「llmfit 教程/部署」搜索，结果只有官方仓库和 PyPI 页面，暂无中文教程。

## 安装（任选一种）

### 方式一：uv / pip（实测通过）

```bash
# 有 uv 的推荐免安装直接跑
uvx llmfit

# 或装进虚拟环境
python3 -m venv venv
./venv/bin/pip install llmfit
./venv/bin/llmfit --version   # 实测输出：llmfit 1.1.23
```

### 方式二：官方一键脚本（macOS / Linux，来自 README，未实测）

```bash
curl -fsSL https://llmfit.axjns.dev/install.sh | sh
```

### 方式三：Windows（来自 README，未实测）

```powershell
winget install --exact --id AlexsJones.llmfit
# 或 scoop install llmfit
```

### 方式四：Docker（来自 README，未实测）

```bash
docker run --rm ghcr.io/alexsjones/llmfit
```

## 三个最常用命令（实测）

### 1. 看它检测到你的什么硬件

```bash
llmfit system
```

实测输出（无 GPU 云主机）：

```text
=== System Specifications ===
CPU: AMD EPYC 9D25 126-Core Processor (4 cores)
Total RAM: 7.81 GB
Available RAM: 1.35 GB
RAM Bandwidth: ~64 GB/s (measured)
Backend: CPU (x86)
GPU: Not detected
```

先跑这一步确认检测对不对；检测错了，后面推荐全错。

### 2. 看适配表（人看的表格版）

```bash
llmfit fit
```

会列出兼容模型表：状态（Perfect/Good 等）、模型名、参数量、综合分、预估 tok/s、推荐量化、运行方式（GPU/CPU）、显存占用比例、可用上下文长度。

**买显卡前模拟**：还没买卡、或想给另一台机器选模型，可以手动指定硬件参数。实测模拟「32GB 内存 + 16GB 显存」：

```bash
llmfit --ram 32G --memory 16G fit
```

实测结果：找到 16,858 个兼容模型，榜首一带是 8B 级模型（如 DeepSeek-R1-0528-Qwen3-8B，Q8_0 量化，预估约 21.5 tok/s，显存占用约 63.9%）。这说明 16GB 显存跑 8B 模型很宽裕，冲 14B/32B 要换更低量化——这类判断正是 llmfit 的价值。

### 3. 拿推荐清单（JSON 版，适合喂给脚本/AI）

```bash
llmfit recommend --use-case coding
```

注意：`recommend` 默认输出 JSON（不是表格），包含每个模型的最佳量化、预估速度、所需内存、GGUF 下载源等字段。实测在本机（可用内存仅约 1.35GB）它老实地只推荐了 80M 的小模型，并注明「No GPU -- inference will be slow」，没有乱推大模型。

模拟 16GB 内存 + 8GB 显存：

```bash
llmfit --ram 16G --memory 8G recommend
```

实测榜首为 8B 级推理模型（NVFP4 量化，预估约 31.6 tok/s，约需 6.27GB）。

## 实测踩到的坑

1. **不要用 `pip install --target` 装**：实测用 `--target ./pkg` 安装后运行直接报错 `llmfit.BinaryNotFoundError: llmfit binary not found at /usr/local/bin/llmfit`。它本质是 Rust 二进制，pip 包只是个启动器，必须正常装进虚拟环境或系统环境，启动器才能找到二进制。
2. **速度是估算不是实测**：输出里明确标了 `estimate_confidence: estimated`，tok/s 仅供横向比较，别当承诺值；上下文长度默认按 8192 token 估算内存，可用 `--max-context` 改。
3. **`search` 结果噪声大**：实测 `llmfit search Qwen3` 返回 3,254 个模型，前排混着大量无评分的小众微调版。选模型优先看 `fit` 的排序和官方/知名发布者（如 deepseek-ai、unsloth），不要只看 search 顺序。
4. **下载模型走 HuggingFace**：llmfit 有 `download` 子命令下 GGUF 权重，国内网络可能连不上或很慢（本次未实测下载）。连不上时可以只用它做选型，权重再用国内镜像手动下，配合 Ollama/llama.cpp 使用。

## 适合谁 / 不适合谁

- 适合：想本地跑大模型、纠结选多大的模型/要不要升级显卡的人；给别人配机器前先模拟一遍。
- 不适合：它只做「选型和估算」，不负责聊天界面；跑模型本身还是要用 Ollama、llama.cpp、LM Studio 等运行时。

## 一句话总结

先 `llmfit system` 确认硬件检测，再 `llmfit fit` 看排序，买卡前用 `--ram/--memory` 模拟——三步避免「下载几十 GB 才发现跑不动」。
