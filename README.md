# 企业人工智能安全课程

> Enterprise AI Security: A Micro-Course for University Students

一门面向高校学生的企业人工智能安全课程：从 AI 安全基础出发，逐步走进大语言模型、RAG 与 AI Agent 的风险与防御，最后通过一个模拟企业级 AI Agent 系统完成完整的攻防实验。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Language: 中文](https://img.shields.io/badge/Language-%E4%B8%AD%E6%96%87-red.svg)]()

**[中文](#企业人工智能安全课程) | [English](#enterprise-ai-security-a-micro-course)**

## 课程背景

本课程是由一家企业与华东师范大学合作举办的微课堂课程系列之一，于 **2026 年 9 月 – 12 月** 面向华东师范大学高校学生讲授，共 5 节课（单课时 2 小时），循序渐进地介绍企业 AI 安全的相关知识与动手实践。

## 课程目标

通过整个课程，让学生直观地理解企业级 AI Agent 的风险与安全相关知识，开拓企业 AI 安全的知识面。

学完本课程，学生将能够：

- 理解人工智能（AI）、大语言模型（LLM）、检索增强生成（RAG）和人工智能代理（AI Agent）的基本概念；
- 理解 AI 系统相比于传统系统，会出现哪些新的安全问题；
- 理解提示词注入、模型越狱、信息泄露、权限滥用等 AI 系统常见风险，以及输入输出检查、访问控制、最小权限、人工确认、隔离与日志监控等 AI 系统基本控制措施；
- 能够自主观察一个简单的 AI 应用系统，并找出其中可能存在的安全风险；
- 能够自主动手完成简单的 AI 攻击与防御措施。

## 课程内容

| 课时 | 主题 | 内容 | 作业 |
| ---- | ---- | ---- | ---- |
| 1 | [初识 AI 与 AI 安全](01%20初识AI与AI安全/) | 理解 AI 和 AI 攻击面；理解 AI 为什么带来新的安全问题；理解 AI 威胁建模 | AI 威胁建模 |
| 2 | [AI 会被欺骗吗](02%20AI会欺骗吗/) | 理解提示词安全，利用越狱、信息泄露等方式攻击 LLM | LLM 攻防 |
| 3 | [AI 能相信自己的知识吗](03%20AI能相信自己的知识吗/) | 理解 RAG；理解如何通过伪造数据攻击 AI | RAG 攻防 |
| 4 | [当 AI 可以执行操作](04%20当AI可以执行操作/) | 理解 AI Agent 和 Tools；理解 AI 执行动作的风险；理解 AI 供应链风险 | AI Agent 攻防 |
| 5 | [如何让 AI 更安全](05%20如何让AI更安全/) | 理解并设计系统性的 AI 安全架构工程；课堂实验：AI Agent 攻防 | AI 安全架构设计 + 攻防实验 |

第 5 课是一节"理论 + 实验"合一的课：学生先学习 AI 安全架构设计，然后在一个模拟的企业级 AI Agent 系统上进行模拟漏洞利用（攻击），并针对三个案例的漏洞，借助 AI Agent 提出防御控制设计，完成实施、评估与验证。

## 目录结构

```text
.
├── 01 初识AI与AI安全/          # 课件、作业、参考答案
├── 02 AI会欺骗吗/              # 课件、作业、参考答案
├── 03 AI能相信自己的知识吗/    # 课件、作业、参考答案
├── 04 当AI可以执行操作/        # 课件、作业、参考答案
└── 05 如何让AI更安全/          # 课件、学生手册、教师手册、实验环境
    ├── 课件/                  # 含学生手册与教师手册
    │   └── 案例/              # 课堂演示与实验用案例文件
    └── 课堂实验环境（C2-C3作业开放式答案）/
        └── ecnu-l5-lab.tar.gz  # 第 5 课实验环境源码包
```

每节课的目录包含：

- `课件/`：课堂幻灯片（PPTX）及课堂资料；
- `作业/`：课后作业；
- `参考答案/`：作业参考答案。

## 实验环境要求

第 5 课的实验环境（`ecnu-l5-lab`）为源码包，运行时需要：

- Linux x86_64 / aarch64（内存 8 GB 以上）；
- `curl`、`tar`、[uv](https://docs.astral.sh/uv/)、[Ollama](https://ollama.com/)（Python 3.12 由 uv 管理，无需系统自带）；
- Qdrant（优先使用包内二进制，不兼容时自动回退到 Docker 镜像）。

详细初始化步骤见 [`05 如何让AI更安全/课件/学生手册.md`](05%20如何让AI更安全/课件/学生手册.md)。

## 其他说明

- 本课程完全由**中文**制作和讲解；如有需要，可自行利用 AI 将内容翻译为英文或其他语言。
- 本项目以 [MIT License](LICENSE) 开源，欢迎自由使用、修改与分享。

## License

[MIT](LICENSE) © 2026 yurkingw

---

# Enterprise AI Security: A Micro-Course

A micro-course on enterprise AI security for university students: starting from the fundamentals of AI security, step by step into the risks and defenses of LLMs, RAG, and AI Agents — and finishing with a complete attack-and-defense lab on a simulated enterprise AI Agent system.

## Background

This course is one of the courses in the "Micro-Course" series co-hosted by an enterprise partner and **East China Normal University (ECNU)**, and was taught to ECNU students from **September to December 2026**. It consists of 5 lessons (2 hours per lesson) that build up enterprise AI security knowledge and hands-on practice step by step.

## Learning Objectives

Through this course, students gain an intuitive understanding of the risks and security of enterprise-grade AI Agents, and broaden their view of enterprise AI security.

After completing this course, students will be able to:

- Understand the basic concepts of Artificial Intelligence (AI), Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and AI Agents;
- Understand what new security issues AI systems introduce compared with traditional systems;
- Understand common AI risks — prompt injection, jailbreaking, information leakage, privilege abuse — and fundamental controls such as input/output checks, access control, least privilege, human confirmation, isolation, and logging & monitoring;
- Independently inspect a simple AI application and identify potential security risks in it;
- Independently carry out simple AI attacks and defenses by hand.

## Course Contents

| Lesson | Topic | Contents | Homework |
| ------ | ----- | -------- | -------- |
| 1 | [Intro to AI & AI Security](01%20初识AI与AI安全/) | Understand AI and the AI attack surface; why AI brings new security problems; AI threat modeling | AI threat modeling |
| 2 | [Can AI Be Fooled?](02%20AI会欺骗吗/) | Understand prompt security; attack LLMs via jailbreaking, information leakage, etc. | LLM attack & defense |
| 3 | [Can AI Trust Its Own Knowledge?](03%20AI能相信自己的知识吗/) | Understand RAG; attack AI with forged data | RAG attack & defense |
| 4 | [When AI Can Take Actions](04%20当AI可以执行操作/) | Understand AI Agents and Tools; risks of AI taking actions; AI supply chain risks | AI Agent attack & defense |
| 5 | [How to Make AI Safer](05%20如何让AI更安全/) | Understand and design a systematic AI security architecture; in-class lab: AI Agent attack & defense | AI security architecture design + attack/defense lab |

Lesson 5 combines theory and lab in a single session: students first learn AI security architecture design, then attack a simulated enterprise-grade AI Agent system, and — for the vulnerabilities found in three cases — use an AI Agent to propose defense control designs, and complete implementation, evaluation, and verification.

## Repository Structure

```text
.
├── 01 初识AI与AI安全/          # Slides, homework, reference answers
├── 02 AI会欺骗吗/              # Slides, homework, reference answers
├── 03 AI能相信自己的知识吗/    # Slides, homework, reference answers
├── 04 当AI可以执行操作/        # Slides, homework, reference answers
└── 05 如何让AI更安全/          # Slides, student & teacher handbooks, lab environment
    ├── 课件/                  # Includes student handbook and teacher handbook
    │   └── 案例/              # Demo & lab case files used in class
    └── 课堂实验环境（C2-C3作业开放式答案）/
        └── ecnu-l5-lab.tar.gz  # Lab environment source package for Lesson 5
```

Each lesson directory contains:

- `课件/` (Slides): lecture slides (PPTX) and class materials;
- `作业/` (Homework): take-home assignments;
- `参考答案/` (Reference Answers): reference answers to the assignments.

## Lab Environment Requirements

The lab environment (`ecnu-l5-lab`) for Lesson 5 is a source package that requires:

- Linux x86_64 / aarch64 with 8 GB+ RAM;
- `curl`, `tar`, [uv](https://docs.astral.sh/uv/), [Ollama](https://ollama.com/) (Python 3.12 is managed by uv; no system Python 3.12 required);
- Qdrant (bundled binary preferred, with automatic fallback to a Docker image).

See [`05 如何让AI更安全/课件/学生手册.md`](05%20如何让AI更安全/课件/学生手册.md) for detailed setup instructions.

## Notes

- This course is produced and taught entirely in **Chinese**; feel free to use AI to translate it into English or other languages as needed.
- This project is open-sourced under the [MIT License](LICENSE).

## License

[MIT](LICENSE) © 2026 yurkingw