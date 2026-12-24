---
layout: about
title: 关于
display_title: 肖有为
permalink: /zh/
subtitle:
lang: zh-CN
nav: false
language_switch:
  - label: English
    url: /
  - label: 中文
    url: /zh/
    active: true

profile:
  align: right
  image: self_at_fuzhou.jpg
  image_circular: true
  more_info: >
    <p><span class="profile-name-en">Youwei Xiao</span> <span class="profile-name-zh">肖有为</span></p>
    <p>北京大学集成电路学院</p>
    <p>北京，中国</p>
    <p class="profile-status">博士最后一年，预计 2027 年毕业</p>

news: true
selected_papers: true
social: true
---

我是北京大学集成电路学院博士最后一年的研究生，导师为 [梁云](https://ericlyun.me) 教授；同时在 ByteDance Seed 担任大语言模型算法实习生。我的研究方向是 **编译器与软硬件协同优化、大模型驱动编译优化与算子生成**。

<p class="availability">我预计于 2027 年毕业，并在寻找业界职位（尤其是顶尖人才计划）。如果您知道合适或匹配的机会，欢迎通过<a href="mailto:shallwexiao@gmail.com">邮件</a>联系我。</p>

我当前的工作围绕数据流等新型芯片架构，构建了一套端到端的 Agent 与后训练体系，贯通评测环境、芯片工具链、测试时扩展（TTS）与模型训练四个层面。在系统与工具链侧，搭建了覆盖真实芯片与同构虚拟芯片的可扩展评测基准（内置机械防作弊、理论峰值评分与数值精度校验），并配合经真实硅片校准的微架构仿真器与 Lean 4 形式化验证闭环，为 Agent 提供高速、可验证的反馈；在模型侧，将分层硬件知识、Playbook 与 Copilot 式测试时扩展，与 SFT、合模、在线蒸馏（OPD）及真卡 RL 深度结合，并通过多 Agent 实验与异构资源编排实现持续迭代。整体目标是沉淀一套可复用的方法论与工程体系，让模型和 Agent 能够在新芯片架构上快速获得专家级的编程、验证与优化能力。

**架构描述与探索。** 我结合编译分析、形式化方法和架构 DSL，表示并搜索设计空间，并把定制硬件能力连接到可编程软件。

- [ISAMORE](https://doi.org/10.1145/3779212.3790162)（ASPLOS 2026 最佳论文）从等价程序片段中发现可复用自定义指令。
- [ScaleISA](https://doi.org/10.1145/3845814.3850048)（ASPLOS 2027）是 ISAMORE 的 MLIR 拓展，通过多层次 e-graph 反合一发现可扩展自定义指令。
- [Cayman](https://doi.org/10.1109/DAC63849.2025.11132875)（DAC 2025）从完整应用中发现加速器机会，并协同优化控制流和数据访问。
- [APS/Aquas](https://aps.ericlyun.me)（ICCAD 2025/2026）通过 DSL 描述定制架构，并以完整软硬件编译栈暴露其可编程能力。

**芯片设计语言与编译。** 我在多个抽象层次设计领域专用语言和中间表示，并编写编译与综合 pass，用于优化时序、微架构、实现选择、映射与调度。

- [Hector](https://github.com/pku-liang/Hector)（ICCAD 2022）为硬件综合提供多层次 MLIR 基础。
- [Cement](https://github.com/pku-liang/Cement)（FPGA 2024）将周期确定的 CmtHDL 领域专用语言与具备时序分析、控制综合能力的 CmtC 编译器结合。
- [Clay](/projects/clay/)（ICCAD 2025）自动化微架构感知的 ASIP 指令定制。
- [SkyEgg](/assets/pdf/skyegg_asplos27.pdf)（ASPLOS 2027）使用 e-graph 联合优化异构感知的实现选择与调度。

**编译优化与 LLM 系统。**

- [EggMind](https://openreview.net/forum?id=8fwlTxDgf1)（ICLR 2027）使用大模型合成可复用的 equality-saturation 优化策略。
- [IntelliC](https://github.com/uv-xiao/IntelliC) 研究面向人与模型协作的可检查编译表示。
- [Spine](https://github.com/arch-of-shadow/spine) 以验证边界组织设计意图、架构、编译器、硬件与执行证据之间的协同生成。
- [PTO Runtime](https://github.com/hw-native-sys/simpler) 面向 Ascend 芯片和灵衢 SuperPod，支持编译任务图的动态算子融合与分布式执行。
- [Hive](https://arxiv.org/abs/2604.17353) 提供面向多智能体推理负载的基础设施。

**学术服务。** 担任 MICRO 2026 学生技术程序委员会委员和 MLCAD 2026 技术程序委员会委员；并于 2024 年为 IEEE TCAD 和 ACM TECS 提供期刊评审。
