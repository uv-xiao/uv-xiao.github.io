---
layout: about
title: About
permalink: /
subtitle:
lang: en
nav: false
language_switch:
  - label: English
    url: /
    active: true
  - label: 中文
    url: /zh/

profile:
  align: right
  image: self_at_fuzhou.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p><span class="profile-name-en">Youwei Xiao</span> <span class="profile-name-zh">肖有为</span></p>
    <p>School of Integrated Circuits</p>
    <p>Peking University</p>
    <p>Beijing, China</p>
    <p class="profile-status">Final-year Ph.D., expected 2027</p>

news: true # includes a list of news items
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
---

I am a final-year Ph.D. candidate at the School of Integrated Circuits, Peking University, advised by Prof. [Yun Liang](https://ericlyun.me), and a Large Language Model Algorithm Intern at ByteDance Seed. My research pursues **compiler-driven hardware-software co-design for agile chips**.

<p class="availability">I am expected to graduate in 2027 and am open to industry positions (especially top-talent programs). If you are aware of suitable or well-matched positions, please feel free to contact me via <a href="mailto:shallwexiao@gmail.com">email</a>.</p>

My current work builds an end-to-end agent and post-training stack for dataflow and emerging chip architectures—spanning evaluation environments, chip toolchains, test-time scaling, and model training. On the systems side, it combines extensible real-silicon and isomorphic virtual-chip benchmarks (with mechanical anti-cheat, roofline scoring, and precision verification) with a silicon-calibrated microarchitecture simulator and a Lean 4 formal verification loop that give agents fast, rigorous feedback. On the model side, it integrates layered hardware skills, playbooks, and Copilot-driven test-time scaling with SFT, model merging, on-policy distillation, and real-silicon RL, coordinated via multi-agent experimentation and resource orchestration. The goal is a repeatable methodology that enables models and agents to rapidly acquire expert-level programming, verification, and optimization capabilities on brand-new chip architectures.

**Architecture description and exploration.** I combine compiler analysis, formal methods, and architecture DSLs to represent and search design spaces, and to connect customized hardware to programmable software.

- [ISAMORE](https://doi.org/10.1145/3779212.3790162) (ASPLOS 2026 Best Paper) discovers reusable custom instructions from equivalent program fragments.
- [ScaleISA](https://doi.org/10.1145/3845814.3850048) (ASPLOS 2027) extends that line to MLIR, identifying scalable instructions by multi-level e-graph anti-unification.
- [Cayman](https://doi.org/10.1109/DAC63849.2025.11132875) (DAC 2025) identifies accelerator opportunities in complete applications while co-optimizing control flow and data access.
- [APS/Aquas](https://aps.ericlyun.me) (ICCAD 2025/2026) describes customized architectures through DSLs and exposes them through complete hardware/software compiler stacks.

**Chip DSL and compilation.** I design DSLs and intermediate representations at multiple abstraction levels, then build compilation and synthesis passes for timing, microarchitecture, implementation selection, mapping, and scheduling.

- [Hector](https://github.com/pku-liang/Hector) (ICCAD 2022) provides a multi-level MLIR foundation for hardware synthesis.
- [Cement](https://github.com/pku-liang/Cement) (FPGA 2024) couples the cycle-deterministic CmtHDL DSL with the CmtC compiler for timing analysis and control synthesis.
- [Clay](/projects/clay/) (ICCAD 2025) automates microarchitecture-aware ASIP instruction customization.
- [SkyEgg](/assets/pdf/skyegg_asplos27.pdf) (ASPLOS 2027) jointly optimizes heterogeneity-aware implementation selection and scheduling with e-graphs.

**Compiler optimization and LLM systems.**

- [EggMind](https://openreview.net/forum?id=8fwlTxDgf1) (ICLR 2027) synthesizes reusable equality-saturation strategies with LLM guidance.
- [IntelliC](https://github.com/uv-xiao/IntelliC) studies inspectable compiler representations for human-model collaboration.
- [Spine](https://github.com/arch-of-shadow/spine) organizes verification-bounded co-synthesis across design intent, architecture, compiler, hardware, and execution evidence.
- [PTO Runtime](https://github.com/hw-native-sys/simpler) supports dynamic kernel fusion and distributed execution of compiled task graphs on Ascend chips and LingQu SuperPods.
- [Hive](https://arxiv.org/abs/2604.17353) provides infrastructure for multi-agent inference workloads.

**Academic service.** I serve on the Student Technical Program Committee of MICRO 2026 and the Technical Program Committee of MLCAD 2026. I also reviewed journal submissions for IEEE TCAD and ACM TECS in 2024.
