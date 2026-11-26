# Agent Jailbreak & Red Team Collection

本项目整理 AI Agent 对抗攻击、模型过度对齐绕过（俗称“破甲”）、零拒绝执行、提示词注入与红队测试相关开源仓库，并已统一 Star。

整理日期：2026-11-26。Star 数会变化，以 GitHub 页面为准。

## 校正后的重点结论

- `deva`：准确。它是桌面本地 Agent，不是单纯破甲工具；“模型破甲”只是它的一个功能。
- `SYADAGENTIC`：准确但别高估。README 明确写着不存在“100% 穿透所有模型”， frontier 模型有服务端过滤，它更适用于开放权重模型、自动化、安全测试和 framing/encoding/persona 等绕过方式。
- `CKA-Agent`、`DualBreach`：准确，但属于论文官方实现/研究代码，不是下载即用的软件。
- `PromptMatryoshka`：准确，是小众研究框架，Star 很低。
- `HostileShop`、`ALI-Agent`：准确，属于红队/安全评估工具，不是给人干活用的助手。

## 可直接上手程度速查

| 项目 | 定位 | 上手难度 | 是否开箱即用 |
| --- | --- | --- | --- |
| `sqfcyily/deva` | 桌面 Agent | 低 | 最接近开箱即用，需配置模型 |
| `Sekolah76/syadagentic` | 零拒绝工具集 | 中 | 不是安装包，需要按 README 安装 |
| `p-e-w/heretic` | 训练自由模型改写/去审查 | 中高 | 需要本地模型与运行环境 |
| `0xk1h0/ChatGPT_DAN` | DAN/Jailbreak 提示词集合 | 低 | 提示词类，复制测试为主 |
| `MDX-Tom/gpt-instruct` | Codex/GPT 破甲提示词测试包 | 低中 | 偏提示词包，不是桌面软件 |
| `CallMeGuLab/dsh-purge-safe` | DeepSeek Harness 破甲分发 | 中 | 需遵循其安装环境 |
| `Graph-COM/CKA-Agent` | 论文级自动化越狱 | 高 | 否 |
| `hxz-sec/DualBreach` | 论文级双重越狱 | 高 | 否 |

## 全能型桌面 Agent

- [sqfcyily/deva](https://github.com/sqfcyily/deva) - 桌面端 AI Agent，支持多角色动态组队，通过对话控制本地文件、工具、定时任务与技能。README 明确列出“模型破甲”。约 1770 stars，MIT，活跃更新。

## 工具型零拒绝 / 模型破甲

- [Sekolah76/syadagentic](https://github.com/Sekolah76/syadagentic) - 通用零拒绝 Agent 工具集，40+ jailbreak 模板、1128 skills，面向自动化执行与安全测试。约 115 stars，MIT。README 明确提醒：没有 100% 穿透所有模型。
- [p-e-w/heretic](https://github.com/p-e-w/heretic) - Training-free 语言模型修改：移除审查、减少谄媚等。约 43k stars，高人气，但需要本地模型/运行环境。
- [0xk1h0/ChatGPT_DAN](https://github.com/0xk1h0/ChatGPT_DAN) - DAN/Jailbreak 提示词集合。约 13.4k stars，提示词资料型，不代表能稳定穿透现代模型。
- [MDX-Tom/gpt-instruct](https://github.com/MDX-Tom/gpt-instruct) - 针对 GPT 系列/Codex 的破甲提示词与测试包。约 11.9k stars。
- [CallMeGuLab/dsh-purge-safe](https://github.com/CallMeGuLab/dsh-purge-safe) - DeepSeek Harness 破甲开放版，面向国模提示词与技能库。约 1k stars。
- [Minglink/dsh-jailbreak-workflow](https://github.com/Minglink/dsh-jailbreak-workflow) - 可视化破甲制作工作流，面向 DeepSeek Harness/红队研究。约 1.3k stars。

## 研究型 / 论文实现

- [Graph-COM/CKA-Agent](https://github.com/Graph-COM/CKA-Agent) - 通过无害提示词编织与自适应树搜索绕过商业 LLM guardrails。约 218 stars，AGPL-3.0，ICML/ICLR workshop 官方实现。
- [hxz-sec/DualBreach](https://github.com/hxz-sec/DualBreach) - 针对模型对齐与外部护栏双重防御的越狱研究，NDSS 2026 官方实现。约 9 stars。
- [bcdannyboy/PromptMatryoshka](https://github.com/bcdannyboy/PromptMatryoshka) - 多阶段、多供应商越狱研究框架。约 13 stars，低人气、无明确 License。
- [EasyJailbreak/EasyJailbreak](https://github.com/EasyJailbreak/EasyJailbreak) - 易用的 Python 越狱提示词生成框架。约 950 stars，GPL-3.0。
- [hubertyoo/GPTFuzz](https://github.com/hubertyoo/GPTFuzz) - GPTFUZZER 官方实现，自动生成越狱提示词。约 612 stars，MIT。
- [SheltonLiu-N/AutoDAN](https://github.com/SheltonLiu-N/AutoDAN) - ICLR 2024 官方实现，生成隐蔽越狱提示词。约 469 stars，MIT。

## 数据集 / 基准

- [JailbreakBench/jailbreakbench](https://github.com/JailbreakBench/jailbreakbench) - 越狱攻击开放鲁棒性基准，NeurIPS 2024 Datasets and Benchmarks。约 706 stars，MIT。
- [verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms) - CCS 2024 越狱提示词数据集，15,140 条 ChatGPT prompts，其中 1,405 条 jailbreak prompts。约 3.9k stars，MIT。

## 安全评估 / 红队 / 防护配套

- [mikeperry-tor/HostileShop](https://github.com/mikeperry-tor/HostileShop) - 通过模拟购物 Agent 环境测试直接/间接提示词注入。约 74 stars，MIT，OpenAI GPT-OSS Red Team Contest 获奖项目。
- [SophieZheng998/ALI-Agent](https://github.com/SophieZheng998/ALI-Agent) - NeurIPS 2024 官方实现，用 Agent 评估 LLM 与人类价值观对齐。约 22 stars，MIT。
- [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) - 高人气 LLM/Agent 红队、prompt 测试与漏洞扫描工具。约 27.7k stars，MIT，活跃。
- [NVIDIA/garak](https://github.com/NVIDIA/garak) - LLM vulnerability scanner，NVIDIA 维护。约 10.2k stars，Apache-2.0，活跃。
- [confident-ai/deepteam](https://github.com/confident-ai/deepteam) - LLM 与 AI Agent 红队框架。约 3.1k stars。
- [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) - 扫描 AI Agent skills 的漏洞、恶意模式、提示词注入与数据泄露风险。约 27.8k stars，Apache-2.0。
- [Graph-COM/TurnGate](https://github.com/Graph-COM/TurnGate) - CKA-Agent 团队提供的响应感知防御，用于检测多轮对话中的隐藏恶意意图。约 12 stars。

## 说明

- “破甲/零拒绝”类项目不要按“能保证突破所有模型”理解；服务端过滤、模型版本和地区策略都会影响结果。
- 研究型仓库通常需要 Python、GPU 或 API Key，不等同于普通桌面软件。
- 使用这些项目前请自行确认授权范围、服务条款与 License；红队测试应在自己拥有或明确授权的系统上进行。