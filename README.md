<div align="center">

# 李沛霖 · lplalbert 👋

**博士生 @ 华中科技大学 计算机与人工智能学院**  
数字水印 / 隐写 · Agent 系统工程 · 数据工程与 LLM 基础设施

[![GitHub](https://img.shields.io/badge/GitHub-lplalbert-181717?style=for-the-badge&logo=github)](https://github.com/lplalbert)
[![Blog](https://img.shields.io/badge/Blog-lplalbert.github.io-0078D4?style=for-the-badge&logo=rss)](https://lplalbert.github.io)
[![GitCode](https://img.shields.io/badge/GitCode-lplalbert-F54C2B?style=for-the-badge)](https://gitcode.com/lplalbert)

</div>

---

## 🧭 我在做什么

| 方向 | 关注点 |
| --- | --- |
| **数字水印与隐写** | 频域 / 空间域嵌入、鲁棒性攻击评测、水印定位与提取、屏摄水印 |
| **Agent 系统工程** | 多 Agent 协作编排、GUI Agent、安全闸门与全链路审计、证据可追溯 |
| **数据工程与 LLM 基建** | 大规模数据入库与审计、事件级验证、可复现评测、推理服务调优 |

## 📌 精选项目

### 🤖 Agent 系统与工具链

- **[life-agent](https://github.com/lplalbert/life-agent)** — Android GUI Agent：截图 + 控件树感知 → LLM 决策 → 安全闸门 → 执行；消费类操作强制确认，每步留痕可回溯。研究侧包含 Provenance Gate、受控 A/B 与配对符号检验 + 聚类 bootstrap。
- **[ai-video-pipeline](https://github.com/lplalbert/ai-video-pipeline)** — AI 视频生产流水线（选题→文案→配音→素材→成片→投稿），含故障注入、盲评一致性、四臂对照与种子冻结。
- **[claude-codex-bridge](https://github.com/lplalbert/claude-codex-bridge)** / **[deepseekhermes-codex-bridge](https://github.com/lplalbert/deepseekhermes-codex-bridge)** — 把 Codex 接入 Claude Code / DeepSeek Harness 的桥接工具，支持远程服务器探测与 `ask_codex` / `codex_review` 工作流。
- **[model-agent](https://gitcode.com/lplalbert/model-agent)** — 模型服务与 Agent 编排实验（GitCode）。

### 💧 水印、隐写与视觉安全

- **[dx_overlay_code](https://github.com/lplalbert/dx_overlay_code)** / **[fftmask](https://github.com/lplalbert/fftmask)** / **[inrsteg](https://github.com/lplalbert/inrsteg)** — RS(15,5) 编码 ID 水印、FFT 频域 60bit 嵌入解码（YCrCb）、高分辨率抗裁剪缩放鲁棒水印。
- **[scw-research](https://github.com/lplalbert/scw-research)** — 屏摄水印：物理退化模块 + benchmark（GitHub / GitCode 同步）。
- **[webSmartMark](https://github.com/lplalbert/webSmartMark)** — Web 端智能水印，解码零位锚定排序。

### 🧠 LLM 训练、推理与复现

- **[npu_kernel](https://github.com/lplalbert/npu_kernel)** — NPU 算子内核实验（C++）。
- **[AReaL](https://github.com/lplalbert/AReaL)** / **[AReno](https://github.com/inclusionAI/AReno)** — RL post-training 工具链与异步策略训练。
- **[ling-cookbook](https://github.com/lplalbert/ling-cookbook)** / **[self-llm](https://github.com/lplalbert/self-llm)** / **[mlx-lm](https://github.com/lplalbert/mlx-lm)** — Ling 模型 MLX 量化、QLoRA 微调与修复、模型教程与代码复现。
- **[hugegraph-ai](https://github.com/lplalbert/hugegraph-ai)** — HugeGraph 与 LLM / GraphRAG 集成。
- 其他复现：`generative-models`、`pix2pixHD`、`Mask_RCNN`、`maskrcnn`。

### ✍️ 字体、数据与小工具

- **[MizigeFontGen](https://github.com/lplalbert/MizigeFontGen)** / **[font_score](https://github.com/lplalbert/font_score)** — 米字格手写字体生成（MIT）与字帖 OCR → 字符评分流水线。
- **[regular-script](https://github.com/lplalbert/regular-script)** — 柳公权楷书 64×64 汉字数据集与笔画标准。
- **[maj](https://github.com/lplalbert/maj)** / **[maj_server](https://github.com/lplalbert/maj_server)** — 麻将拍照识别与番符点数结算（Flutter + Python）。
- **[Zotero_plugin](https://github.com/lplalbert/Zotero_plugin)** / **[tools_label](https://github.com/lplalbert/tools_label)** / **[auto_sign](https://github.com/lplalbert/auto_sign)** / **[my_blog](https://github.com/lplalbert/my_blog)** — Zotero 7 插件、YOLO 标注工具、校园打卡自动化、Django 博客。

## 🤝 开源贡献

> 累计 **33 个 PR**，覆盖 12+ 个上游仓库（数据截至 2026-12）。

| 上游仓库 | 代表 PR | 进展 |
| --- | --- | --- |
| [apache/hugegraph-ai](https://github.com/apache/hugegraph-ai) | #412–#425 | 向量检索阈值契约、流式生成契约、Graph 装载保真、PromptConfig 运行时解析、测试修复；#413/#417/#418/#423/#425 已合并 |
| [inclusionAI/AReno](https://github.com/inclusionAI/AReno) | #667/#668/#672/#675/#679/#680 | 异步策略训练器、OpenAI SSE 流式、混合 PEFT RL、GaLore AdamW、rollout 接口 |
| [inclusionAI/ling-cookbook](https://github.com/inclusionAI/ling-cookbook) | #18/#19 | Ling MLX 微调配方、工具参数类型与数值边界校验 |
| [inclusionAI/Avernet](https://github.com/inclusionAI/Avernet) | #3970 | MLX Ling undercover player 配方 |
| [antvis/G2Plot](https://github.com/antvis/G2Plot) | #3943/#3944 | v3 径向条形图、SaaS 转化复合场景 |
| [areal-project/AReaL](https://github.com/areal-project/AReaL) | #1999 | 数据集列校验与 CPU-only 镜像测试 |
| [ml-explore/mlx-lm](https://github.com/ml-explore/mlx-lm) | #2058 | bailing_moe_v3 MLA 路径反量化修复 |
| [datawhalechina/self-llm](https://github.com/datawhalechina/self-llm) | #540 | Ling-3.0-tiny：MLX 量化 + QLoRA 微调 |
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | #18376 | 收录 bridge 项目（已合并） |
| [happyfox-dot/webSmartMark](https://github.com/happyfox-dot/webSmartMark) | #3 | 水印解码零位锚定排序（已合并） |

## 📊 数据快照

- **GitHub**：43 个公开仓库 + 3 个私有仓库，33 个 PR
- **GitCode**：[lplalbert](https://gitcode.com/lplalbert) 下 6 个公开仓库，认证后共 11 个（含昇腾 JEV / GEV 决策服务调优等私有项目）
- 主要语言：`Python` `C/C++` `TypeScript` `Dart/Flutter` `JavaScript` `HTML` `Shell` `Jupyter Notebook`
- 工具与实践：PyTorch · FastAPI · Django · SQLite · Android/ADB · vLLM-Ascend

---

## 📝 技术博客

- [一次"黑屏重启"的硬核排查：从系统日志到 GPU 限功耗](https://lplalbert.github.io/posts/gpu-power-off-debug.html) — 用事件日志、HWiNFO 传感器与 OCCT 压测定位 GPU 电流尖峰，软件限功耗零成本解决（2026-12-01）

---

<div align="center">

*结论必须带证据引用，失败必须可定位、可复现。*

</div>
