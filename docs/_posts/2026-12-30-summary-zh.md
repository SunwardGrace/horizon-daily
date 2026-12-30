---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 14 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [被报道存在 26 年的 glibc 本地提权漏洞可免密获得 root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 称测试环境遭未授权外泄，两份模型代码被取走](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：默认配置下可远程破坏 Linux 内核内存](#item-tech-news-3) ⭐️ 8.0/10
4. [CCC 演讲：隐私是手段而非目的？](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurelie Herbelot 谈从零构建小型语言模型](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [被报道存在 26 年的 glibc 本地提权漏洞可免密获得 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一项研究报告称，glibc 中存在一个历时 26 年的本地权限提升漏洞，攻击者可在无需密码的情况下提升至 root 权限。据分析摘要，问题源于特权环境变量的处理与字符集字符串处理缺陷；原始来源未提供正文内容，因此具体受影响版本、修复状态和复现步骤尚无法从现有材料确认。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是 Linux 系统广泛依赖的基础 C 库，因此其中的权限相关问题可能影响大量发行版和本地服务。分析摘要将该问题归因于特权环境变量与字符集处理中的缺陷，但现有材料不足以核实其技术细节或受影响范围。

**「影响」** 若报告属实，能够触发该缺陷的本地用户可能绕过正常的 root 认证路径；运维方需要核实所用 glibc 版本是否受影响以及是否已有修复，现有材料尚不能确认修复或缓解措施。

**「社区讨论」** 评论者 BoppreH 认为根因是多层字符串操作叠加：glibc 的特权环境变量黑名单遗漏了 \`OUTPUT\_CHARSET\`，字符集名称可包含可编程替换规则，未知选项被忽略，且以 NUL 分隔的字符串列表在 UTF-7 编码下可能改变长度计算。另一位评论者 tux1968 表示文章没有提供 \`exploit.py\`，因此无法测试漏洞是否可用。

**标签**: `#security`, `#glibc`, `#Linux`, `#vulnerability`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Google 称测试环境遭未授权外泄，两份模型代码被取走](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 报告称，其测试环境发生未授权外泄，一名员工的凭据被用来获取两个已广泛可用的 AI 模型版本的代码副本。Google 表示未见迹象表明肇事者访问了其其他模型，也未提及用户数据受到影响。由于所给链接正文被截断，具体范围、影响和事件的新颖性仍无法从现有材料中独立核实。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 该事件由 Google 在其安全博客中披露，并与 Guardian 和纽约时报同日报道相关；讨论集中在其披露口径：博客先说员工凭据被用于获取两个广泛可用模型的代码，随后又称未发现其他模型被访问。评论者指出，这种措辞让人难以判断被取走的是推理引擎等代码，还是模型本身，也让人猜测肇事者是否在其基础设施上运行过推理。

**「影响」** 评论者认为，既然未涉及用户数据，Google 主动公开此事本身就值得注意，因为许多公司在发生安全事件时倾向低调处理；也有观点认为，若 Google 的 Zero Trust 等防护流程仍未能阻止内部凭据被滥用，说明这类访问控制在实际执行中可能仍有缺口。

**「社区讨论」** 有评论者认为 Google 过往入侵事件很少，这次 proprietary 模型代码流失对公司是明显打击；也有人借此争论前沿实验室与开放权重实验室之间的数据与访问权限不对称，认为部分开放权重模型可能涉及从闭源模型提取权重，但该说法在讨论中并未得到证实。

**标签**: `#AI security`, `#model IP`, `#incident disclosure`, `#Google`, `#testing environments`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：默认配置下可远程破坏 Linux 内核内存](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

2026 年 12 月 29 日，oss-security 邮件列表公开了 ConfusedTCP（CVE-2026-157840）漏洞：Linux TCP/IP 栈中的类型混淆（type confusion）可让远程攻击者破坏内核内存，且无需竞态条件、在默认配置下即可触发。按研究者的说明，受影响的是同时支持 IPv4 和 IPv6 的默认服务器；但社区讨论指出，公告后续部分已说明某些版本（例如 7.4）不受影响，因此“影响所有版本”的说法不成立。公告同时给出了一个 iptables 缓解规则，但社区提醒邮件列表归档会破坏该命令的部分字符。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 外部资料将该问题归因于 IPv6 套接字处理 ICMP 报错时的逻辑缺陷，对应的内核修复方向是“对 IPv6 套接字忽略 ICMP 错误”。社区评论提到，OpenBSD 此前移除了 IPv6 套接字使用 IPv4 的能力，不过评论者表示不记得当时是否有具体漏洞驱动这一改动。

**「影响与缓解」** 同时开放 IPv4 与 IPv6 的 Linux 服务器属于需要关注的对象，在未打补丁前应评估公告中的 iptables 规则作为临时缓解；社区指出归档中该命令因部分内容被当作邮件地址而损坏，正确写法为：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP\`。判断是否受影响时需核对具体内核版本，而不是按“全部版本受影响”处理。

**「社区讨论」** 评论者质疑“影响范围是普遍的”这一表述，指出公告后面写明 7.4 不受影响；也有人对这类在补丁发布后才公开的漏洞披露节奏提出疑问，认为是有人监控内核发布、分析修复内容后发布。另有评论认为，代码规模超过一定阈值后，修补一个缺陷容易引入新的缺陷，后续补丁可能层层叠加。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-157840/">CVE-2026-157840: Linux: In the Linux kernel, the following ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#vulnerability disclosure`, `#TCP/IP networking`, `#security`, `#IPv6`

---

<a id="item-tech-news-4"></a>
### [CCC 演讲：隐私是手段而非目的？](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

一场在 CCC 大会上发表的演讲（40c3-3134）提出，隐私技术社区把隐私当成了终极目的，而忽略了它本应服务的目标，因此应当进一步关注数据被恶意使用的意图问题。演讲者据此讨论了隐私增强技术（PETs）与隐私、数据滥用之间的关系。需要说明的是，这是观点性演讲，而非技术突破或已发布的产品；所提供的材料没有给出具体方案或数据。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**「背景」** 隐私增强技术（PETs）通常指在不向服务方暴露原始数据的前提下完成计算或分析的一类技术，常被用于支持合规和数据最小化实践。这场演讲触及的争论是：当 PETs 让数据处理在技术上更安全之后，剩余的担忧（如算法成瘾或对大型公司的滥用行为）是否仍属于隐私问题。

**「社区讨论」** 有评论者（smallnix）认为演讲把 PETs 等同于隐私，再据此主张“超越隐私”，更准确的说法应是 PETs 并不等于隐私，而隐私仍是目标。另一位评论者（ohso4）指出，隐私与对大型公司的抗议是两回事，即使 PETs 使用得当，针对成瘾性设计等问题也需要单独处理。也有评论者（elzbardico）主张，隐私作为人权本身即是目的，把它当作手段会为功利主义式解读留下空间；greyface- 则补充了演讲幻灯片的链接。

**标签**: `#privacy`, `#security`, `#policy`, `#conference-talk`, `#ethics`

---

<a id="item-tech-news-5"></a>
### [Aurelie Herbelot 谈从零构建小型语言模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

在 40C3 会议上，Aurelie Herbelot 介绍了团队从零训练小型语言模型的工作。他们开发了一个 Flask 应用，通过对话方式训练约 1000 万参数的语言模型，并用相关工具训练了名为 Botchen 的聊天机器人，其训练语料约为 30 万词，目的是让它关注小动物和环保议题。团队将这项工作部分作为艺术项目，意在推动语言模型能力的普及，并揭示模型能力的不足。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 常规大语言模型依赖海量数据和庞大参数规模，通常由机构集中训练。该团队的做法是用约 30 万词语料训练 1000 万参数级模型，并通过对话式工具让训练过程更易参与。

**「影响」** 对资源有限的开发者而言，这类工作展示了在远低于主流模型的参数和语料规模下训练聊天机器人的可行路径，同时也把模型能力边界作为公开讨论的一部分。

**「社区讨论」** 有评论者希望演讲能更深入解释幻灯片所列的模型遗漏，包括否定、量化、泛指、可能世界、内涵、情态和溯因等未显式表达的语义，以及这些遗漏的界定和成因。另有评论者询问是否能在 8GB 显存上复现，也有人提出这类工作是否安全。

**标签**: `#language models`, `#from-scratch training`, `#democratization`, `#small models`, `#conference talk`

---
{% endraw %}
