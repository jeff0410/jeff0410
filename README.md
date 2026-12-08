<p align="center">
  <img src="./assets/hello.svg" alt="Hi, I'm JEFF — AI Engineer" width="100%"/>
</p>

<p align="center">
  <strong>AI Engineer</strong> · Agent Orchestration · LLM Fine-tuning · Full-stack
</p>

<p align="center">
  <em>“코드를 더 많이 쓰는 개발자가 아니라, AI가 일하는 구조를 설계하는 개발자”</em>
</p>

---

## Who am I

<details open>
<summary><b>🇰🇷 한국어</b></summary>
<br/>

안녕하세요, **JEFF** 입니다. 프론트엔드에서 시작해 백엔드를 거쳐, 지금은 **AI로 개발하는 방식 자체를 설계하고 운영**하는 일을 합니다.

- **에이전트 오케스트레이션** — 여러 AI 코딩 에이전트를 동시에 돌리고, 세션·작업 상태를 한눈에 보는 대시보드로 관리합니다. 사람은 방향과 검수에 집중하고, 반복 작업은 에이전트가 맡습니다.
- **LLM 학습과 서빙** — 도메인 데이터로 오픈 모델(Qwen 계열 4B·8B)을 LoRA로 파인튜닝하고, 평가 → 병합 → GGUF 변환 → 로컬 서빙까지 한 번에 도는 파이프라인을 만듭니다.
- **효율 중심** — 외부 API에 무조건 기대지 않고, 작업 크기에 맞는 모델을 골라 비용·속도·품질의 균형을 잡습니다. 측정하지 않은 개선은 개선으로 치지 않습니다.
- **풀스택 기반** — Vue · React · TypeScript · NestJS로 제품을 끝까지 만들어 온 경험이 AI 도입의 바탕입니다.

</details>

<details>
<summary><b>🇺🇸 English</b></summary>
<br/>

Hi, I'm **JEFF**. I started in frontend, went through the backend, and now I **design and run the way software gets built with AI**.

- **Agent orchestration** — I run multiple AI coding agents in parallel and manage sessions and task state from a single dashboard. Humans own direction and review; agents take the repetitive work.
- **LLM training & serving** — I fine-tune open models (Qwen-family 4B / 8B) on domain data with LoRA, and build pipelines that go from evaluation → merge → GGUF conversion → local serving in one run.
- **Efficiency first** — I pick the right-sized model for each job instead of defaulting to external APIs, balancing cost, latency and quality. An improvement that isn't measured doesn't count.
- **Full-stack roots** — Years of shipping products with Vue, React, TypeScript and NestJS are what make AI adoption stick.

</details>

<details>
<summary><b>🇨🇳 中文</b></summary>
<br/>

你好，我是 **JEFF**。我从前端起步，经过后端，如今专注于**设计并运营以 AI 驱动的开发方式**。

- **智能体编排** — 并行运行多个 AI 编程智能体，并通过统一的仪表盘管理会话与任务状态。人负责方向与审核，重复性工作交给智能体。
- **LLM 训练与部署** — 使用 LoRA 在领域数据上微调开源模型（Qwen 系列 4B / 8B），搭建从评估 → 合并 → GGUF 转换 → 本地部署一次跑通的流水线。
- **效率优先** — 不盲目依赖外部 API，而是按任务选择合适规模的模型，平衡成本、速度与质量。没有度量的改进不算改进。
- **全栈底子** — 多年用 Vue、React、TypeScript、NestJS 交付产品的经验，是让 AI 真正落地的基础。

</details>

---

## How I build with AI

```mermaid
flowchart LR
  A[📋 Task] --> B[🧭 Plan & split]
  B --> C1[🤖 Agent 1]
  B --> C2[🤖 Agent 2]
  B --> C3[🤖 Agent N]
  C1 & C2 & C3 --> D[📊 Dashboard<br/>status · logs]
  D --> E[👀 Human review]
  E --> F[🚀 PR · Deploy]
```

```mermaid
flowchart LR
  S[🗂️ Domain data] --> P[✍️ Augment] --> T[🔥 LoRA fine-tune] --> V[📏 Eval vs base]
  V --> M[🧩 Merge · GGUF] --> O[🖥️ Local serving] --> R[💬 Product]
```

---

## Featured

- 🛰️ **[jeff-agents](https://github.com/jeff0410/jeff-agents)** — 여러 AI 코딩 에이전트 세션을 실시간 그래프로 보고, 브라우저에서 지시·생성·관리하는 대시보드  
  <sub>Node.js · SSE · tmux · Claude Code hooks · zero-build single-file UI</sub>

---

## Tech Stack

**AI / LLM**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![LoRA / PEFT](https://img.shields.io/badge/LoRA_·_PEFT-7C3AED?style=for-the-badge)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

**Product**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vue](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white)

**Ops**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

---

## What I care about

| | |
|---|---|
| ⚡ **효율** | 사람의 시간은 판단에, 반복은 에이전트에게 |
| 📏 **측정** | 기본 모델 대비 몇 % 좋아졌는지 숫자로 말하기 |
| 🔒 **통제** | 데이터는 안에서, 모델은 필요한 만큼만 |
| 🎯 **사용자** | 결국 AI도 화면 너머의 사람을 위해 |

---

## Contact

- 🐙 GitHub: [@jeff0410](https://github.com/jeff0410)
- 📧 Email: kangjunne@naver.com

<p align="center">
  <sub>Thanks for stopping by — let's build something smart, together. 🤖</sub>
</p>
