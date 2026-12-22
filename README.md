## 曾志涛 (Zhitao Zeng)

第四范式（4Paradigm）语音与多模态方向 Tech Lead，UIUC 硕士 / 中山大学本科。长期聚焦多语种 ASR / 中文 TTS、离线语音翻译、Jetson 具身端侧感知（OCR / 深度 / 开放词表检测），以及自主多 Agent 工程与科研系统。

个人站点：[zhitao-zeng.github.io](https://zhitao-zeng.github.io/)
<!-- 📫 zengzht3@gmail.com  ← 取消注释即可公开邮箱 -->

### 开源贡献

- **[4paradigm/phanthymotus](https://github.com/4paradigm/phanthymotus)** — 具身智能体开源框架核心贡献者（Apache-2.0），负责端侧感知栈语音与视觉模块，已合入 5 项能力：
  - **多语种语音识别**（[#385](https://github.com/4paradigm/phanthymotus/pull/385)）：新增可选 `whisper-turbo-q5` GPU ASR 后端，支持 8 语种（含日 / 泰 / 俄 LoRA 适配），保持原有默认 `sensevoice-small` 不变
  - **端侧 OCR 与版面关联**（[#103](https://github.com/4paradigm/phanthymotus/pull/103)、[#357](https://github.com/4paradigm/phanthymotus/pull/357)）：接入 PP-OCRv6 TensorRT 端侧 OCR，并基于文字框组织阅读区域、顺序与行内配对关系
  - **度量深度估计**（[#286](https://github.com/4paradigm/phanthymotus/pull/286)）：在 `visual_depth` 中新增可选 K-aware DepthART 后端，支持相机内参辅助 TensorRT 输入
  - **开放词表检测**（[#444](https://github.com/4paradigm/phanthymotus/pull/444)）：新增适配 JetPack 5.11 / 6.1 的 220 类端到端检测模型 `ovdeim-m-768`（768×768，NMS-free）

### 公开项目

#### 语音与多模态
- **[asr-tts-knowledge-base](https://github.com/zhitao-zeng/asr-tts-knowledge-base)** — 零依赖语音模型知识库（[在线演示](https://zhitao-zeng.github.io/asr-tts-knowledge-base/)），覆盖 56 个 ASR / TTS 模型的架构解读、能力矩阵与论文精读
- **[interactive-video](https://github.com/zhitao-zeng/interactive-video)** — 交互式视频工作室：由自主导演 Agent 完成改编、分镜、媒体生成、配乐与剪辑，独立审片 Agent 质检成片
- **[novel-manga-video](https://github.com/zhitao-zeng/novel-manga-video)** — 小说批量改编漫剧视频管线，支持多种视频生成后端

#### AI 工程与效率工具
- **[dsh-unified-workspaces](https://github.com/zhitao-zeng/dsh-unified-workspaces)** — 为 DeepSeek Harness 统一管理本机与多台 SSH 远端工作区与持久化原生会话
- **[rd-cockpit](https://github.com/zhitao-zeng/rd-cockpit)** — 本地优先的个人研发记录与项目情报工具，以经核验的日报为主线整理进展与证据
- **[resume-copilot](https://github.com/zhitao-zeng/resume-copilot)** — 简历生成与优化服务，输出可编辑 DOCX 与评分拆分结果
- **[algorithm-interview-prep](https://github.com/zhitao-zeng/algorithm-interview-prep)** — 零依赖静态算法面试学习站，涵盖 7 条学习主线、26 门课程、52 个分类与 855 道题卡

#### 早期与探索项目
- **[MARKETPULSE-AI](https://github.com/zhitao-zeng/MARKETPULSE-AI)** — AI 资讯采集工具，对同一事件的报道做聚类与摘要
- **[Proximal-Policy-Optimization](https://github.com/zhitao-zeng/Proximal-Policy-Optimization)** — 从零复现 PPO 算法，包含推导与实验 notebook
