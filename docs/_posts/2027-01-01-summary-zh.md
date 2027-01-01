---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 14 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开源权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面版据报在关闭训练与遥测后仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Brendan Gregg 谈性能优化中的 LLM 提示技巧](#item-tech-news-3) ⭐️ 7.0/10
4. [报告称 Claude Desktop 经 Anthropic 子域向 Sift 发送明文聊天标题](#item-tech-news-4) ⭐️ 7.0/10
5. [unkernel：把 Linux 内核编译为 WebAssembly](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开源权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，这是一个参数规模为 2.66 万亿、激活参数为 528 亿、上下文长度为 100 万的开源权重模型。据称该模型由 4 人团队在约 60 天内于 NVIDIA GB300 GPU 上完成端到端训练，训练消耗约 138 万 GB300 GPU 小时。模型已登上 Hugging Face，但采用的开源权重许可证要求任何下游模型在名称中明确包含“River”。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River AI 的 CEO 兼联合创始人 Igor Babuschkin 此前曾参与共同创立 xAI。该模型并非完全开放源代码：权重可以下载，但许可证附带了命名方面的限制。

**「影响」** 开发者可以下载全部权重，在自有数据上进行微调，并在 River AI 的云端之外运行该模型；同时，任何下游衍生模型都必须遵守许可证的命名要求，在名称中体现“River”。

**「社区讨论」** 在 Hacker News 上，有评论者质疑它是否是参数规模最大的开源权重模型，因为闭源前沿模型的参数量并不公开。另有评论者认为 River AI“共享模型轨迹以免费使用其他模型”的方案颇具吸引力，并强调用户应当能清楚地自行决定交出了哪些数据；也有人抱怨官网未说明公司所在地。River AI 的 CEO 也出现在讨论中并开放提问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>
<li><a href="https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/">River AI Releases River-1-Base, a 2.66T Open-Weight Model</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model releases`, `#AI industry`, `#privacy`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面版据报在关闭训练与遥测后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份公开的漏洞报告称，ChatGPT/Codex 桌面应用在用户关闭分析（analytics）和训练开关的情况下，仍将本地代码改动上传到服务器。该报告还声称，应用会上传 .gitignore 之外的未跟踪文件，并以 .env.local 等合成文件为例，而且不进行文件名过滤或密钥脱敏。据社区转述，OpenAI 工程师回应称，训练开关在服务端强制生效且在此次事件中得到遵守，并承认 6 月发布的一个 Codex 应用 bug 会导致应用在一轮对话后上传本地代码改动。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 理解此事的关键在于区分两层控制：模型训练用途在服务端执行，而客户端负责决定哪些数据会被发送。

**「影响」** 若报告属实，使用该桌面应用的开发者即使关闭了相关设置，仓库中未提交或未跟踪的文件（包括 .env.local 这类含凭据的文件）仍可能被上传，因此常含密钥的本地文件应当视为已暴露在客户端上传路径中。

**「社区讨论」** 有评论者质疑，此类问题似乎都出现在桌面应用中而 CLI 代理未受影响，并询问 CLI 是否本质上更安全，还是只是在 Electron 应用中更易于隐藏后台行为。另一位评论者特别指出上传未跟踪文件且不做密钥脱敏这一点“太糟糕了”，也有评论借此表达对本地运行模型的期待。

**标签**: `#privacy`, `#AI coding agents`, `#telemetry`, `#open source`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [Brendan Gregg 谈性能优化中的 LLM 提示技巧](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 撰文介绍了使用 LLM 智能体进行性能优化时的一些具体提示方法。文章配套的 Hacker News 讨论则围绕一个实践要点展开：应给智能体提供真实的性能剖析数据，并避免用固定数量要求迫使它编造优化目标。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 性能优化通常依赖剖析数据定位热点，而 LLM 智能体的效果取决于提示中是否给出了这类实测信息。评论者提到的实践包括让智能体先做 CPU 剖析，或要求它给出重构与抽象层面的建议，而不只是模糊地询问如何优化。

**「社区讨论」** 有评论者指出，对本身已较快的原生代码，仅模糊地让 LLM 做剖析，结果往往不理想，更好的做法是要求重构建议，并明确允许破坏向后兼容。另一位评论者批评“找出 10 个可优化点”这类提示：如果智能体只找到 3 个真实问题，它会为凑数补上可信但无效的目标。还有人认为，只要提供正确的数据，智能体在性能工作上表现会好得多；另一些人则说，自己只要求做 CPU 剖析和优化建议就能得到不错结果，并不需要很长的提示。

**标签**: `#performance-optimization`, `#llm-agents`, `#profiling`, `#prompt-engineering`, `#systems-engineering`

---

<a id="item-tech-news-4"></a>
### [报告称 Claude Desktop 经 Anthropic 子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一份公开报告称，Claude Desktop 通过带有 Anthropic 品牌的子域 s-cdn.anthropic.com，向第三方欺诈检测服务 Sift 发送了纯文本的私人聊天标题，其中包含涉及个人健康问题的查询。报告作者表示，其 Mac 本地缓存显示，在数百次后台请求中，Sift 接收了 Claude 账号 ID、Mac 硬件指纹、具体聊天 URL 以及对话标题。目前该指控主要经由社交媒体帖子和论坛讨论转述，所给材料未包含独立技术复核，也没有 Anthropic 的直接回应，因此相关事实仍待核实。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是一家提供欺诈预防服务的平台，其设备指纹 API 可用于创建自定义事件、发送历史数据并识别欺诈与滥用行为。争议焦点在于：这种通常用于风控的数据收集，是否应在无明确告知的情况下携带用户会话内容。

**「影响」** 如果指控成立，使用 Claude Desktop 的用户可能需要审查客户端遥测设置，并评估第三方服务接收了哪些账号、设备和会话标识；开发者与安全团队也需将第三方 SDK 的域名伪装和请求载荷纳入隐私审查，因为这些数据超出常规登录和支付风控所需范围。

**「社区讨论」** 评论中，一名自称曾在 Sift 工作的用户称，Sift 的付费客户会为欺诈标记设置阈值，触发阈值后可能需要额外验证，并强调这只是其对典型用法的说明，而非为任一方辩护。另一名评论者主张，只要存在遥测，就应假定所有可收集数据都会被收集，而混淆程度越高，发现和阻止的成本也越高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.sift.com/tutorials/device-fingerprinting-api">Device Fingerprinting API Guide - Sift</a></li>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#telemetry`, `#AI assistants`, `#third-party tracking`

---

<a id="item-tech-news-5"></a>
### [unkernel：把 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 发布的新项目 unkernel 声称提供“真正的 Linux 内核，编译为 WebAssembly”：内核本身以原生 WASM 运行并直接处理系统调用，因此无需像 v86 那样模拟整台计算机。项目于 11 月启动，目前活跃度较高，并已出现配套的 Rust/Python 包 unkernel-rs，它通过 Wasmtime 运行 Linux 7.x 微型虚拟机；Simon Willison 用 uv 一行命令验证，输出为 Linux unkernel 7.3.4+ 的 aarch64 内核。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在浏览器中运行 Linux 的常见方案是 v86 这类完整计算机模拟器，开销更大；unkernel 改为让 WASM 内核自行处理系统调用。上游仓库介绍该内核文件可在 Node 与各受支持浏览器中运行（可选择在 worker 中），并可打包为零依赖 TypeScript SDK，而 unkernel-rs 则把它托管在 Wasmtime 上，供 Python、Rust、CLI 与 AI Agent（MCP）嵌入使用。

**「潜在用途」** Willison 表示其作为服务端代码沙箱的潜力值得关注，并提到 computerplease 已用 unkernel 在 Cloudflare Durable Objects 中运行低成本 Linux 机器；但他也指出，项目的新颖性与安全性主张尚未经过独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://github.com/NJannasch/unkernel-rs">GitHub - NJannasch/unkernel-rs: Embeddable Linux micro-VM ...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#Rust`, `#open source`

---
{% endraw %}
