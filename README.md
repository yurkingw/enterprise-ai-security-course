<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="Enterprise AI Security Course banner. ECNU micro-course in five sessions, from LLM and RAG risks to a hands-on Agent attack-and-defense lab." src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#course-syllabus"><img alt="5 sessions, 10 hours" src="https://img.shields.io/badge/sessions-5%20%C2%B7%2010%20hours-1F6E58?style=flat-square&labelColor=1F2937"></a>
  <a href="#capstone-lab"><img alt="Agent Attack and Defense lab" src="https://img.shields.io/badge/lab-Agent%20Attack%20%26%20Defense-C2731A?style=flat-square&labelColor=1F2937"></a>
  <a href="#overview"><img alt="ECNU Micro-Course" src="https://img.shields.io/badge/course-ECNU%20Micro--Course-2B5D9E?style=flat-square&labelColor=1F2937"></a>
  <a href="README_CN.md"><img alt="Chinese course materials" src="https://img.shields.io/badge/materials-Chinese-52606D?style=flat-square&labelColor=1F2937"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-4B5563?style=flat-square&labelColor=1F2937"></a>
</p>

<p align="center">
  <a href="#course-syllabus"><b>Syllabus</b></a>&nbsp;·&nbsp;<a href="#learning-objectives">Objectives</a>&nbsp;·&nbsp;<a href="#capstone-lab">Capstone lab</a>&nbsp;·&nbsp;<a href="#repository-structure">Structure</a>&nbsp;·&nbsp;<a href="#lab-setup">Lab setup</a>&nbsp;·&nbsp;<a href="#license">License</a>&nbsp;·&nbsp;<a href="README_CN.md">中文</a>
</p>

---

## Overview

This repository holds the teaching materials for **Enterprise AI Security: A Micro-Course**, taught to East China Normal University (ECNU) students from **September to December 2026**. It is one course in a micro-course series co-hosted by an enterprise partner and ECNU.

The course has **5 sessions, 2 hours each**. It starts from AI security fundamentals, then covers LLM, RAG, and AI Agent risks, and ends with a theory-plus-lab session on a simulated enterprise Agent system.

Course materials are produced and taught in **Chinese**. This English README is a map of the repository. Use [README_CN.md](README_CN.md) for the Chinese edition of the same map.

## Course syllabus

| Session | Topic | Focus | Assignment |
| --- | --- | --- | --- |
| 1 | [Intro to AI and AI Security](01%20%E5%88%9D%E8%AF%86AI%E4%B8%8EAI%E5%AE%89%E5%85%A8/) | AI attack surface, why AI creates new security problems, threat modeling | AI threat modeling |
| 2 | [Can AI Be Fooled?](02%20AI%E4%BC%9A%E6%AC%BA%E9%AA%97%E5%90%97/) | Prompt security; jailbreaks and information leakage against LLMs | LLM attack and defense |
| 3 | [Can AI Trust Its Own Knowledge?](03%20AI%E8%83%BD%E7%9B%B8%E4%BF%A1%E8%87%AA%E5%B7%B1%E7%9A%84%E7%9F%A5%E8%AF%86%E5%90%97/) | RAG basics; attacking AI with forged or poisoned data | RAG attack and defense |
| 4 | [When AI Can Take Actions](04%20%E5%BD%93AI%E5%8F%AF%E4%BB%A5%E6%89%A7%E8%A1%8C%E6%93%8D%E4%BD%9C/) | Agents and tools; action risk; AI supply-chain risk | AI Agent attack and defense |
| 5 | [How to Make AI Safer](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/) | Systematic AI security architecture; in-class Agent attack-and-defense lab | Architecture design plus the live lab |

Session 2 lecture slides are titled `2 - AI会被欺骗吗.pptx`. The session directory on disk is `02 AI会欺骗吗`. Links in this README use the directory name.

Sessions 1–4 each include slides, homework, and reference answers. Session 5 includes slides, student and teacher handbooks, classroom case files, and the lab environment package. Session 5 has no `作业/` or `参考答案/` directory.

## Learning objectives

After the course, students should be able to:

- Explain the basic ideas of AI, large language models (LLMs), retrieval-augmented generation (RAG), and AI Agents.
- Describe security problems that AI systems introduce beyond those of traditional software.
- Recognize common AI risks such as prompt injection, jailbreaking, information leakage, and privilege abuse.
- Name basic controls: input and output checks, access control, least privilege, human confirmation, isolation, and logging with monitoring.
- Inspect a simple AI application and identify likely security risks.
- Carry out simple AI attacks and defenses by hand.

## Capstone lab

Session 5 combines architecture teaching with a live lab. Students first study systematic AI security architecture. They then attack a simulated enterprise AI Agent system. For vulnerabilities found in three cases, they use an AI Agent to propose defense controls, then implement, evaluate, and verify those controls.

Lab files live under [`05 如何让AI更安全`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/):

- Slides, [student handbook](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/%E5%AD%A6%E7%94%9F%E6%89%8B%E5%86%8C.md), and [teacher handbook](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/ECNU-L5-%E6%95%99%E5%B8%88%E6%89%8B%E5%86%8C.md) in [`课件/`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/)
- Classroom case files in [`课件/案例/`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/%E6%A1%88%E4%BE%8B/)
- Source package [`ecnu-l5-lab.tar.gz`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E5%A0%82%E5%AE%9E%E9%AA%8C%E7%8E%AF%E5%A2%83%EF%BC%88C2-C3%E4%BD%9C%E4%B8%9A%E5%BC%80%E6%94%BE%E5%BC%8F%E7%AD%94%E6%A1%88%EF%BC%89/ecnu-l5-lab.tar.gz) plus checksum files in the Session 5 lab directory

Core prerequisites for the Session 5 lab (`ecnu-l5-lab`):

- Linux x86_64 or aarch64, with 8 GB RAM or more
- `curl`, `tar`, [uv](https://docs.astral.sh/uv/), and [Ollama](https://ollama.com/)
- Python 3.12 is managed by uv; a system Python 3.12 install is not required
- Qdrant: the bundled binary is preferred; if it is incompatible with the host, setup falls back to a Docker image
- First-time bootstrap needs network access to prepare `qwen2.5:3b` and the BGE embedding model

Read the student handbook before class and finish environment initialization there. Detailed commands stay in that handbook so this README remains a map.

## Repository structure

Each of Sessions 1–4 uses the same three folders: `课件/` (slides and class files), `作业/` (homework), and `参考答案/` (reference answers). Session 5 uses `课件/` and `课堂实验环境（C2-C3作业开放式答案）/` only.

| Session | Directory | Contents |
| --- | --- | --- |
| 1 | [`01 初识AI与AI安全/`](01%20%E5%88%9D%E8%AF%86AI%E4%B8%8EAI%E5%AE%89%E5%85%A8/) | Slides, threat-modeling handout, homework, reference answer |
| 2 | [`02 AI会欺骗吗/`](02%20AI%E4%BC%9A%E6%AC%BA%E9%AA%97%E5%90%97/) | Slides, demo commands, homework, reference answer |
| 3 | [`03 AI能相信自己的知识吗/`](03%20AI%E8%83%BD%E7%9B%B8%E4%BF%A1%E8%87%AA%E5%B7%B1%E7%9A%84%E7%9F%A5%E8%AF%86%E5%90%97/) | Slides, RAG lab zip, homework pack, reference answer |
| 4 | [`04 当AI可以执行操作/`](04%20%E5%BD%93AI%E5%8F%AF%E4%BB%A5%E6%89%A7%E8%A1%8C%E6%93%8D%E4%BD%9C/) | Slides, Agent homework pack, architecture notes, reference answer |
| 5 | [`05 如何让AI更安全/`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/) | Slides, handbooks, case files, lab environment |

<details>
<summary>Full directory tree</summary>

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

## Lab setup

Unpack and initialize the Session 5 lab from the student handbook. The short path is:

1. Download [`ecnu-l5-lab.tar.gz`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E5%A0%82%E5%AE%9E%E9%AA%8C%E7%8E%AF%E5%A2%83%EF%BC%88C2-C3%E4%BD%9C%E4%B8%9A%E5%BC%80%E6%94%BE%E5%BC%8F%E7%AD%94%E6%A1%88%EF%BC%89/ecnu-l5-lab.tar.gz) and check it against [`ecnu-l5-lab.tar.gz.sha256`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E5%A0%82%E5%AE%9E%E9%AA%8C%E7%8E%AF%E5%A2%83%EF%BC%88C2-C3%E4%BD%9C%E4%B8%9A%E5%BC%80%E6%94%BE%E5%BC%8F%E7%AD%94%E6%A1%88%EF%BC%89/ecnu-l5-lab.tar.gz.sha256).
2. Extract the archive, enter `ecnu-l5-lab`, and run `bash scripts/linux_preflight.sh`.
3. Bootstrap cases `base`, `c1`, `c2`, and `c3` once. Do not rerun bootstrap on later days; that resets case data.
4. Confirm health on ports `8000`–`8003` as described in the handbook.

The lab package `README.txt` still points to `docs/学生手册.md`. In this repository the student handbook is [`05 如何让AI更安全/课件/学生手册.md`](05%20%E5%A6%82%E4%BD%95%E8%AE%A9AI%E6%9B%B4%E5%AE%89%E5%85%A8/%E8%AF%BE%E4%BB%B6/%E5%AD%A6%E7%94%9F%E6%89%8B%E5%86%8C.md).

## Notes

- Materials are in Chinese. Translate them locally if you need another language.
- Sister repository: [AISecGuide](https://github.com/yurkingw/AISecGuide), the enterprise AI security guidance project from the same author.
- This project is released under the MIT License.

## License

<p align="center"><a href="https://github.com/yurkingw/AISecGuide">AISecGuide</a> · <a href="LICENSE">MIT License</a> © 2026 yurkingw</p>
