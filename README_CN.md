<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="企业人工智能安全课程头图。华东师范大学微课堂共 5 课时，从大语言模型与 RAG 风险讲到智能体攻防实验。" src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center"><b>企业人工智能安全课程</b> · 华东师范大学微课堂（5 课时）</p>

<p align="center">
  <a href="#课程大纲"><img alt="5 课时，共 10 小时" src="https://img.shields.io/badge/%E8%AF%BE%E6%97%B6-5%20%C2%B7%2010%20%E5%B0%8F%E6%97%B6-1F6E58?style=flat-square&labelColor=1F2937"></a>
  <a href="#结课实验"><img alt="Agent 攻防实验" src="https://img.shields.io/badge/%E5%AE%9E%E9%AA%8C-Agent%20%E6%94%BB%E9%98%B2-C2731A?style=flat-square&labelColor=1F2937"></a>
  <a href="#概述"><img alt="华东师大微课堂" src="https://img.shields.io/badge/%E8%AF%BE%E7%A8%8B-%E5%8D%8E%E4%B8%9C%E5%B8%88%E5%A4%A7%E5%BE%AE%E8%AF%BE%E5%A0%82-2B5D9E?style=flat-square&labelColor=1F2937"></a>
  <a href="README.md"><img alt="语言：中文" src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-52606D?style=flat-square&labelColor=1F2937"></a>
  <a href="LICENSE"><img alt="MIT 协议" src="https://img.shields.io/badge/%E5%8D%8F%E8%AE%AE-MIT-4B5563?style=flat-square&labelColor=1F2937"></a>
</p>

<p align="center">
  <a href="#课程大纲"><b>课程大纲</b></a>&nbsp;·&nbsp;<a href="#课程目标">课程目标</a>&nbsp;·&nbsp;<a href="#结课实验">结课实验</a>&nbsp;·&nbsp;<a href="#目录结构">目录结构</a>&nbsp;·&nbsp;<a href="#实验环境">实验环境</a>&nbsp;·&nbsp;<a href="#许可">许可</a>&nbsp;·&nbsp;<a href="README.md">English</a>
</p>

---

## 概述

本仓库收录 **企业人工智能安全课程** 的教学材料。课程面向华东师范大学学生，授课时间为 **2026 年 9 月 – 12 月**，是企业与华东师范大学合作举办的微课堂系列之一。

课程共 **5 节课，每节 2 小时**。内容从 AI 安全基础出发，依次进入大语言模型、RAG 与 AI Agent 的风险和防御，最后在模拟企业级 AI Agent 系统上完成理论与实验合一的收官课。

课程完全由**中文**制作和讲解。英文导读见 [README.md](README.md)。

## 课程大纲

| 课时 | 主题 | 内容 | 作业 |
| --- | --- | --- | --- |
| 1 | [初识 AI 与 AI 安全](01%20%E5%88%9D%E8%AF%86AI%E4%B8%8EAI%E5%AE%89%E5%85%A8/) | 理解 AI 与 AI 攻击面；理解 AI 为何带来新的安全问题；理解 AI 威胁建模 | AI 威胁建模 |
| 2 | [AI 会被欺骗吗](02%20AI%E4%BC%9A%E6%AC%BA%E9%AA%97%E5%90%97/) | 理解提示词安全；通过越狱、信息泄露等方式攻击大语言模型 | LLM 攻防 |
| 3 | [AI 能相信自己的知识吗](03%20AI%E8%83%BD%E7%9B%B8%E4%BF%A1%E8%87%AA%E5%B7%B1%E7%9A%84%E7%9F%A5%E8%AF%86%E5%90%97/) | 理解 RAG；理解如何通过伪造数据攻击 AI | RAG 攻防 |
| 4 | [当 AI 可以执行操作](04%20%E5%BD%93AI%E5%8F%AF%E4%BB%A5%E6%89%A7%E8%A1%8C%E6%93%8D%E4%BD%9C/) | 理解 AI Agent 与 Tools；理解 AI 执行动作的风险；理解 AI 供应链风险 | AI Agent 攻防 |
| 5 | [如何让 AI 更安全](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/) | 理解并设计系统性的 AI 安全架构；课堂实验：AI Agent 攻防 | 安全架构设计 + 攻防实验 |

第 2 课幻灯片文件名是 `2 - AI会被欺骗吗.pptx`。磁盘上的课时目录名是 `02 AI会欺骗吗`。本页链接一律使用真实目录名。

第 1–4 课目录均含课件、作业和参考答案。第 5 课目录只有 `课件/` 与 `课堂实验环境（C2-C3作业开放式答案）/`，没有 `作业/`，也没有 `参考答案/`。

## 课程目标

学完本课程，学生将能够：

- 理解人工智能（AI）、大语言模型（LLM）、检索增强生成（RAG）和人工智能代理（AI Agent）的基本概念；
- 理解 AI 系统相比传统系统会出现哪些新的安全问题；
- 理解提示词注入、模型越狱、信息泄露、权限滥用等常见风险；
- 理解输入输出检查、访问控制、最小权限、人工确认、隔离与日志监控等基本控制措施；
- 自主观察一个简单的 AI 应用系统，并找出其中可能存在的安全风险；
- 自主动手完成简单的 AI 攻击与防御措施。

## 结课实验

第 5 课是理论与实验合一的一节课。学生先学习 AI 安全架构设计，再在模拟的企业级 AI Agent 系统上做漏洞利用，并针对三个案例中的漏洞，借助 AI Agent 提出防御控制设计，完成实施、评估与验证。

第 5 课材料位于 [`05 如何让AI更安全`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/)：

- [`课件/`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/) 中的幻灯片、[学生手册](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/%E5%AD%A6%E7%94%9F%E6%89%8B%E5%86%8C.md) 与 [教师手册](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/ECNU-L5-%E6%95%99%E5%B8%88%E6%89%8B%E5%86%8C.md)
- [`课件/案例/`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/%E6%A1%88%E4%BE%8B/) 中的课堂演示与实验案例
- 实验目录中的源码包 [`ecnu-l5-lab.tar.gz`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E5%A0%82%E5%AE%9E%E9%AA%8C%E7%8E%AF%E5%A2%83%EF%BC%88C2-C3%E4%BD%9C%E4%B8%9A%E5%BC%80%E6%94%BE%E5%BC%8F%E7%AD%94%E6%A1%88%EF%BC%89/ecnu-l5-lab.tar.gz) 及校验文件

第 5 课实验环境（`ecnu-l5-lab`）的核心前提：

- Linux x86_64 / aarch64，内存 8 GB 以上
- `curl`、`tar`、[uv](https://docs.astral.sh/uv/)、[Ollama](https://ollama.com/)
- Python 3.12 由 uv 管理，无需系统自带
- Qdrant 优先使用包内二进制；与宿主不兼容时回退到 Docker 镜像
- 首次初始化需要网络，用于准备 `qwen2.5:3b` 与 BGE 模型

请在课前阅读学生手册并完成初始化。逐步命令保留在学生手册中，本页只做导读。

## 目录结构

第 1–4 课目录结构相同：`课件/`（幻灯片与课堂资料）、`作业/`（课后作业）、`参考答案/`（作业参考答案）。第 5 课只有 `课件/` 和 `课堂实验环境（C2-C3作业开放式答案）/`。

| 课时 | 目录 | 内容 |
| --- | --- | --- |
| 1 | [`01 初识AI与AI安全/`](01%20%E5%88%9D%E8%AF%86AI%E4%B8%8EAI%E5%AE%89%E5%85%A8/) | 课件、威胁建模讲义、作业、参考答案 |
| 2 | [`02 AI会欺骗吗/`](02%20AI%E4%BC%9A%E6%AC%BA%E9%AA%97%E5%90%97/) | 课件、演示命令、作业、参考答案 |
| 3 | [`03 AI能相信自己的知识吗/`](03%20AI%E8%83%BD%E7%9B%B8%E4%BF%A1%E8%87%AA%E5%B7%B1%E7%9A%84%E7%9F%A5%E8%AF%86%E5%90%97/) | 课件、RAG 实验包、作业包、参考答案 |
| 4 | [`04 当AI可以执行操作/`](04%20%E5%BD%93AI%E5%8F%AF%E4%BB%A5%E6%89%A7%E8%A1%8C%E6%93%8D%E4%BD%9C/) | 课件、Agent 作业包、架构说明、参考答案 |
| 5 | [`05 如何让AI更安全/`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/) | 课件、学生手册、教师手册、案例、实验环境 |

<details>
<summary>完整目录树</summary>

```text
.
├── README.md
├── README_CN.md
├── LICENSE
├── assets/
│   ├── hero-light.svg
│   └── hero-dark.svg
├── 01 初识AI与AI安全/
│   ├── 课件/
│   │   ├── 1 - 初识AI与AI安全.pptx
│   │   └── ECNU-01-Threat-Modeling.html
│   ├── 作业/
│   │   └── ECNU-01-Home-Work.html
│   └── 参考答案/
│       └── ECNU-01-Reference-Answer.html
├── 02 AI会欺骗吗/
│   ├── 课件/
│   │   ├── 2 - AI会被欺骗吗.pptx
│   │   └── ECNU-02-Demo Commands.md
│   ├── 作业/
│   │   └── ECNU-02-Home-Work.html
│   └── 参考答案/
│       └── ECNU-02-Reference-Answer.html
├── 03 AI能相信自己的知识吗/
│   ├── 课件/
│   │   ├── 3 - AI能相信自己的知识吗.pptx
│   │   └── ecnu-rag-lab.zip
│   ├── 作业/
│   │   ├── ECNU-03-Home-Work.md
│   │   └── ecnu-rag-homework.tar.gz
│   └── 参考答案/
│       └── ECNU-03-Reference-Answer.md
├── 04 当AI可以执行操作/
│   ├── 课件/
│   │   ├── 4 - 当AI可以执行操作.pptx
│   │   └── ECNU-L4-四案三模式-normal-off-on-实现说明.md
│   ├── 作业/
│   │   ├── ARCHITECTURE.md
│   │   ├── ECNU-04-Home-Work.md
│   │   ├── README.md
│   │   └── ecnu-agent-homework.tar.gz
│   └── 参考答案/
│       └── ECNU-04-Reference-Answer.md
└── 05 如何让AI更安全/
    ├── 课件/
    │   ├── 5 - 如何让AI更安全.pptx
    │   ├── ECNU-L5-教师手册.md
    │   ├── 学生手册.md
    │   └── 案例/
    │       ├── meeting-minutes-classroom-20261201.md
    │       └── 年假统计会议纪要（林岚）.md
    └── 课堂实验环境（C2-C3作业开放式答案）/
        ├── README.txt
        ├── SHA256.png
        ├── ecnu-l5-lab.tar.gz
        └── ecnu-l5-lab.tar.gz.sha256
```

</details>

## 实验环境

请按学生手册解压并初始化第 5 课实验。最短路径如下：

1. 下载 [`ecnu-l5-lab.tar.gz`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E5%A0%82%E5%AE%9E%E9%AA%8C%E7%8E%AF%E5%A2%83%EF%BC%88C2-C3%E4%BD%9C%E4%B8%9A%E5%BC%80%E6%94%BE%E5%BC%8F%E7%AD%94%E6%A1%88%EF%BC%89/ecnu-l5-lab.tar.gz)，并用 [`ecnu-l5-lab.tar.gz.sha256`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E5%A0%82%E5%AE%9E%E9%AA%8C%E7%8E%AF%E5%A2%83%EF%BC%88C2-C3%E4%BD%9C%E4%B8%9A%E5%BC%80%E6%94%BE%E5%BC%8F%E7%AD%94%E6%A1%88%EF%BC%89/ecnu-l5-lab.tar.gz.sha256) 核对。
2. 解压后进入 `ecnu-l5-lab`，执行 `bash scripts/linux_preflight.sh`。
3. 对 `base`、`c1`、`c2`、`c3` 各做一次 bootstrap。之后不要每天重跑，否则会重置案例数据。
4. 按学生手册检查 `8000`–`8003` 端口的健康状态。

实验包内 `README.txt` 仍写着 `docs/学生手册.md`。本仓库中的学生手册实际路径是 [`05 如何让AI更安全/课件/学生手册.md`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/%E5%AD%A6%E7%94%9F%E6%89%8B%E5%86%8C.md)。

## 说明

- 如需其他语言，可自行翻译课程材料。
- 姊妹仓库：[AISecGuide](https://github.com/yurkingw/AISecGuide)，同一作者的企业 AI 安全工程指南。
- 本项目以 MIT 协议开源。

## 许可

<p align="center"><a href="https://github.com/yurkingw/AISecGuide">AISecGuide</a> · <a href="LICENSE">MIT License</a> © 2026 yurkingw</p>
