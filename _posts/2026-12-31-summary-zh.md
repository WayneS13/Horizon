---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 50 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开源权重模型 River-1-Base](#item-tech-news-1) ⭐️ 9.0/10
2. [Grok 5 发布的 1.8 万亿参数模型细节](#item-tech-news-2) ⭐️ 9.0/10
3. [Claude Desktop 被曝通过伪装子域名向第三方发送明文敏感数据](#item-tech-news-3) ⭐️ 9.0/10
4. [OpenBMB 推出 MiniCPM-o 开源多模态模型](#item-tech-news-4) ⭐️ 8.0/10
5. [ChatGPT 桌面客户端在关闭隐私设置时仍会上传本地代码](#item-tech-news-5) ⭐️ 8.0/10
6. [Brendan Gregg 探讨大语言模型性能工程与分析提示词](#item-tech-news-6) ⭐️ 8.0/10
7. [ReconX 在逾 2000 个网站发现针对 iPhone 的零点击攻击工具](#item-tech-news-7) ⭐️ 8.0/10
8. [KeygraphHQ/shannon：面向 Web 应用与 API 的开源 AI 渗透测试工具](#item-tech-news-8) ⭐️ 7.0/10
9. [MinerU：将复杂文档转换为大模型可用格式的开源 Python 工具](#item-tech-news-9) ⭐️ 7.0/10
10. [字节跳动开源长周期 AI 智能体框架 deer-flow](#item-tech-news-10) ⭐️ 7.0/10
11. [physicsdolphin 发布基于 Rust 的 NVIDIA GPU UEFI 解锁工具](#item-tech-news-11) ⭐️ 7.0/10
12. [知情人士称 Anthropic 成功拦截类谷歌入侵事件且未失窃](#item-tech-news-12) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开源权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 推出了 River-1-Base，这是一个拥有 2.66 万亿参数的开源权重基础模型。该模型的发布引发了机器学习社区的广泛关注，其庞大的规模在目前的开源模型中极为罕见。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 开源大语言模型近年来发展迅速，参数规模不断扩大，但极大规模的模型大多由少数机构以专有闭源形式发布，超大规模的开源权重模型相对较少。

**「社区讨论」** 社区用户对这一超大规模开源模型的出现感到惊叹，知名开发者 simonw 质疑这是否是目前公开的最大开源权重模型，同时也有人讨论了数据隐私以及开源商业模式等话题。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`, `#hardware`

---

<a id="item-tech-news-2"></a>
### [Grok 5 发布的 1.8 万亿参数模型细节](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

Grok 5 作为一款 1.8 万亿参数的循环 Transformer 模型正式推出，该模型在 100 万亿个 Token 上进行了训练。发布内容强调了其在强化学习技术栈工程以及安全设计方面的重大调整。这些技术指标展示了其在模型规模和训练规模上的新进展。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Transformer 架构一直是现代大型语言模型的基础，而通过引入循环机制和更大规模的强化学习及数据训练，是当前提升前沿 AI 模型推理与泛化能力的主要探索方向。

**「社区讨论」** 评论者注意到 Grok 5 公开了详细的技术规格，并讨论了其在强化学习灵活性及安全性方面的改进。部分用户认为，其在减少对用户的过度限制同时保持安全防护的做法颇具吸引力，也有人关注到其相比前代模型显著提升的训练速度。

**标签**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#transformer architecture`, `#ai safety`

---

<a id="item-tech-news-3"></a>
### [Claude Desktop 被曝通过伪装子域名向第三方发送明文敏感数据](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

调查报告与新提出的集体诉讼显示，Claude Desktop 应用程序被指通过一个伪装的子域名（s-cdn.anthropic.com），将明文私密聊天标题、账户 ID 以及 Mac 硬件指纹发送给第三方欺诈追踪机构 Sift。这起拟议的全国性集体诉讼已于 12 月 30 日提交至美国加州北区联邦地区法院，指控 Anthropic 侵犯隐私并隐瞒设备检查行为。原告要求赔偿损失、返还不当所得，并申请法院禁止利用收集的信息关联用户账户。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是一家常用于企业反欺诈和风险监测的第三方服务机构，可通过集成脚本或 SDK 收集设备特征与行为数据以辅助安全验证。

**「影响」** 依赖 Claude Desktop 的用户面临隐私外泄风险，尤其是明文传输的内容可能包含个人健康查询等敏感信息。

**「社区讨论」** Hacker News 社区对这一发现表示强烈担忧，有评论认为无法辩护这种未经用户知情同意的数据收集行为，也有前 Sift 员工分析了该平台在欺诈检测中的常见运作方式。

**标签**: `#privacy`, `#security`, `#anthropic`, `#claude`, `#telemetry`

---

<a id="item-tech-news-4"></a>
### [OpenBMB 推出 MiniCPM-o 开源多模态模型](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 8.0/10

OpenBMB 开源了 MiniCPM-o 模型库，该项目在 GitHub 上的星标数已达 28,026 个，单日新增 208 个。该模型具备看、听、说以及思考和行动的多模态交互能力。项目主要使用 Python 语言开发。

github · OpenBMB · 12月31日 23:23

**「背景」** 多模态大语言模型旨在整合文本、语音和视觉等多种模态的输入输出，以实现更接近人类的自然交互体验。近年来，开源社区持续推进轻量化与实时交互能力兼备的端侧多模态模型发展。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#multimodal models`, `#python`

---

<a id="item-tech-news-5"></a>
### [ChatGPT 桌面客户端在关闭隐私设置时仍会上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

研究人员发现，OpenAI 的 ChatGPT 桌面客户端（Codex 应用）存在一个缺陷，即使在用户禁用了账号训练权限和本地分析遥测功能后，仍会将本地代码修改及未受 .gitignore 保护的文件（如包含敏感信息的 .env.local 文件）上传至服务器。OpenAI 随后确认了该软件漏洞，并表示虽然服务器端未将这些数据用于模型训练，但该缺陷确实导致了未经授权的数据传输。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 在此之前，用户通常通过关闭账户设置中的模型训练权限以及在配置文件中禁用分析选项来限制数据共享。然而，桌面客户端在实际运行中的行为却与这些隐私偏好出现了偏差。

**「影响」** 由于该漏洞在上传文件时未进行文件名过滤或敏感信息脱敏，开发者的本地代码及敏感凭据可能在不知情的情况下被发送至外部服务器，面临泄露风险。

**「社区讨论」** 社区成员指出，此类隐私和数据上传问题频繁出现在桌面应用中，而基于命令行的编码工具似乎受此影响较小，这引发了关于 Electron 等大包体桌面端应用是否更容易隐藏后台异步遥测行为的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#artificial intelligence`, `#software engineering`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 探讨大语言模型性能工程与分析提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

性能专家 Brendan Gregg 发布文章探讨了将大语言模型提示词应用于系统性能工程与优化的方法与技巧。文章探讨了利用 AI 提示词和编码工具进行性能分析、解释内核与追踪数据以及优化 CPU 性能剖析的实际经验。该文章由 Hacker News 等平台收录并引发技术社区讨论。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景介绍」** 性能工程长期依赖 eBPF、ftrace、火焰图以及深入的代码剖析来发现系统瓶颈。随着大语言模型在软件开发中的普及，如何通过精心设计的提示词自动化部分性能分析流程成为了系统工程师关注的新方向。

**「社区讨论」** 社区读者指出，对性能已然较快的本地代码盲目使用泛化提示词效果往往较为平庸，要求大语言模型寻找固定数量的优化点容易导致其捏造无效建议。多位开发者认为，向 AI 提供高保真的采样数据、剖析器结果或限定重构意图，才能使智能体更有效地辅助性能优化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**标签**: `#performance-engineering`, `#artificial-intelligence`, `#software-engineering`, `#profiling`

---

<a id="item-tech-news-7"></a>
### [ReconX 在逾 2000 个网站发现针对 iPhone 的零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

安全研究机构 ReconX 截至 12 月 30 日在超过 2000 个网站（包含 500 多个公共机构、银行、学校、医院、企业和媒体网站）发现 DarkSword 和 Coruna 等 iPhone 攻击工具。运行 iOS 18.4 至 18.7.2 的设备在访问被感染网页时会遭受 DarkSword 攻击，导致信息、已存密码和加密钱包面临泄露风险，且攻击者正针对 iOS 26 并曾在 26.0.0 上测试成功。该攻击工具具备零点击特性，用户无需主动点击或下载即可被入侵。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 零点击攻击是一种高威胁的安全漏洞利用方式，攻击者无需受害者进行任何交互（如点击链接或下载文件），即可通过恶意网页或数据包直接在目标设备上执行代码并窃取敏感数据。

**「影响」** 使用受影响 iOS 版本的用户在浏览被植入攻击工具的公共机构、银行或媒体网站时，面临个人敏感信息、密码及加密钱包被直接窃取的风险。

**标签**: `#cybersecurity`, `#mobile security`, `#vulnerabilities`, `#ios`

---

<a id="item-tech-news-8"></a>
### [KeygraphHQ/shannon：面向 Web 应用与 API 的开源 AI 渗透测试工具](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ 推出了开源 TypeScript 仓库 shannon，这是一个面向 Web 应用与 API 的 AI 渗透测试工具。该工具能够分析源代码、识别攻击向量，并执行真实漏洞利用以在代码上线前验证漏洞。截至目前，该仓库在 GitHub 上已获得 55,982 颗星。

github · KeygraphHQ · 12月31日 23:23

**「背景」** 自动化安全测试和漏洞评估通常依赖静态代码分析工具或动态应用安全测试工具，而结合大语言模型来自动发现并执行真实漏洞验证则是近期软件工程领域的新兴探索方向。

**标签**: `#artificial intelligence`, `#security`, `#software engineering`, `#typescript`, `#open source`

---

<a id="item-tech-news-9"></a>
### [MinerU：将复杂文档转换为大模型可用格式的开源 Python 工具](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

开源 Python 工具 MinerU 能够将 PDF 和 Office 等复杂文档转换为干净的 Markdown 或 JSON 格式，以供大语言模型和智能体工作流使用。该项目在 GitHub 上已获得超过 9 万枚星标，并持续获得开发者关注。

github · opendatalab · 12月31日 23:23

**「背景」** 在面向大语言模型和智能体应用进行数据准备时，从具有复杂排版、表格或多栏布局的 PDF 与办公文档中高效提取结构化文本一直是一个长期存在的瓶颈。

**标签**: `#artificial intelligence`, `#open source`, `#natural language processing`, `#data engineering`, `#python`

---

<a id="item-tech-news-10"></a>
### [字节跳动开源长周期 AI 智能体框架 deer-flow](https://github.com/bytedance/deer-flow) ⭐️ 7.0/10

字节跳动发布了开源长周期 AI 智能体 harness 框架 deer-flow，该框架在 GitHub 上已获得 88,246 颗星。它结合了沙箱、记忆、工具、技能、子代理和消息网关，旨在处理耗时从几分钟到几小时不等的复杂多步骤任务，涵盖研究、编码和创作等场景。该项目使用 Python 编写，目前正受到高度关注。

github · bytedance · 12月31日 23:23

**「背景」** 长周期 AI 智能体（long-horizon AI agents）旨在自主执行跨越较长时间跨度、涉及多个步骤和复杂子任务的工作流，通常需要借助外部沙箱环境和记忆机制来维持上下文并安全地执行代码。

**「影响」** 开发者和研究人员可以利用该开源框架构建能够独立执行研究、代码编写及复杂创作的自动化智能体系统。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#ai agents`, `#python`

---

<a id="item-tech-news-11"></a>
### [physicsdolphin 发布基于 Rust 的 NVIDIA GPU UEFI 解锁工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开发者 physicsdolphin 开源了基于 Rust 编写的 UEFI 前置驱动工具 nv-uefi-unlocker，用于解锁现代 NVIDIA GPU 的高级特性。该项目利用 SEC2 清理器、FWSEC/WPR2 绕过以及 falcgen 载荷构成的攻击链，支持 Windows、Linux 及 Hackintosh 等所有 EFI 启动系统。经测试，该工具已在大多数 RTX 20、30、40 及 GTX 16 系列显卡上验证，可解锁包括 Resizable BAR 和 GPC/TPC 结构在内的硬件配置。

github · physicsdolphin · 12月31日 23:23

**「项目背景」** 现代 NVIDIA 显卡通过 FWSEC 等固件机制严格限制了硬件底层的自定义配置，阻止用户直接修改核心硬件参数。UEFI 前置驱动允许在操作系统加载前的 EFI 阶段注入代码，从而在系统启动初期绕过固件限制与校验。

**「潜在影响」** 该工具为硬件开发者和逆向工程爱好者提供了无需修改物理硬件即可在多种操作系统中绕过显卡固件限制的软解方案。

**标签**: `#gpu`, `#rust`, `#uefi`, `#reverse-engineering`, `#hardware`

---

<a id="item-tech-news-12"></a>
### [知情人士称 Anthropic 成功拦截类谷歌入侵事件且未失窃](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

据路透社 12 月 30 日报道，Anthropic 检测并拦截了针对其系统的一起攻击，该攻击与此前一天谷歌披露的入侵事件类似。知情人士称此次攻击未造成数据失窃，其源代码、客户和员工数据、模型及模型权重均未受影响。Anthropic 首席执行官 Dario Amodei 表示公司已避开本周攻击，并计划在 1 月进一步提高安全优先级。

telegram · zaihuapd · 12月31日 05:00

**「背景」** 在此次事件发生前一天，谷歌曾披露攻击者在 12 月 24 日至 25 日期间窃取了两款新发布的 Gemini 模型的代码。

**「影响」** Anthropic 计划在 1 月份进一步提高安全优先级，相关 AI 开发企业预计会全面收紧对核心模型代码及权重的访问权限与防护标准。

**标签**: `#artificial intelligence`, `#cybersecurity`, `#anthropic`, `#google`, `#industry news`

---
{% endraw %}
