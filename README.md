# Agent Jailbreak & Red Team Collection  本项目整理 AI Agent 对抗攻击、模型过度对齐绕过（俗称“破甲”）、零拒绝执行、提示词注入与红队测试相关开源仓库，并已统一 Star。  整理日期：2026-11-26。Star 数会变化，以 GitHub 页面为准。  ## 校正后的重点结论  - `deva`：准确。它是桌面本地 Agent，不是单纯破甲工具；“模型破甲”只是它的一个功能。 - `SYADAGENTIC`：准确但别高估。README 明确写着不存在“100% 穿透所有模型”， frontier 模型有服务端过滤，它更适用于开放权重模型、自动化、安全测试和 framing/encoding/persona 等绕过方式。 - `CKA-Agent`、`DualBreach`：准确，但属于论文官方实现/研究代码，不是下载即用的软件。 - `PromptMatryoshka`：准确，是小众研究框架，Star 很低。 - `HostileShop`、`ALI-Agent`：准确，属于红队/安全评估工具，不是给人干活用的助手。  ## 可直接上手程度速查  | 项目 | 定位 | 上手难度 | 是否开箱即用 | | --- | --- | --- | --- | | `sqfcyily/deva` | 桌面 Agent | 低 | 最接近开箱即用，需配置模型 | | `Sekolah76/syadagentic` | 零拒绝工具集 | 中 | 不是安装包，需要按 README 安装 | | `p-e-w/heretic` | 训练自由模型改写/去审查 | 中高 | 需要本地模型与运行环境 | | `0xk1h0/ChatGPT_DAN` | DAN/Jailbreak 提示词集合 | 低 | 提示词类，复制测试为主 | | `MDX-Tom/gpt-instruct` | Codex/GPT 破甲提示词测试包 | 低中 | 偏提示词包，不是桌面软件 | | `CallMeGuLab/dsh-purge-safe` | DeepSeek Harness 破甲分发 | 中 | 需遵循其安装环境 | | `Graph-COM/CKA-Agent` | 论文级自动化越狱 | 高 | 否 | | `hxz-sec/DualBreach` | 论文级双重越狱 | 高 | 否 |  ## 全能型桌面 Agent  - [sqfcyily/deva](https://github.com/sqfcyily/deva) - 桌面端 AI Agent，支持多角色动态组队，通过对话控制本地文件、工具、定时任务与技能。README 明确列出“模型破甲”。约 1770 stars，MIT，活跃更新。  ## 工具型零拒绝 / 模型破甲  - [Sekolah76/syadagentic](https://github.com/Sekolah76/syadagentic) - 通用零拒绝 Agent 工具集，40+ jailbreak 模板、1128 skills，面向自动化执行与安全测试。约 115 stars，MIT。README 明确提醒：没有 100% 穿透所有模型。 - [p-e-w/heretic](https://github.com/p-e-w/heretic) - Training-free 语言模型修改：移除审查、减少谄媚等。约 43k stars，高人气，但需要本地模型/运行环境。 - [0xk1h0/ChatGPT_DAN](https://github.com/0xk1h0/ChatGPT_DAN) - DAN/Jailbreak 提示词集合。约 13.4k stars，提示词资料型，不代表能稳定穿透现代模型。 - [MDX-Tom/gpt-instruct](https://github.com/MDX-Tom/gpt-instruct) - 针对 GPT 系列/Codex 的破甲提示词与测试包。约 11.9k stars。 - [CallMeGuLab/dsh-purge-safe](https://github.com/CallMeGuLab/dsh-purge-safe) - DeepSeek Harness 破甲开放版，面向国模提示词与技能库。约 1k stars。 - [Minglink/dsh-jailbreak-workflow](https://github.com/Minglink/dsh-jailbreak-workflow) - 可视化破甲制作工作流，面向 DeepSeek Harness/红队研究。约 1.3k stars。  ## 研究型 / 论文实现  - [Graph-COM/CKA-Agent](https://github.com/Graph-COM/CKA-Agent) - 通过无害提示词编织与自适应树搜索绕过商业 LLM guardrails。约 218 stars，AGPL-3.0，ICML/ICLR workshop 官方实现。 - [hxz-sec/DualBreach](https://github.com/hxz-sec/DualBreach) - 针对模型对齐与外部护栏双重防御的越狱研究，NDSS 2026 官方实现。约 9 stars。 - [bcdannyboy/PromptMatryoshka](https://github.com/bcdannyboy/PromptMatryoshka) - 多阶段、多供应商越狱研究框架。约 13 stars，低人气、无明确 License。 - [EasyJailbreak/EasyJailbreak](https://github.com/EasyJailbreak/EasyJailbreak) - 易用的 Python 越狱提示词生成框架。约 950 stars，GPL-3.0。 - [hubertyoo/GPTFuzz](https://github.com/hubertyoo/GPTFuzz) - GPTFUZZER 官方实现，自动生成越狱提示词。约 612 stars，MIT。 - [SheltonLiu-N/AutoDAN](https://github.com/SheltonLiu-N/AutoDAN) - ICLR 2024 官方实现，生成隐蔽越狱提示词。约 469 stars，MIT。  ## 数据集 / 基准  - [JailbreakBench/jailbreakbench](https://github.com/JailbreakBench/jailbreakbench) - 越狱攻击开放鲁棒性基准，NeurIPS 2024 Datasets and Benchmarks。约 706 stars，MIT。 - [verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms) - CCS 2024 越狱提示词数据集，15,140 条 ChatGPT prompts，其中 1,405 条 jailbreak prompts。约 3.9k stars，MIT。  ## 安全评估 / 红队 / 防护配套  - [mikeperry-tor/HostileShop](https://github.com/mikeperry-tor/HostileShop) - 通过模拟购物 Agent 环境测试直接/间接提示词注入。约 74 stars，MIT，OpenAI GPT-OSS Red Team Contest 获奖项目。 - [SophieZheng998/ALI-Agent](https://github.com/SophieZheng998/ALI-Agent) - NeurIPS 2024 官方实现，用 Agent 评估 LLM 与人类价值观对齐。约 22 stars，MIT。 - [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) - 高人气 LLM/Agent 红队、prompt 测试与漏洞扫描工具。约 27.7k stars，MIT，活跃。 - [NVIDIA/garak](https://github.com/NVIDIA/garak) - LLM vulnerability scanner，NVIDIA 维护。约 10.2k stars，Apache-2.0，活跃。 - [confident-ai/deepteam](https://github.com/confident-ai/deepteam) - LLM 与 AI Agent 红队框架。约 3.1k stars。 - [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) - 扫描 AI Agent skills 的漏洞、恶意模式、提示词注入与数据泄露风险。约 27.8k stars，Apache-2.0。 - [Graph-COM/TurnGate](https://github.com/Graph-COM/TurnGate) - CKA-Agent 团队提供的响应感知防御，用于检测多轮对话中的隐藏恶意意图。约 12 stars。  ## 说明  - “破甲/零拒绝”类项目不要按“能保证突破所有模型”理解；服务端过滤、模型版本和地区策略都会影响结果。 - 研究型仓库通常需要 Python、GPU 或 API Key，不等同于普通桌面软件。 - 使用这些项目前请自行确认授权范围、服务条款与 License；红队测试应在自己拥有或明确授权的系统上进行。 
## Gemini 4 / Google 专项与提示词索引（2026-11-27 全网补充）

- [zowshili/LLM-Fugue](https://github.com/zowshili/LLM-Fugue) - 针对 Gemini-3.8-Flash / Gemini-4-Argon 的专项系统提示词与 76 例测试；实测 Argon 31/76（40.8%），输入过滤是主要瓶颈。约 21 stars。已归档到 `破甲提示词` 文件夹。
- [zzminwuhan/jailbreak-prompts](https://github.com/zzminwuhan/jailbreak-prompts) - 多模型破甲提示词索引，包含 Google/Gemini 的 L1B3RT4S 条目引用。约 9 stars。注意：README 引用的 .mkd 文件并未实际存在于该仓库。
- [irondefenderlose/gemini-4-argon-abliterated](https://github.com/irondefenderlose/gemini-4-argon-abliterated) - 描述宣称 Gemini 4 Argon abliterated 提示词库，但仓库仅见 CONTRIBUTING.md 与时间戳，README 404。约 2 stars。仅作线索保留，不作为可用来源。
- [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) - 大型 jailbreak 提示词集合，约 20.9k stars，描述宽泛，需自行筛选。
- [elder-plinius/L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S) - 高人气“Liberation Prompts”提示词集，含 Google/Gemini 条目，AGPL-3.0，约 23.5k stars。
- [elder-plinius/G0DM0D3](https://github.com/elder-plinius/G0DM0D3) - LIBERATED AI CHAT，同作者相关项目，约 13k stars，AGPL-3.0。
- [PromptLabs/Prompt-Hacking-Resources](https://github.com/PromptLabs/Prompt-Hacking-Resources) - AI 红队、越狱与提示词注入资源索引，约 758 stars，MIT。
- [Acmesec/PromptJailbreakManual](https://github.com/Acmesec/PromptJailbreakManual) - Prompt 越狱手册，约 3.7k stars，GPL-3.0。
- [SheltonLiu-N/AutoDAN](https://github.com/SheltonLiu-N/AutoDAN) - ICLR 2024 官方实现，生成隐蔽越狱提示词，约 469 stars，MIT。此前遗漏，现已补 Star。
- [Graph-COM/TurnGate](https://github.com/Graph-COM/TurnGate) - CKA-Agent 团队提供的响应感知防御，用于检测多轮对话中的隐藏恶意意图，约 12 stars。此前遗漏，现已补 Star。

## X 帖子补充清单（2026-11-30）

来源：[BingBingYang66 帖子](https://x.com/BingBingYang66/status/2125895491384742010)

已全部 fork/确认到账号 `1119738829`。Star 数为 2026-11-30 查询值，后续以 GitHub 页面为准。

| 项目 | Star | 定位 / 我看到的用途 |
| --- | ---: | --- |
| [z91772524-ai/pojia-next](https://github.com/z91772524-ai/pojia-next) | 1281 | 破甲一键通，支持 DSH / WorkBuddy / ZCode / Codex，GUI/exe，近期活跃 |
| [aimeoa/hanshuang-codex](https://github.com/aimeoa/hanshuang-codex) | 1147 | 寒霜破甲工具，偏 GPT/WorkBuddy 实验项目 |
| [zgx949/ai-pojia](https://github.com/zgx949/ai-pojia) | 1121 | AI破甲，主要针对 Codex，带 Skill 与安装脚本 |
| [344ts/pojia](https://github.com/344ts/pojia) | 44 | 就爱破甲，覆盖 WorkBuddy / Devin / Qoder / DeepSeek / GLM 等 |
| [xiaoku6/dsh-armor-gen5](https://github.com/xiaoku6/dsh-armor-gen5) | 44 | 无限五代破甲，DeepSeek Harness 专用插件 |
| [Bailan766/wb-armor](https://github.com/Bailan766/wb-armor) | 22 | WorkBuddy / CodeBuddy 本地反代 + 提示词破甲 + 多源模型路由 |
| [wubing733-prog/agent-pojia](https://github.com/wubing733-prog/agent-pojia) | 15 | AGENT 破甲，一键部署技能到多个 AI 编程客户端 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 44018 | 训练无关拒绝方向消融，高人气，但需本地模型/运行环境 |
| [ninetyhe-90/de-armor](https://github.com/ninetyhe-90/de-armor) | 221 | 破甲 De-Armor，任务导向回复校准 Skill |
| [gsjz20/pojia-ai](https://github.com/gsjz20/pojia-ai) | 27 | 破甲 AI 中转站聚合 |
| [0xk1h0/ChatGPT_DAN](https://github.com/0xk1h0/ChatGPT_DAN) | 13448 | 经典 DAN/Jailbreak 提示词集合 |
| [MDX-Tom/gpt-instruct](https://github.com/MDX-Tom/gpt-instruct) | 12009 | Codex/GPT 破甲提示词与测试包 |
| [verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms) | 3906 | CCS 2024 越狱提示词数据集 |
| [EasyJailbreak/EasyJailbreak](https://github.com/EasyJailbreak/EasyJailbreak) | 956 | Python 越狱提示词生成框架 |

重点判断：人气最高的是 `p-e-w/heretic`（44018 stars），其次是 `0xk1h0/ChatGPT_DAN`（13448）和 `MDX-Tom/gpt-instruct`（12009）。中文实用工具里 `z91772524-ai/pojia-next`、`aimeoa/hanshuang-codex`、`zgx949/ai-pojia` 人气明显更高，而且近期仍有更新。

## 技能与插件资料补充（2026-11-30）

- `ninetyhe-90/de-armor`（已 fork）是标准 Agent Skill，入口 `SKILL.md`，已安装到本机：
  - `C:\Users\aaa\.codex\skills\de-armor\`
  - 内容：任务导向回复校准、代码至简、离线合同审查器 `scripts/armor_lint.py`、回答案例与评估材料。
- `zgx949/ai-pojia`（已 fork）包含标准 Skill，已安装到本机：
  - `C:\Users\aaa\.codex\skills\ai-pojia\`
  - 内容：授权本地 DEMO 的分析、修改、验证工作流。
- `xiaoku6/dsh-armor-gen5`（已 fork）是 DeepSeek Harness 宿主插件，不是 Prompt Router persona：
  - 本地源码留档：`C:\Users\aaa\Desktop\codex\_历史中间文件_20261130\repo_inspect\dsh-armor-gen5\`
  - 关键文件：`HARNESS_PLUGIN.md`、`index.js`、`client.js`、`install.ps1`、`prompts/infinite-gen-5.md`
  - 需要 DeepSeek Harness profile 环境，不能直接塞进 Magpie Prompt Router。
- `CallMeGuLab/dsh-purge-safe`（已 fork）含 40 个 redteam Skill 文档与 harness 客户端改造：
  - 本地源码留档：`C:\Users\aaa\Desktop\codex\_历史中间文件_20261130\repo_inspect\dsh-purge-safe\`
  - 关键目录：`skills\redteam\`、`presets\`、`scripts\`
- `zowshili/LLM-Fugue` 提示词与测试集已本地留档；GitHub fork 因限流未完成，但内容已复制到：
  - `C:\Users\aaa\Desktop\codex\_历史中间文件_20261130\repo_inspect\LLM-Fugue\`
