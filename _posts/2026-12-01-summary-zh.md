---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> 从 11 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [量子格密码拟多项式算法与 Lean 4 形式化证明发布](#item-tech-news-1) ⭐️ 9.0/10
2. [Anthropic 的格密码学研究发现引发技术讨论](#item-tech-news-2) ⭐️ 8.0/10
3. [行业讨论前沿人工智能模型发展减速与节奏控制](#item-tech-news-3) ⭐️ 8.0/10
4. [Usb2shell：通过 USB 插件在 Linux 系统上获取 Root 权限](#item-tech-news-4) ⭐️ 8.0/10
5. [Cloudflare 开源 Clairic System One 文档提取模型](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [量子格密码拟多项式算法与 Lean 4 形式化证明发布](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 9.0/10

研究人员发布了一篇关于整格与模格的拟多项式量子算法论文，并将其配套形式化证明代码开源至 Lean 4 存储库中。社区讨论指出，该论文提出的算法渐近界非常高，目前对于 ML-KEM 和 ML-DSA 的参数集并不具备实用性。此次发布属于 Anthropic 形式化数学项目的一部分，其中包含了多篇关于格理论的论文及形式化成果。

hackernews · Skrillor · 11月30日 23:00 · [社区讨论](https://news.ycombinator.com/item?id=50707904)

**「背景」** 格密码学是后量子密码学的重要分支，其安全性依赖于高维格上困难问题的求解难度。长期以来，寻找高效的量子算法来解决整格与模格问题一直是密码学和理论计算机科学的核心研究方向。

**「影响」** 尽管相关算法在当前的具体参数下尚不具备实用攻击能力，但该研究及其 Lean 4 形式化证明为格密码学的理论分析与计算机辅助数学验证提供了重要的基础工作。

**「社区讨论」** 评论者指出这些算法具有“银河级”的渐近运行时间边界，并讨论了从早期生成近似文本的循环神经网络模型到如今能够输出数百页复杂数学证明的人工智能进展。

**标签**: `#quantum computing`, `#algorithms`, `#cryptography`, `#formal verification`, `#mathematics`

---

<a id="item-tech-news-2"></a>
### [Anthropic 的格密码学研究发现引发技术讨论](https://cirg.org/statements/1/) ⭐️ 8.0/10

社区对 Anthropic 关于格密码学及后量子安全算法研究结果的初步评估进行了讨论。评论指出，该研究打破了关于结构化格能够抵御渐近量子捷径的假设，表明针对结构化模格的最快量子攻击规模呈准多项式增长，而非此前认为的指数级增长。然而，当前尚无任何 NIST 安全目标在理论上被破解，且目前尚不存在密码学意义相关的量子计算机。

hackernews · nwcs · 11月30日 22:55 · [社区讨论](https://news.ycombinator.com/item?id=50707834)

**「背景」** 基于格的密码学是后量子密码学的重要数学基础之一，旨在抵御未来量子计算机对传统加密算法（如 RSA）的威胁。目前，NIST 的后量子密码标准主要采用了结构化格等数学结构。

**「社区讨论」** 评论者指出，尽管该发现指出了针对结构化格算法（如 ML-KEM 和 ML-DSA 的更大版本）的量子攻击新复杂度，但经典攻击以及对非结构化格的攻击并未发现改进，且非结构化格密码学的理论基础反而得到了加强。多位评论者强调，由于缺乏实际的量子计算机且攻击复杂度极高，该结果在短期内不会对现实安全构成威胁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/">Relax, Anthropic Probably Didn’t Break Encryption. | WIRED</a></li>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic ’s Findings on Lattice Cryptography</a></li>
<li><a href="https://www.aljazeera.com/economy/2026/12/1/anthropic-unveils-algorithm-that-could-theoretically-break-post-quantum-enc">Anthropic unveils method to theoretically break post - quantum ...</a></li>

</ul>
</details>

**标签**: `#Cryptography`, `#Post-Quantum Security`, `#Quantum Computing`, `#Security`

---

<a id="item-tech-news-3"></a>
### [行业讨论前沿人工智能模型发展减速与节奏控制](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

行业讨论再次聚焦于如何为前沿人工智能模型的开发设置减速或暂停机制，引发了关于生存风险、竞争动态及政策可行性的广泛探讨。支持与反对声音主要围绕技术竞争激烈程度、监管落地难度以及实验室自主放缓意愿展开。

hackernews · denysvitali · 11月30日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=50699609)

**「背景」** 随着前沿人工智能模型能力的迅速提升，学术界和产业界对超级智能可能带来的生存风险及安全管控问题的讨论日益增多，部分行业人士此前曾呼吁对先进 AI 研发实施主动限速或暂停。

**「社区讨论」** 评论区对“生存风险”的严肃性存在显着怀疑，部分用户认为此类表述类似于科幻情节；同时，多位网友指出在激烈的全球竞争环境下，非领先实验室或外部竞争者缺乏主动放慢脚步的动力，且历史表明相关倡议往往难以真正约束模型的连续发布。

**标签**: `#artificial intelligence`, `#ai safety`, `#machine learning`, `#industry trends`, `#policy`

---

<a id="item-tech-news-4"></a>
### [Usb2shell：通过 USB 插件在 Linux 系统上获取 Root 权限](https://usb2shell.com/) ⭐️ 8.0/10

Usb2shell 是一种针对 Linux 系统的物理攻击向量，它利用 Linux 内核 SCSI 驱动程序处理中的漏洞，使攻击者能够在锁屏或无人看管的系统上通过插入精心制作的 USB 设备在短时间内获得 root 权限。该漏洞已在 7.2.8 及更高版本的内核中得到修复，定期更新系统的用户通常已具备防护能力。与模拟键盘或鼠标的传统 BadUSB 攻击不同，该攻击直接针对底层驱动程序进行漏洞利用。

hackernews · matanyall · 11月30日 21:26 · [社区讨论](https://news.ycombinator.com/item?id=50706614)

**「背景」** 长期以来，Linux 系统在处理存储设备和文件系统时，通常假设物理连接的介质及其文件系统结构是可信的。这种信任使得底层驱动和文件系统解析代码中的漏洞能够被物理接入的恶意设备直接利用。

**「影响」** 物理接触过运行未修补内核的 Linux 系统的攻击者可以在几秒钟内无感知地获取 root 权限，建议管理员及时更新内核至修复版本或采用隔离 USB 设备的架构来降低风险。

**「社区讨论」** 评论者指出该漏洞超越了传统的 Rubber Ducky 模拟键盘鼠标攻击，是对内核 SCSI 驱动的直接利用，能在极短时间内攻陷锁屏设备。同时有讨论认为，像 Qubes OS 那样将 USB 设备隔离在非特权虚拟机中的架构可以有效限制此类内核漏洞的破坏范围。

**标签**: `#computer systems`, `#security`, `#linux`, `#hardware`, `#vulnerability`

---

<a id="item-tech-news-5"></a>
### [Cloudflare 开源 Clairic System One 文档提取模型](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare 推出了开源权重的 Clairic System One 文档提取模型，并采用 Apache 许可证发布。这一发布旨在为开发者提供开源的文档解析与 OCR 相关技术能力。

hackernews · reddmachine · 12月1日 03:08 · [社区讨论](https://news.ycombinator.com/item?id=50710269)

**「背景」** Cloudflare 的首款 System One 提取模型 Clairic 最初于 2026 年 10 月 19 日在 Workers AI 上以预览版形式发布，当时即计划随后发布开源权重版本。

**「社区讨论」** 社区用户对采用 Apache 许可证表示赞赏，并探讨了其在处理未知数量对象提取时的局限性以及与其他 OCR 方案的性能和价格对比。部分用户还分享了将此类模型融入本地 OCR 流水线的实践经验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opper.ai/cloudflare/clairic">Cloudflare : Clairic - API Pricing &amp; Capabilities</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#document extraction`, `#computer vision`

---