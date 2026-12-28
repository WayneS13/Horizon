---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: "zh"
---

{% raw %}
> 从 50 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：包含大量安全更新与抗量子密码学初步应对](#item-tech-news-1) ⭐️ 8.0/10
2. [中国首部人工智能法草案提请全国人大常委会审议](#item-tech-news-2) ⭐️ 8.0/10
3. [Cacti 存在高危漏洞，特定 Nginx 配置下可免登录创建管理员](#item-tech-news-3) ⭐️ 8.0/10
4. [NVIDIA Warp：面向 GPU 加速仿真与机器人的 Python 框架](#item-tech-news-4) ⭐️ 7.0/10
5. [opendatalab 开源文档解析工具 MinerU](#item-tech-news-5) ⭐️ 7.0/10
6. [M4 Max 运行 Linux：电池续航提升至高 2.8 倍](#item-tech-news-6) ⭐️ 7.0/10
7. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [从厂商独立分支到原生插件：vLLM Ascend 插件架构与演进解析](#item-tech-blog-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：包含大量安全更新与抗量子密码学初步应对](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 版本已正式发布。该版本在 10.6 版本发布后的 2.5 个月内积累了空前数量的变更，包含了大量的漏洞修复和安全更新。此外，该版本还包含了 OpenSSH 项目针对经典密码学（特别是有限域密码学和 256 位素数字段的椭圆曲线密码学）日益增长的不确定性所做出的初步应对措施。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景介绍」** OpenSSH 是连接远程服务器和管理基础设施的核心安全工具，其版本迭代直接关乎全球大量服务器的远程访问安全性。随着抗量子计算研究的推进，传统公钥密码算法面临潜在威胁，促使加密通信工具开始逐步探索和引入后量子密码学支持。

**「社区讨论」** 社区讨论主要集中在版本中包含的大规模变更以及对密码学发展的考量上。有评论指出该版本仍未支持 Ed448（无论是经典模式还是混合模式），也有用户对未来密码学迁移中的安全细节及压缩移除等变动表示关注。

**标签**: `#openssh`, `#security`, `#systems`, `#cryptography`, `#networking`

---

<a id="item-tech-news-2"></a>
### [中国首部人工智能法草案提请全国人大常委会审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

中国首部《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议进行初次审议。该草案共计 6 章 81 条，从人工智能的发展、治理与国际合作等方面作出规定，并为各行业的应用发展预留了制度空间。草案明确要求统筹发展与安全，建立人工智能协调机制及覆盖全生命周期的安全风险防治体系，实施分级分类治理和动态适应的监管体系，同时对不履行安全义务等违规行为明确了相应的法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 近年来，随着生成式人工智能和大模型技术的快速普及，相关安全风险、数据合规以及伦理治理问题日益凸显，促使各主要经济体加快推进专门的法律框架来规范和引导人工智能产业健康发展。

**「影响」** 国内从事人工智能研发、部署和行业应用的各类企业将面临更加明确的合规要求，需要在研发和运营全生命周期中建立分级分类的安全风险防治与动态监管机制。

**标签**: `#artificial intelligence`, `#ai governance`, `#regulation`, `#law`

---

<a id="item-tech-news-3"></a>
### [Cacti 存在高危漏洞，特定 Nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

网络监控工具 Cacti 被曝出严重漏洞（编号 GHSA-qpc4-4j9q-wc9g，CVSS 评分 9.8），受影响版本涵盖 1.2.0 至 1.2.31。在 Nginx 未先检查文件是否存在即直接将请求交由 PHP-FPM 处理的特定配置下，攻击者无需身份验证即可创建永久管理员账户。目前官方尚未发布修复版本，但概念验证（PoC）代码已经公开。

telegram · zaihuapd · 12月28日 13:57

**「背景信息」** Cacti 是一款广泛使用的开源网络监控与图形化管理工具，常用于基础设施的性能监测。当 Web 服务器对静态与动态请求的分发配置不当时，常会引发路径解析或未授权访问等安全风险。

**「影响与建议」** 使用受影响版本的管理员应立即检查 Nginx 配置，确保在转发给 PHP-FPM 前先验证文件是否存在，或者将 \`cgi.fix\_pathinfo\` 设置为 0，同时审查现有账户及 SNMP 字符串以防范潜在入侵。

**标签**: `#security`, `#vulnerability`, `#cacti`, `#nginx`, `#php-fpm`

---

<a id="item-tech-news-4"></a>
### [NVIDIA Warp：面向 GPU 加速仿真与机器人的 Python 框架](https://github.com/NVIDIA/warp) ⭐️ 7.0/10

NVIDIA/warp 是一个专注于 GPU 加速仿真、机器人学和机器学习工作负载的 Python 框架。该仓库在 GitHub 日榜上表现突出，单日新增星标达到 680 个，总星标数已达 8,518 个。该项目通过 Python 接口提供了面向高性能并行计算的加速能力。

github · NVIDIA · 12月28日 16:17

**「背景」** GPU 加速计算允许将密集型并行任务从 CPU 卸载到图形处理器上执行，常用于物理仿真和深度学习训练。Python 语言因其生态广泛，常被用作编写此类底层高性能框架的高层控制语言。

**标签**: `#python`, `#gpu acceleration`, `#robotics`, `#machine learning`, `#simulation`

---

<a id="item-tech-news-5"></a>
### [opendatalab 开源文档解析工具 MinerU](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

opendatalab 推出的开源 Python 仓库 MinerU 能够将 PDF 和 Office 等复杂文档转换为适合大语言模型和智能体工作流的 Markdown 与 JSON 格式。该项目在 GitHub 上的总星标数已达 88,005。目前其在单日内获得了 1,076 个星标。

github · opendatalab · 12月28日 16:17

**「背景」** 在大语言模型和智能体应用开发中，非结构化文档的数据清洗与解析一直是数据工程的痛点。将复杂文档高效转换为结构化文本是构建高质量检索增强生成和智能体工作流的基础。

**标签**: `#Artificial Intelligence`, `#Data Engineering`, `#Open Source`, `#Python`, `#Document Processing`

---

<a id="item-tech-news-6"></a>
### [M4 Max 运行 Linux：电池续航提升至高 2.8 倍](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

针对 M4 Max 芯片运行 Linux 系统的测试与讨论表明，其在待机功耗和电池续航上取得了显著改进。其实测 Linux 待机功耗为 2.56W，相较 macOS 的 4.78W 降低了 46%，理论待机续航时间从 21 小时提升至 39 小时。不过，这些测试是在低屏幕亮度和 12 秒短采样条件下进行的。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** 在苹果自研 Apple Silicon 芯片上原生运行 Linux 长期以来一直依赖开源社区的逆向工程和驱动开发工作。由于苹果硬件的专有架构，功耗管理和休眠唤醒等底层支持需要大量定制适配。

**「社区讨论」** 社区用户认为，如果这些续航数据属实，结合苹果优秀的硬件和 Linux 的可配置性，M4 Max MacBook 有望成为理想的开发人员笔记本电脑。同时也有评论指出，未来若能在 Linux 上完全实现 Metal 或 Vulkan 的高性能支持，将进一步拓展其在本地大模型推理等场景中的应用价值。

**标签**: `#Linux`, `#Apple Silicon`, `#Hardware`, `#Power Management`, `#Software Engineering`

---

<a id="item-tech-news-7"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树于 12 月 28 日宣布在 GitHub 完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能。其中，视觉遥操作功能通过摄像头捕捉手部骨架，将动作实时映射到 22 自由度的机器手上，设备反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制和切换摄像头等操作。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 灵巧手遥操作和精细动态操作（如转笔）是机器人具身智能研究中的难点，通常需要解决高自由度控制与低延迟实时映射的问题。

**「影响」** 机器人研究人员和开发者可以直接获取并使用这些开源代码及低 latency 控制方案，降低了复杂灵巧手操作技能的开发与测试门槛。

**标签**: `#robotics`, `#open source`, `#artificial intelligence`, `#hardware`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [从厂商独立分支到原生插件：vLLM Ascend 插件架构与演进解析](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 9.0/10

rss · vLLM Blog · 12月28日 00:00

**「背景」** 为了在 vLLM 中原生支持升腾（Ascend）NPU 硬件，同时避免维护落后的代码分支或在核心代码中散落设备条件分支，vLLM Ascend 团队经历了两年的架构演进，从最初的完整子系统替换逐步迈向深度扩展钩子模型。

**「方案」** 作者介绍道，vLLM Ascend 现已通过多层级的原生插件架构深度融入 vLLM 栈中。在平台与多进程运行时层，NPUPlatform 和 \`vllm.general\_plugins\` 协同工作，在不破坏 API 服务器进程的前提下动态加载升腾运行时管理、通信和权重的初始化。在模型与算力层，项目利用 \`@CustomOp.register\_oot\` 进行算子替换与 Cube 友好的布局重打包，通过 \`PluggableLayer\` 实现多算子复合层融合，并借助 Triton 调度器在 \`nn.Module\` 外部重定向内核。此外，该架构通过可插拔的 KV 缓存数据类型、异构 \`KVCacheSpec\` 描述符以及 \`AscendKVCacheConfigBuilder\` 自定义了 KV 缓存管理，并通过免编译的 \`BreakableACLGraphWrapper\` 和可更新图（UpdatableGraph）实现了静态图捕获与原地刷新。

**「启示」** 作者总结认为，通过将临时性补丁逐步沉淀为上游标准扩展钩子，并结合跨仓库的接口静态分析和双基准 CI，硬件后端能够在保持 Day-0 前沿模型交付速度的同时，确保与 vLLM 核心演进保持长期稳定同步。

**标签**: `#plugin-architecture`, `#llm-serving`, `#hardware-acceleration`, `#software-engineering`, `#python`

---
{% endraw %}
