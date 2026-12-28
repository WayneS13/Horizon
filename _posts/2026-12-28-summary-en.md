---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: "en"
---

{% raw %}
> From 50 items, 8 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 Released with Bug Fixes and Crypto Updates](#item-tech-news-1) ⭐️ 8.0/10
2. [China's First Artificial Intelligence Law Draft Submitted for Review](#item-tech-news-2) ⭐️ 8.0/10
3. [Critical Cacti Vulnerability Allows Unauthenticated Admin Creation](#item-tech-news-3) ⭐️ 8.0/10
4. [NVIDIA Warp Framework Gains High Daily Star Growth on GitHub](#item-tech-news-4) ⭐️ 7.0/10
5. [MinerU Transforms Complex Documents Into LLM-Ready Formats](#item-tech-news-5) ⭐️ 7.0/10
6. [Running Linux on M4 Max Delivers Up to 2.8x Battery Life](#item-tech-news-6) ⭐️ 7.0/10
7. [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Teleoperation Skills](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [From Vendor Forks to Native Plugins in vLLM Ascend](#item-tech-blog-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 Released with Bug Fixes and Crypto Updates](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released, featuring an unprecedented volume of bug fixes and security updates accumulated over a 2.5-month cycle. The release also includes the project's initial response to vulnerabilities in classical cryptography, such as Finite Field and Elliptic Curve cryptography in 256-bit prime fields.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is a widely used suite of secure networking utilities based on the SSH protocol, providing encrypted communication sessions for remote system administration and file transfers.

**「Impact」** Administrators updating to OpenSSH 10.7 should review their configurations and prepare for changes, as the release addresses critical security fixes and begins adapting to emerging post-quantum cryptographic concerns.

**「Community Discussion」** Commenters discussed the absence of Ed448 support in classic or hybrid modes, questioned potential nonce reuse concerns with ECDSA, and noted concerns regarding the removal of compression features.

**Tags**: `#openssh`, `#security`, `#systems`, `#cryptography`, `#networking`

---

<a id="item-tech-news-2"></a>
### [China's First Artificial Intelligence Law Draft Submitted for Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China's first comprehensive Artificial Intelligence Law draft has been submitted to the National People's Congress Standing Committee for its initial review. Comprising 6 chapters and 81 articles, the draft establishes provisions for AI development, governance, and international cooperation, while setting up a full lifecycle risk prevention system, a tiered classification governance mechanism, and clear legal liabilities for safety violations.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** Legislative bodies and regulators globally have been working to establish binding legal frameworks to govern AI technologies, balancing industry innovation with national security and risk management.

**「Impact」** Organizations developing and deploying AI systems in China will need to prepare for compliance with new mandatory safety obligations, tiered risk classifications, and lifecycle regulatory oversight once the law is enacted.

**Tags**: `#artificial intelligence`, `#ai governance`, `#regulation`, `#law`

---

<a id="item-tech-news-3"></a>
### [Critical Cacti Vulnerability Allows Unauthenticated Admin Creation](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical vulnerability affecting Cacti versions 1.2.0 through 1.2.31 allows unauthenticated attackers to create permanent administrator accounts under specific server misconfigurations. Tracked as GHSA-qpc4-4j9q-wc9g with a CVSS score of 9.8, the flaw occurs when Nginx passes requests to PHP-FPM without first verifying whether the target file exists. A public proof-of-concept exploit is available, and no official patch has been released yet.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a widely used open-source network monitoring and graphing tool built on PHP, commonly deployed behind web servers like Nginx running PHP-FPM. Misconfigurations in how web servers handle path routing and script execution can sometimes expose internal application scripts to direct, unauthenticated access.

**「Impact」** Administrators managing Cacti instances on Nginx and PHP-FPM must immediately restrict web access, add file existence checks to their PHP server blocks, set cgi.fix\_pathinfo to 0, and audit existing user accounts and SNMP strings for unauthorized changes.

**Tags**: `#security`, `#vulnerability`, `#cacti`, `#nginx`, `#php-fpm`

---

<a id="item-tech-news-4"></a>
### [NVIDIA Warp Framework Gains High Daily Star Growth on GitHub](https://github.com/NVIDIA/warp) ⭐️ 7.0/10

NVIDIA's Warp Python framework experienced significant activity, gaining 680 stars in a single day to reach a total of 8,518 stars on GitHub. The framework is designed for GPU-accelerated simulation, robotics, and machine learning workloads. The trending status reflects heightened developer interest in its capabilities.

github · NVIDIA · Dec 28, 16:17

**「Background」** NVIDIA Warp is a Python framework that enables high-performance simulation and graphics pipelines by running spatially and temporally discretized code directly on the GPU. It bridges standard Python workflows with native GPU execution for tasks like physics simulation and robotics.

**「Impact」** Developers working on simulation, robotics, and machine learning can leverage Warp to prototype and execute GPU-accelerated workloads directly within Python environments.

**Tags**: `#python`, `#gpu acceleration`, `#robotics`, `#machine learning`, `#simulation`

---

<a id="item-tech-news-5"></a>
### [MinerU Transforms Complex Documents Into LLM-Ready Formats](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

Opendatalab's MinerU is an open-source Python repository that converts complex documents, including PDFs and Office files, into LLM-ready markdown and JSON formats. The project has gained significant traction on GitHub, reaching 88,005 total stars with a daily increase of 1,076 stars. It addresses data ingestion challenges specifically for agentic workflows.

github · opendatalab · Dec 28, 16:17

**「Background」** Large language models and AI agents require clean, structured text inputs to process documents effectively, but standard file formats like PDFs often preserve layout rather than semantic structure. Tools like MinerU bridge this gap by parsing complex layouts into machine-readable formats.

**「Impact」** Developers building RAG applications or agentic workflows can integrate MinerU to automate the conversion of unstructured documents into standardized markdown and JSON.

**Tags**: `#Artificial Intelligence`, `#Data Engineering`, `#Open Source`, `#Python`, `#Document Processing`

---

<a id="item-tech-news-6"></a>
### [Running Linux on M4 Max Delivers Up to 2.8x Battery Life](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

Running Linux on Apple's M4 Max chip achieves up to 2.8 times the battery life and significantly lower power consumption compared to macOS. Specifically, Linux idles at 2.56W compared to 4.78W on macOS, representing 46 percent less power and yielding an idle battery life of 39 hours versus 21 hours. These measurements were recorded under low screen brightness with 12-second sample intervals, benefiting from zero GPU wakeups for a static desktop and background tasks running solely on efficiency cores.

hackernews · cwaffles · Dec 28, 00:56 · [Discussion](https://news.ycombinator.com/item?id=51080048)

**「Background」** Apple Silicon chips deliver high performance per watt, but running alternative operating systems like Linux on them requires reverse-engineered drivers and community-led kernel development to manage hardware components such as power management units and CPU core states.

**「Community Discussion」** Commenters noted that these efficiency gains could make Linux-powered MacBooks premier developer laptops, though users still desire complete hardware enablement like Metal or Vulkan parity and hardware Total Store Ordering access outside of Rosetta.

**Tags**: `#Linux`, `#Apple Silicon`, `#Hardware`, `#Power Management`, `#Software Engineering`

---

<a id="item-tech-news-7"></a>
### [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Teleoperation Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

Unitree has open-sourced the pen-spinning and visual teleoperation skills for its Dex5-S dexterous hand, publishing the corresponding code across two GitHub repositories. The visual teleoperation setup uses a camera to capture hand skeletons and maps them in real time to the 22-degree-of-freedom robotic hand with a reported feedback latency of 2 to 3 milliseconds. Additionally, the system supports calibration, pausing, recording, and camera switching functions.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** Dexterous robotic hands require complex control algorithms to handle fine-motor tasks like manipulation and real-time motion retargeting from human operators. Visual teleoperation bridges human hand movements and robotic execution by translating optical tracking data into multi-joint actuation commands.

**「Impact」** Robotics and AI researchers can now access, evaluate, and build upon Unitree's low-latency teleoperation and dynamic manipulation code for the Dex5-S hardware platform.

**Tags**: `#robotics`, `#open source`, `#artificial intelligence`, `#hardware`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [From Vendor Forks to Native Plugins in vLLM Ascend](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 9.0/10

rss · vLLM Blog · Dec 28, 00:00

**「Background」** Running Ascend NPUs natively on vLLM previously required maintaining a lagging vendor fork or scattering device branches across the core codebase. To eliminate this maintenance burden, the Ascend team transitioned vllm-ascend into a native out-of-tree plugin architecture.

**「Solution」** The author explains how vllm-ascend achieves native hardware performance and Day-0 model support by leveraging deep extension hooks across the stack rather than duplicating upstream code. Across multi-process boundaries, NPUPlatform and general entry points wire in runtime management and out-of-tree model definitions without leaking device state. For operators and composite layers, tools like CustomOp.register\_oot and PluggableLayer map over 30 core blocks and allow complex fusions—such as DeepSeek's Multi-head Latent Attention—to run directly on CANN kernels. Additionally, the Triton Dispatcher rebinds kernel references declaratively, customized KV cache dtype handlers and heterogeneous specs manage complex memory layouts, and BreakableACLGraphWrapper enables compilation-free static graph capture.

**「Takeaway」** Co-designing deep, well-placed extension hooks with upstream vLLM enables hardware vendors to deliver Day-0 performance and custom execution modes without sacrificing standard APIs or maintaining lagging forks. This extensible plugin model offers a transferable blueprint for building scalable, hardware-accelerated serving architectures.

**Tags**: `#plugin-architecture`, `#llm-serving`, `#hardware-acceleration`, `#software-engineering`, `#python`

---
{% endraw %}
