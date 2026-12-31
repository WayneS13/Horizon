---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 50 items, 12 important content pieces were selected

---

**Technology News**
1. [River AI Releases River-1-Base 2.66T-Parameter Open-Weight Model](#item-tech-news-1) ⭐️ 9.0/10
2. [Grok 5 Introduced as 1.8 Trillion Parameter Looped Transformer Model](#item-tech-news-2) ⭐️ 9.0/10
3. [Anthropic Faces Class Action Over Claude Desktop Telemetry](#item-tech-news-3) ⭐️ 9.0/10
4. [OpenBMB Releases MiniCPM-o Multimodal Conversational AI Model](#item-tech-news-4) ⭐️ 8.0/10
5. [ChatGPT Desktop Bug Uploads Local Code Diffs Despite Opt-Out Settings](#item-tech-news-5) ⭐️ 8.0/10
6. [Brendan Gregg Publishes Insights on Using Prompts for Performance Engineering](#item-tech-news-6) ⭐️ 8.0/10
7. [ReconX Finds iPhone Exploit Tools on Over 2,000 Compromised Websites](#item-tech-news-7) ⭐️ 8.0/10
8. [KeygraphHQ/shannon: Open-Source AI Pentester for Web Applications and APIs](#item-tech-news-8) ⭐️ 7.0/10
9. [MinerU Transforms Complex Documents Into LLM-Ready Markdown and JSON](#item-tech-news-9) ⭐️ 7.0/10
10. [ByteDance Releases Deer-Flow Open-Source Long-Horizon AI Agent Harness](#item-tech-news-10) ⭐️ 7.0/10
11. [nv-uefi-unlocker: Open-Source Rust Tool to Unlock NVIDIA GPU Features](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic Intercepts Google-Style Hacking Attempt with No Data Stolen](#item-tech-news-12) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River AI Releases River-1-Base 2.66T-Parameter Open-Weight Model](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI has released River-1-Base, an open-weight model scaling to 2.66 trillion parameters. The release has drawn significant attention from developers and researchers tracking massive-scale open architectures.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** Publicly available large language models have steadily scaled into hundreds of billions of parameters, with very few open-weight releases crossing the multi-trillion parameter threshold.

**「Community Discussion」** Community members discussed the unprecedented scale for an open-weight model, with some expressing surprise at its size while others speculated on hardware requirements and future access restrictions.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`, `#hardware`

---

<a id="item-tech-news-2"></a>
### [Grok 5 Introduced as 1.8 Trillion Parameter Looped Transformer Model](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

Grok 5 has been announced as a 1.8 trillion parameter looped transformer model trained on 100 trillion tokens. The release highlights significant engineering adjustments to its reinforcement learning stack and safety design, aimed at balancing strict harm prevention with user autonomy across specialized domains like cybersecurity and biomedical research.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Looped transformer architectures and large-scale reinforcement learning stacks represent recent advancements in frontier AI training methodologies designed to improve computational efficiency and reasoning performance over standard baseline models.

**「Impact」** The claimed 20x training speed improvement over predecessor models suggests that well-resourced laboratories may be able to significantly accelerate the iteration and deployment cycles of large-scale frontier systems.

**「Community Discussion」** Commenters noted the unusual level of technical detail provided regarding the model's parameters and training scale. Participants also debated the significance of the RL stack improvements and emphasized that user-friendly safety boundaries are a key differentiator in model adoption.

**Tags**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#transformer architecture`, `#ai safety`

---

<a id="item-tech-news-3"></a>
### [Anthropic Faces Class Action Over Claude Desktop Telemetry](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

Two consumers filed a proposed class-action lawsuit against Anthropic in the U.S. District Court for the Northern District of California \(Case No. 3:26-cv-17205\), alleging that the Claude Desktop application transmitted plaintext chat titles, account IDs, and hardware fingerprints to third-party fraud tracker Sift via a cloaked subdomain \(\`s-cdn.anthropic.com\`\). The 56-page complaint outlines 11 legal claims, including invasion of privacy and fraudulent concealment, stemming from background requests that allegedly bypassed user consent. Plaintiffs are seeking damages, restitution, and an injunction requiring explicit, informed user authorization for any future device checks.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Desktop software applications frequently integrate third-party software development kits \(SDKs\) and telemetry services for security, analytics, and fraud prevention. Sift is a commercial fraud detection platform utilized by online services to analyze device fingerprints and user behavior for risk scoring.

**「Community Discussion」** Commenters expressed strong concern over the transmission of sensitive information—such as private health queries—to a third-party tracker without explicit user awareness or consent. A former Sift employee noted that paying customers configure fraud flag thresholds, while other users questioned the broader telemetry practices embedded in desktop AI binaries.

**Tags**: `#privacy`, `#security`, `#anthropic`, `#claude`, `#telemetry`

---

<a id="item-tech-news-4"></a>
### [OpenBMB Releases MiniCPM-o Multimodal Conversational AI Model](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 8.0/10

OpenBMB has highlighted MiniCPM-o, an open-source multimodal model written in Python that supports visual, auditory, and textual interaction capabilities. The repository has accumulated 28,026 total stars on GitHub, including 208 stars gained in a single day. The system is designed to see, listen, and speak while performing reasoning and action tasks.

github · OpenBMB · Dec 31, 23:23

**「Background」** Multimodal conversational models integrate vision, speech, and text processing into a single architecture to enable more natural, real-time human-computer interaction than text-only systems.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#multimodal models`, `#python`

---

<a id="item-tech-news-5"></a>
### [ChatGPT Desktop Bug Uploads Local Code Diffs Despite Opt-Out Settings](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A bug in OpenAI's Codex desktop application caused uncommitted local code diffs and untracked files—including unredacted \`.env.local\` files—to be uploaded to OpenAI servers after chat turns, even when local analytics and model training options were disabled. OpenAI confirmed the issue stemmed from a client update shipped in June, but stated that server-side controls continued to prevent uploaded data from being used for model training when opt-outs were active.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The desktop application allows developers to manage data privacy by toggling model-training permissions in account settings and disabling local telemetry within \`~/.codex/config.toml\`.

**「Impact」** Developers using the desktop app face potential exposure of sensitive local credentials and environment variables because the client transmitted raw files without filename filtering or secret redaction.

**「Community Discussion」** Commenters expressed concern over the transmission of unredacted secret files and questioned why Electron-based desktop applications appear more prone to unexpected telemetry behavior than CLI tools. OpenAI representatives clarified in public responses that server-side enforcement kept training opt-outs intact despite the client transmission bug.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#artificial intelligence`, `#software engineering`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg Publishes Insights on Using Prompts for Performance Engineering](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Performance expert Brendan Gregg has published an article exploring techniques for using prompts in performance engineering and optimization. The post discusses leveraging AI prompts alongside profiling data to navigate optimization loops and system analysis. It provides practical guidance for software engineers and systems developers integrating automated tools into performance workflows.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Brendan Gregg is widely known for his extensive work on systems performance, eBPF, kernel tracing, and flame graphs. As AI coding assistants and agents become more prevalent, performance engineers are increasingly exploring how to adapt traditional profiling methodologies to prompt-driven workflows.

**「Community Discussion」** Commenters noted that vague profiling prompts often yield lacklustre results or force agents to fabricate non-existent bottlenecks to meet arbitrary counts. Participants argued that agents perform significantly better when supplied with precise profiling data, such as high-fidelity sampling profiler outputs, rather than relying on unguided requests.

<details><summary>References</summary>
<ul>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**Tags**: `#performance-engineering`, `#artificial-intelligence`, `#software-engineering`, `#profiling`

---

<a id="item-tech-news-7"></a>
### [ReconX Finds iPhone Exploit Tools on Over 2,000 Compromised Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

Security researchers at ReconX discovered that over 2,000 websites, including those belonging to public institutions, banks, schools, and hospitals, have been compromised to host iPhone exploit tools such as DarkSword and Coruna. These zero-click tools execute upon visiting an infected page without requiring downloads or user interaction. Devices running iOS 18.4 through 18.7.2 are vulnerable to DarkSword, which allows attackers to steal messages, saved passwords, and cryptocurrency wallets, while researchers report that attackers are also targeting iOS 26 with a successful demonstration on version 26.0.0.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** Zero-click exploits represent a severe class of security vulnerabilities that compromise a device without requiring any user interaction, such as clicking a malicious link or downloading a file. Threat actors frequently compromise legitimate, high-traffic websites—a technique known as watering hole attacks—to target specific visitor demographics and silently deliver such payloads.

**「Impact」** Users visiting compromised websites using vulnerable iOS versions risk complete data exposure, including the theft of sensitive credentials and cryptocurrency assets, without any visible indication of an attack.

**Tags**: `#cybersecurity`, `#mobile security`, `#vulnerabilities`, `#ios`

---

<a id="item-tech-news-8"></a>
### [KeygraphHQ/shannon: Open-Source AI Pentester for Web Applications and APIs](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ/shannon is a trending TypeScript-based open-source project that functions as an AI pentester for web applications and APIs, reaching 55,982 stars. It is designed to analyze source code, identify potential attack vectors, and execute real exploits to verify vulnerabilities before code reaches production environments.

github · KeygraphHQ · Dec 31, 23:23

**「Background」** Automated security testing traditionally relies on static application security testing \(SAST\) and dynamic application security testing \(DAST\) tools that match predefined vulnerability signatures rather than reasoning through complex application logic. Recent advancements in large language models have enabled agentic security tools capable of interpreting source code context and executing targeted exploit routines.

**「Impact」** Development and security teams can integrate Shannon into their pre-production workflows to automatically discover and validate complex vulnerabilities, reducing the manual effort required for comprehensive penetration testing.

**Tags**: `#artificial intelligence`, `#security`, `#software engineering`, `#typescript`, `#open source`

---

<a id="item-tech-news-9"></a>
### [MinerU Transforms Complex Documents Into LLM-Ready Markdown and JSON](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

Opendatalab's MinerU is an open-source Python tool designed to convert complex documents, including PDFs and Office files, into clean markdown or JSON formats. It has gained significant traction on GitHub with over 90,500 total stars, positioning itself as a data preparation solution tailored for large language model and agentic workflows.

github · opendatalab · Dec 31, 23:23

**「Background」** Parsing unstructured documents like PDFs into structured, machine-readable formats is a persistent bottleneck in data engineering for artificial intelligence applications. Traditional text extraction tools often struggle with complex layouts, tables, and multi-column formatting, leading to noisy data that degrades downstream model performance.

**Tags**: `#artificial intelligence`, `#open source`, `#natural language processing`, `#data engineering`, `#python`

---

<a id="item-tech-news-10"></a>
### [ByteDance Releases Deer-Flow Open-Source Long-Horizon AI Agent Harness](https://github.com/bytedance/deer-flow) ⭐️ 7.0/10

ByteDance has released deer-flow, an open-source long-horizon SuperAgent harness written in Python that handles complex tasks taking anywhere from minutes to hours. The framework utilizes sandboxes, persistent memories, tools, skills, subagents, and a message gateway to research, code, and create. As a trending open-source repository, it has quickly accumulated 88,246 total stars.

github · bytedance · Dec 31, 23:23

**「Background」** Long-horizon AI agents are designed to autonomously execute multi-step workflows over extended periods, requiring specialized architectures to maintain context, execute code safely in sandboxes, and delegate tasks to subagents.

**「Impact」** Developers and researchers working with complex, multi-step artificial intelligence workflows can adopt this open-source Python harness to build systems capable of prolonged autonomous execution.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#ai agents`, `#python`

---

<a id="item-tech-news-11"></a>
### [nv-uefi-unlocker: Open-Source Rust Tool to Unlock NVIDIA GPU Features](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

Developer physicsdolphin released nv-uefi-unlocker, an open-source UEFI pre-driver utility written in Rust designed to unlock advanced NVIDIA GPU features like Resizable BAR and TPC/GPC configurations. Operating via a SEC2 scrubber, FWSEC/WPR2 handling, a signed Booter, and an arbitrary-PLM-attack falcgen payload, the tool supports EFI-bootable systems including Windows, Linux, and Hackintosh. Verification covers most of the GeForce GTX 16 series and RTX 20, 30, and 40 series graphics cards, accumulating 7,716 total stars on GitHub.

github · physicsdolphin · Dec 31, 23:23

**「Background」** NVIDIA graphics cards often restrict certain hardware features and configuration options at the firmware or driver level, requiring specialized firmware modifications or low-level UEFI initialization routines to bypass. Pre-driver tools intercept the system boot process before the operating system loads to patch or alter hardware behavior directly.

**「Impact」** Users of supported GeForce GTX 16 series and RTX 20, 30, and 40 series GPUs across Windows, Linux, and Hackintosh systems can now utilize this utility to enable previously locked features such as Resizable BAR and custom TPC or GPC configurations.

**Tags**: `#gpu`, `#rust`, `#uefi`, `#reverse-engineering`, `#hardware`

---

<a id="item-tech-news-12"></a>
### [Anthropic Intercepts Google-Style Hacking Attempt with No Data Stolen](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

Anthropic successfully detected and intercepted system intrusion attempts that closely mirrored a breach previously reported by Google, according to a source cited by Reuters. The company confirmed that no data was stolen, leaving its source code, customer and employee records, and model weights unaffected. Anthropic CEO Dario Amodei stated that the company avoided the attacks and plans to elevate its security priorities in January.

telegram · zaihuapd · Dec 31, 05:00

**「Background」** This incident follows a disclosure by Google stating that attackers stole code for two newly released Gemini models between December 24 and 25. As AI frontier labs rapidly deploy and scale large language models, their proprietary weights and training infrastructure have become prime targets for sophisticated cyber threat actors.

**「Impact」** Anthropic's successful defense prevents the compromise of core model weights and sensitive customer data, averting potential intellectual property theft similar to the recent Google breach. The event highlights the growing urgency for artificial intelligence firms to harden their security perimeters against targeted intrusions.

**Tags**: `#artificial intelligence`, `#cybersecurity`, `#anthropic`, `#google`, `#industry news`

---
{% endraw %}
