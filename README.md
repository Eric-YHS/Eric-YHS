# Jiahai Huang (Eric-YHS)

CS at Sun Yat-sen University, Guangzhou. I work on molecular graph generation and representation learning, LLM agents, and web or backend systems.

中山大学计算机专业。主要做分子图生成与表征学习、大模型和 Agent 应用，也写全栈、后端网关和算法竞赛代码。

[Portfolio (eric-yhs.github.io)](https://eric-yhs.github.io) · [Email](mailto:huangjh359@mail2.sysu.edu.cn) · [All Repositories](https://github.com/Eric-YHS?tab=repositories)

[Selected](#selected--代表项目) · [AI for Science](#ai-for-science--分子图与逆合成) · [LLM & Agents](#llm--agents--大模型与智能体) · [Full-Stack & Web](#full-stack--web--全栈与交互应用) · [Systems & ML](#systems--ml--系统网关与工业建模) · [Competitions](#competitions--竞赛) · [Notes](#notes--课程笔记)

## Selected / 代表项目

| Project | Summary / 简介 | Stack |
| :--- | :--- | :--- |
| [**MolMSAE**](https://github.com/Eric-YHS/MolMSAE) | Multi-scale autoencoder for molecular graphs separating fragment inventory, topology, and attachments.<br/>分子图多尺度自编码器，按化学片段层级拆分隐变量表征。 | `Python` `PyTorch` |
| [**RARB_plus**](https://github.com/Eric-YHS/RARB_plus) | Retrieval-augmented retrosynthesis graph generation with weighted fingerprint retrieval and learned reranking.<br/>检索增强的逆合成图生成，结合加权指纹检索、条件注入与候选重排。 | `Python` `Diffusion` |
| [**RS-MLLM**](https://github.com/Eric-YHS/RS-MLLM) | Remote-sensing 4B multimodal LLM with Multi-LoRA routing and the Yaogan-Chat QA backend (demo GIFs in repo).<br/>遥感多模态大模型分析系统，按问题类型自动切换 LoRA 权重。 | `Python` `LoRA` `Docker` |
| [**ClawFlow**](https://github.com/Eric-YHS/ClawFlow) | Lightweight agent runtime kernel with workflow orchestration, checkpoint/resume, tool sandbox, and tracing.<br/>个人智能体运行时内核，带编排、断点续跑、工具沙箱和调用回放。 | `Python` `Docker` |
| [**Postgraduate Exam Platform**](https://github.com/Eric-YHS/Postgraduate-Entrance-Exam-Mini-Program) | Web + WeChat Mini Program exam-prep LMS with WebRTC live Q&A, question bank, and AI tutor ([Demo](http://xiaoeduhub.online)).<br/>考研辅导全栈平台（Web 端 + 微信小程序），含直播答疑、题库与规划管理。 | `Express 5` `WebRTC` `SQLite` |
| [**BigQuant**](https://github.com/Eric-YHS/BigQuant) / [**IMC**](https://github.com/Eric-YHS/IMC) | CSI 300 15-min factor modeling (0.898 public score, team peak #1); IMC 2026 C++/CUDA 3D mesh simplification (Kattis 76.14, rank 21).<br/>智量未来分钟级量化因子研究，以及 IMC 2026 C++/CUDA 三角网格简化。 | `Python` `C++` `CUDA` |

## AI for Science / 分子图与逆合成

| Repo | Summary / 简介 | Stack |
| :--- | :--- | :--- |
| [**MolMSAE**](https://github.com/Eric-YHS/MolMSAE) | Multi-scale latent representation learning and autoencoding for molecular graphs / 分子图多尺度表征学习与自编码器 | `Python` `PyTorch` |
| [**GraphEncoder**](https://github.com/Eric-YHS/GraphEncoder) | Geometry-aware 3D molecular encoders (Graphormer, PEARL, EGNN) for probing and 3D diffusion / 3D 分子编码器与扩散生成实验 | `Python` `PyTorch` |
| [**RARB_plus**](https://github.com/Eric-YHS/RARB_plus) | Retrieval-augmented graph generation for retrosynthesis with reranking and multitask training / 检索增强逆合成图生成 | `Python` `Diffusion` |
| [**RGR**](https://github.com/Eric-YHS/RGR) | Retrosynthesis graph generation with offline teacher representation alignment / 表征对齐引导的逆合成图生成 | `Python` `Markov Bridge` |
| [**Representation-Guided-Discrete-Molecular-Graph-Retrosynthesis**](https://github.com/Eric-YHS/Representation-Guided-Discrete-Molecular-Graph-Retrosynthesis) | Discrete molecular graph retrosynthesis guided by pretrained Uni-RXN embeddings / 预训练表征引导的离散分子图逆合成 | `Python` `RDKit` `PyTorch` |
| [**RetroBridge**](https://github.com/Eric-YHS/RetroBridge) | Retrosynthesis as continuous-to-discrete diffusion in a latent graph space / 马尔可夫桥离散分子图逆合成 | `Python` `PyTorch` |

## LLM & Agents / 大模型与智能体

| Repo | Summary / 简介 | Stack |
| :--- | :--- | :--- |
| [**RS-MLLM**](https://github.com/Eric-YHS/RS-MLLM) | Remote-sensing multimodal LLM with Multi-LoRA routing and Yaogan-Chat backend / 遥感多模态大模型与 Multi-LoRA 路由 | `Python` `LoRA` `Docker` |
| [**ClawFlow**](https://github.com/Eric-YHS/ClawFlow) | Lightweight agent runtime / AgentOS kernel with checkpointing, sandbox, and governance / 轻量级智能体运行时内核 | `Python` `Docker` |
| [**ZhiYun-Box**](https://github.com/Eric-YHS/ZhiYun-Box) | Scheduled project-tracking agent using QwenPaw, ReMe BM25 memory, and SQLite / 智云盒：定时查证公告与条件提醒 Agent | `Python` `SQLite` `BM25` |
| [**MeetingSTT**](https://github.com/Eric-YHS/MeetingSTT) | Desktop meeting transcription (Tencent, DashScope, faster-whisper fallback) and multi-agent minutes / 会议录音转写与纪要工具 | `Python` `Whisper` |
| [**MeetingSTT-models**](https://github.com/Eric-YHS/MeetingSTT-models) | Whisper model release manifests and checksum scripts for MeetingSTT / MeetingSTT 本地 Whisper 模型清单与校验脚本 | `Python` `Whisper` |
| [**CWZX**](https://github.com/Eric-YHS/CWZX) | Financial app combining live stock quotes, news sentiment, RAG, and ElasticSearch / 财闻智析：股票行情、情绪分析与 RAG 平台 | `Python` `FastAPI` `ElasticSearch` |
| [**BiasBench**](https://github.com/Eric-YHS/BiasBench) | Next.js leaderboard prototype for evaluating LLM answer bias across dimensions / 大模型回答偏见评测榜单原型 | `TypeScript` `Next.js` |
| [**science-pop**](https://github.com/Eric-YHS/science-pop) | Async FastAPI service crawling arXiv and PubMed into science-popularization drafts via LLM workflows / 论文抓取与自动科普转写后端 | `Python` `FastAPI` `PostgreSQL` |

## Full-Stack & Web / 全栈与交互应用

| Repo | Summary / 简介 | Stack |
| :--- | :--- | :--- |
| [**Postgraduate-Entrance-Exam-Mini-Program**](https://github.com/Eric-YHS/Postgraduate-Entrance-Exam-Mini-Program) | Exam-prep LMS across Web and WeChat Mini Program with WebRTC live Q&A ([Demo](http://xiaoeduhub.online)) / 研途总控台：Web 与小程序考研辅导平台 | `JavaScript` `Express 5` `WebRTC` |
| [**unsigned-verdict**](https://github.com/Eric-YHS/unsigned-verdict) | Zero-dependency Gothic AI mystery game built on vanilla Web, Node.js, and SQLite / 《未签的判决》零依赖 AI 叙事推理游戏 | `Node.js` `SQLite` `HTML/CSS/JS` |
| [**RGL**](https://github.com/Eric-YHS/RGL) | 3D urban pedestrian traffic-light experiment site in Three.js with XLSX export / 行人过街红绿灯 3D 交互实验站点 | `TypeScript` `Three.js` `Vite` |
| [**Software-Engineering**](https://github.com/Eric-YHS/Software-Engineering) | Community fresh-food group-buying system in React 19, Express 5, PostgreSQL, and Spring Boot / 社区生鲜团购课程全栈项目 | `React` `Express` `PostgreSQL` `Java` |

## Systems & ML / 系统、网关与工业建模

| Repo | Summary / 简介 | Stack |
| :--- | :--- | :--- |
| [**Gateway**](https://github.com/Eric-YHS/Gateway) | IIS reverse proxy and device-authorization gateway for legacy .NET Framework 4.7.2 intranets / 企业内网老系统 IIS 反向代理与设备授权网关 | `C#` `.NET 4.7.2` `IIS` `SQLite` |
| [**Valid_Page**](https://github.com/Eric-YHS/Valid_Page) | ASP.NET Core and YARP unified auth gateway with HMAC-SHA256 device signing / ASP.NET Core + YARP 统一认证网关 | `C#` `ASP.NET Core` `YARP` `Docker` |
| [**waste-incineration**](https://github.com/Eric-YHS/waste-incineration) | Multi-horizon (1 to 5 min) TCN forecasting for waste-incineration steam flow (1.72 ms on CPU) / 垃圾焚烧主蒸汽流量多期 TCN 预测 | `Python` `PyTorch` `TCN` |
| [**Action-Recognition**](https://github.com/Eric-YHS/Action-Recognition) | Fitness action detection via MediaPipe 3D pose template matching and IMU references / 摄像头姿态估计与传感器健身动作识别 | `Python` `MediaPipe` `OpenCV` |

## Competitions / 竞赛

| Repo | Summary / 简介 | Result / Stack |
| :--- | :--- | :--- |
| [**BigQuant**](https://github.com/Eric-YHS/BigQuant) | CSI 300 15-minute alpha factor research for GIFP BigQuant / 智量未来沪深 300 15 分钟量化因子研究 | `0.898` public score · team peak `#1` · `Python` |
| [**IMC**](https://github.com/Eric-YHS/IMC) | IMC 2026 Problem B 3D triangle mesh simplification solver (QEM) / IMC 2026 3D 三角网格简化求解器 | `Kattis 76.14` · `Rank 21` · `C++` `CUDA` |
| [**Quantum-Computing**](https://github.com/Eric-YHS/Quantum-Computing) | Noise-adaptive NISQ quantum circuit compiler on Cirq and Stim tracks / 噪声自适应 NISQ 量子线路编译器 | `Python` `Cirq` `Stim` |
| [**Tencent-KaiWu**](https://github.com/Eric-YHS/Tencent-KaiWu) | PPO and custom DRL agents for Tencent KaiWu Canyon Hunt / 腾讯开悟「峡谷追猎」强化学习智能体 | `Python` `KaiwuDRL` `PPO` |
| [**seekdb-amd-competition**](https://github.com/Eric-YHS/seekdb-amd-competition) | OceanBase SeekDB fork for the 2026 Database and AMD Competition / 2026 数据库大赛 SeekDB 竞赛分支 | `C++` `Database` |

## Notes / 课程笔记

<details>
<summary>Study notes and site source / 课程笔记与个人站点源码 (4)</summary>

<br/>

| Repo | Summary / 简介 |
| :--- | :--- |
| [**Eric-YHS.github.io**](https://github.com/Eric-YHS/Eric-YHS.github.io) | Static bilingual project index at [eric-yhs.github.io](https://eric-yhs.github.io) / 个人项目主页源码 |
| [**parallel-theory**](https://github.com/Eric-YHS/parallel-theory) | Parallel Programming and Algorithms course notes and checklists / 并行程序设计与算法复习笔记 |
| [**Linear-Algebra**](https://github.com/Eric-YHS/Linear-Algebra) | Linear Algebra Markdown and LaTeX notes / 线性代数复习笔记 |
| [**Data-Structure**](https://github.com/Eric-YHS/Data-Structure) | Data Structures Markdown notes / 数据结构复习笔记 |

</details>

## Stack / 常用技术栈

- ML and AI4S (`Python`, `PyTorch`, `RDKit`, `Graphormer / EGNN`, `LightGBM`, `Jupyter`)
- LLM and Backend (`FastAPI`, `Express`, `ASP.NET Core / YARP`, `PostgreSQL`, `SQLite`, `ElasticSearch`, `Docker`)
- Web and Systems (`TypeScript`, `React`, `Next.js`, `Three.js`, `C++`, `CUDA`, `C#`)
