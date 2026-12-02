# 黄家海（Eric-YHS）

[English](README.md) · **中文**

中山大学计算机专业，在广州。主要做分子图生成与表征学习、大模型和 Agent 应用，也写全栈、后端网关和算法竞赛代码。

[项目主页 (eric-yhs.github.io)](https://eric-yhs.github.io) · [邮箱](mailto:huangjh359@mail2.sysu.edu.cn) · [全部仓库](https://github.com/Eric-YHS?tab=repositories)

[代表项目](#代表项目) · [AI for Science](#ai-for-science) · [大模型与智能体](#大模型与智能体) · [全栈与交互应用](#全栈与交互应用) · [系统与工业建模](#系统与工业建模) · [竞赛](#竞赛) · [课程笔记](#课程笔记)

## 代表项目

| 项目 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| [**MolMSAE**](https://github.com/Eric-YHS/MolMSAE) | 分子图多尺度自编码器，按化学片段清单、片段拓扑和片段内连接拆分隐变量表征。 | `Python` `PyTorch` |
| [**RARB_plus**](https://github.com/Eric-YHS/RARB_plus) | 检索增强的逆合成图生成，结合加权指纹检索、条件注入与候选重排。 | `Python` `Diffusion` |
| [**RS-MLLM**](https://github.com/Eric-YHS/RS-MLLM) | 遥感 4B 多模态大模型分析系统，按问题类型自动切换 LoRA 权重并配套 Yaogan-Chat 后端（仓库内含演示动图）。 | `Python` `LoRA` `Docker` |
| [**ClawFlow**](https://github.com/Eric-YHS/ClawFlow) | 轻量级个人智能体运行时内核，支持工作流编排、断点续跑、工具沙箱和调用回放。 | `Python` `Docker` |
| [**研途总控台**](https://github.com/Eric-YHS/Postgraduate-Entrance-Exam-Mini-Program) | Web 端与微信小程序考研辅导全栈平台，含 WebRTC 直播答疑、题库与规划管理（[在线演示](http://xiaoeduhub.online)）。 | `Express 5` `WebRTC` `SQLite` |
| [**BigQuant**](https://github.com/Eric-YHS/BigQuant) / [**IMC**](https://github.com/Eric-YHS/IMC) | 智量未来沪深 300 15 分钟量化因子研究（公榜 0.898，团队峰值第 1）；IMC 2026 C++/CUDA 三角网格简化（Kattis 76.14，第 21 名）。 | `Python` `C++` `CUDA` |

## AI for Science

| 仓库 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| [**MolMSAE**](https://github.com/Eric-YHS/MolMSAE) | 分子图多尺度表征学习与自编码器 | `Python` `PyTorch` |
| [**GraphEncoder**](https://github.com/Eric-YHS/GraphEncoder) | 几何感知 3D 分子编码器（Graphormer、PEARL、EGNN）与 3D 扩散生成实验 | `Python` `PyTorch` |
| [**RARB_plus**](https://github.com/Eric-YHS/RARB_plus) | 检索增强的逆合成图生成（加权指纹检索、条件注入、多任务训练与重排） | `Python` `Diffusion` |
| [**RGR**](https://github.com/Eric-YHS/RGR) | 引入离线教师表征对齐的马尔可夫桥逆合成图生成 | `Python` `Markov Bridge` |
| [**Representation-Guided-Discrete-Molecular-Graph-Retrosynthesis**](https://github.com/Eric-YHS/Representation-Guided-Discrete-Molecular-Graph-Retrosynthesis) | 基于 Uni-RXN 等预训练表征引导的离散分子图逆合成 | `Python` `RDKit` `PyTorch` |
| [**RetroBridge**](https://github.com/Eric-YHS/RetroBridge) | 基于隐空间马尔可夫桥扩散模型的单步逆合成生成 | `Python` `PyTorch` |

## 大模型与智能体

| 仓库 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| [**RS-MLLM**](https://github.com/Eric-YHS/RS-MLLM) | 遥感多模态大模型分析系统，含 Multi-LoRA 动态路由与 Yaogan-Chat 后端 | `Python` `LoRA` `Docker` |
| [**ClawFlow**](https://github.com/Eric-YHS/ClawFlow) | 轻量级智能体运行时内核，支持编排、断点续跑、工具沙箱与权限控制 | `Python` `Docker` |
| [**ZhiYun-Box**](https://github.com/Eric-YHS/ZhiYun-Box) | 智云盒：基于 QwenPaw、ReMe 本地 BM25 记忆与 APScheduler 的项目跟踪和公告查证 Agent | `Python` `SQLite` `BM25` |
| [**MeetingSTT**](https://github.com/Eric-YHS/MeetingSTT) | 会议记录助手：腾讯云/阿里云/本地 faster-whisper 自动降级转写与多 Agent 纪要工具 | `Python` `Whisper` |
| [**MeetingSTT-models**](https://github.com/Eric-YHS/MeetingSTT-models) | MeetingSTT 客户端使用的本地 Whisper 模型清单与校验脚本 | `Python` `Whisper` |
| [**CWZX**](https://github.com/Eric-YHS/CWZX) | 财闻智析：结合实时股票行情、新闻情绪分析、RAG 知识库与 ElasticSearch 的金融信息平台 | `Python` `FastAPI` `ElasticSearch` |
| [**BiasBench**](https://github.com/Eric-YHS/BiasBench) | 基于 Next.js 的大模型回答偏见多维度评测榜单原型 | `TypeScript` `Next.js` |
| [**science-pop**](https://github.com/Eric-YHS/science-pop) | 定时抓取 arXiv 与 PubMed 论文并通过 LLM 工作流生成科普稿件的异步 FastAPI 后端 | `Python` `FastAPI` `PostgreSQL` |

## 全栈与交互应用

| 仓库 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| [**Postgraduate-Entrance-Exam-Mini-Program**](https://github.com/Eric-YHS/Postgraduate-Entrance-Exam-Mini-Program) | 研途总控台：Web 端与原生微信小程序考研辅导平台，含 WebRTC 直播答疑（[在线演示](http://xiaoeduhub.online)） | `JavaScript` `Express 5` `WebRTC` |
| [**unsigned-verdict**](https://github.com/Eric-YHS/unsigned-verdict) | 《未签的判决》：原生 Web、Node.js 与 SQLite 零依赖实现的哥特风 AI 叙事推理游戏 | `Node.js` `SQLite` `HTML/CSS/JS` |
| [**RGL**](https://github.com/Eric-YHS/RGL) | 基于 Three.js 与 Vite 的行人过街红绿灯 3D 交互实验站点，支持数据导出 Excel | `TypeScript` `Three.js` `Vite` |
| [**Software-Engineering**](https://github.com/Eric-YHS/Software-Engineering) | 社区生鲜团购课程全栈项目，含 React 19 前端、Express 5 + PostgreSQL 主服务与 Spring Boot 骨架 | `React` `Express` `PostgreSQL` `Java` |

## 系统与工业建模

| 仓库 | 简介 | 技术栈 |
| :--- | :--- | :--- |
| [**Gateway**](https://github.com/Eric-YHS/Gateway) | 运行在 IIS 上的企业内网老系统反向代理与设备授权网关（.NET Framework 4.7.2 + SQLite） | `C#` `.NET 4.7.2` `IIS` `SQLite` |
| [**Valid_Page**](https://github.com/Eric-YHS/Valid_Page) | 基于 ASP.NET Core 与 YARP 的统一认证反向代理网关，支持 HMAC-SHA256 设备签名与 Docker 部署 | `C#` `ASP.NET Core` `YARP` `Docker` |
| [**waste-incineration**](https://github.com/Eric-YHS/waste-incineration) | 工业垃圾焚烧主蒸汽流量 1 至 5 分钟多输出 TCN 预测原型（两线程 CPU 推理约 1.72 ms） | `Python` `PyTorch` `TCN` |
| [**Action-Recognition**](https://github.com/Eric-YHS/Action-Recognition) | 基于 MediaPipe 3D 姿态模板匹配的健身动作检测原型，附手机六轴传感器参考实现 | `Python` `MediaPipe` `OpenCV` |

## 竞赛

| 仓库 | 简介 | 成绩 / 技术栈 |
| :--- | :--- | :--- |
| [**BigQuant**](https://github.com/Eric-YHS/BigQuant) | 智量未来 GIFP 量化赛沪深 300 15 分钟因子研究与机器学习建模 | `0.898` 公榜 · 团队峰值第 1 · `Python` |
| [**IMC**](https://github.com/Eric-YHS/IMC) | IMC 2026 Problem B 3D 三角网格简化求解器（QEM 与感知约束） | `Kattis 76.14` · 第 21 名 · `C++` `CUDA` |
| [**Quantum-Computing**](https://github.com/Eric-YHS/Quantum-Computing) | 噪声自适应 NISQ 量子线路编译器，覆盖 Cirq 与 Stim 两条赛道 | `Python` `Cirq` `Stim` |
| [**Tencent-KaiWu**](https://github.com/Eric-YHS/Tencent-KaiWu) | 腾讯开悟「峡谷追猎」赛题强化学习智能体（PPO 与自定义算法） | `Python` `KaiwuDRL` `PPO` |
| [**seekdb-amd-competition**](https://github.com/Eric-YHS/seekdb-amd-competition) | 2026 数据库大赛 / AMD 竞赛 OceanBase SeekDB 分支 | `C++` `Database` |

## 课程笔记

<details>
<summary>课程复习笔记与个人站点源码（4）</summary>

<br/>

| 仓库 | 简介 |
| :--- | :--- |
| [**Eric-YHS.github.io**](https://github.com/Eric-YHS/Eric-YHS.github.io) | 托管在 [eric-yhs.github.io](https://eric-yhs.github.io) 的静态项目索引页源码 |
| [**parallel-theory**](https://github.com/Eric-YHS/parallel-theory) | 《并行程序设计与算法》课程复习笔记与考点清单 |
| [**Linear-Algebra**](https://github.com/Eric-YHS/Linear-Algebra) | 线性代数 Markdown + LaTeX 复习笔记 |
| [**Data-Structure**](https://github.com/Eric-YHS/Data-Structure) | 数据结构复习笔记 |

</details>

## 常用技术栈

- 机器学习与 AI4S（`Python`、`PyTorch`、`RDKit`、`Graphormer / EGNN`、`LightGBM`、`Jupyter`）
- 大模型与后端（`FastAPI`、`Express`、`ASP.NET Core / YARP`、`PostgreSQL`、`SQLite`、`ElasticSearch`、`Docker`）
- 前端与系统（`TypeScript`、`React`、`Next.js`、`Three.js`、`C++`、`CUDA`、`C#`）
