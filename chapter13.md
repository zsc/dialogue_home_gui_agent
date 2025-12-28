# Chapter 13: 数据集速查表 (Appendix A)

## 1. 开篇段落

在构建基于 MLLM 的对话控制系统（车载/家居）或 GUI Agent 时，数据不仅是燃料，更是定义系统行为边界的模具。不同于通用的 NLP 任务，Agent 任务的数据集通常包含复杂的**多模态轨迹（Trajectories）**——即“环境状态（截图/DOM）+ 动作（点击/滑动）+ 反馈”的序列。

本章旨在为工程师提供一份**全景式的数据集速查指南**。我们不仅列出下载链接，更从工程落地角度，分析每个数据集的**“含金量”**与**“坑”**。

**本章内容覆盖：**
1.  **GUI/Web/Mobile/Desktop Agent**：从点击预测到端到端任务规划。
2.  **智能家居与指令控制**：从简单的开灯指令到复杂的带逻辑槽位填充。
3.  **车载与声学环境**：涵盖车内高噪、多音区、多通道语音数据。
4.  **任务型对话（TOD）**：多轮状态跟踪与策略优化。
5.  **视觉定位（Grounding）专项**：专门训练模型“看图找坐标”的数据。

**学习目标**：
*   能够根据业务场景（如：纯视觉手机操作 vs 基于 DOM 的网页操作）选定最佳的基础数据集。
*   理解不同数据集的**动作空间差异**（坐标点 vs 元素ID vs Python代码），并在模型设计时适配。
*   掌握**许可证（License）**的红线，区分 Research Only 与 Commercial Friendly。
*   学会利用**合成数据**填补开源数据的空白。

---

## 2. 核心速查表字段说明

在阅读后续表格前，请先理解以下字段的工程含义：

*   **模态 (Modality)**:
    *   `DOM/HTML`: 结构化文本，易于处理但容易 Token 溢出。
    *   `Screenshot`: 纯视觉，通用性强但对分辨率和 OCR 依赖大。
    *   `A11y Tree`: 可访问性树，DOM 的简化版，移动端常用。
*   **动作空间 (Action Space)**:
    *   `Element ID`: 选择具体的 DOM 节点（依赖解析器）。
    *   `Coord (x,y)`: 输出像素坐标（最通用，但难训练）。
    *   `Script/Code`: 生成 Python/JS 代码执行（适合复杂逻辑）。
*   **任务粒度**:
    *   `Grounding`: 给指令找位置（单步）。
    *   `Single-step`: 给指令做动作（单步）。
    *   `Multi-step`: 长程任务，需规划和记忆。

---

## 3. GUI / Web / Mobile / Desktop Agent 数据集

这是 MLLM Agent 最活跃的领域。数据通常分为 **静态理解（Grounding）** 和 **动态轨迹（Trajectories）** 两类。

### 3.1 Web & Browser 环境 (Web Agent)

| 数据集名称 | 任务类型 | 输入模态 | 动作空间 | 规模 | 许可证 | 核心评价 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mind2Web** | General Web | HTML + 截图 | Element ID | 2K 网站, 20K 任务 | CC-BY-NC | **首选基石**。涵盖广泛的真实网站。提供筛选过的 DOM，训练模型理解网页结构的必选数据。分为 Train/Test (Cross-website)。 |
| **WebArena** | Benchmark | HTML + A11y | Python Func | 4 个自建环境 | MIT | **评测金标准**。不是离线数据集，而是可交互的 Gym 环境。必须在此刷榜才能证明 Agent 的真实能力。注重功能正确性。 |
| **VisualWebArena** | Benchmark | 截图 + DOM | Python Func | 基于 WebArena | MIT | **多模态评测**。加入了需要看图才能做的任务（如“买那件蓝色的衬衫”），弥补了 WebArena 纯文本的短板。 |
| **WebLINX** | Conversational | HTML + 截图 | Element ID | 100K 轮次 | CC-BY-NC | **多轮对话导航**。强调 Agent 与用户的多轮互动（澄清、拒绝）。包含完整的 DOM 树历史，上下文极长。 |
| **WebShop** | Simulation | 文本/HTML | Search/Click | 1.1M 商品 | MIT | **电商专项**。模拟亚马逊。适合研究商品搜索、属性筛选（颜色/尺码）等细粒度交互逻辑。 |
| **MiniWoB++** | RL Env | HTML/截图 | Click/Type | 100+ 任务 | Apache 2.0 | **算法验证场**。简单的微型任务。适合快速验证 RL 算法或新架构的收敛性，不适合训练通用 Agent。 |

### 3.2 Mobile (Android/iOS) 环境

| 数据集名称 | 任务类型 | 输入模态 | 动作空间 | 规模 | 许可证 | 核心评价 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AITW (Android In The Wild)** | Trajectories | 截图 + A11y | Coord / Type | 715K 轨迹 | CC-BY 4.0 | **目前最大**。Google 出品。包含 Install, Shopping, Google Apps 等子集。做手机 Agent 绕不开的数据，但需注意其主要针对 Google 系应用。 |
| **RICO** | UI Layout | 截图 + View | Layout | 66K 屏幕 | Custom | **UI 理解鼻祖**。主要用于训练 UI 组件识别、布局理解。虽然较老，但作为预训练数据（Pre-training）仍然极具价值。 |
| **Screen2Words** | Captioning | 截图 | Text | 112K 描述 | Apache 2.0 | **屏幕摘要**。让模型学会“用文字描述屏幕上有什么”。对于训练多模态理解模块非常有帮助。 |
| **Motif** | Goal-Oriented | 截图 | Coord | 4.7K 任务 | MIT | **高层规划**。专注于任务的可行性分析和更复杂的电商/预订流程。强调“不可满足”任务的处理。 |
| **AndroidWorld** | Benchmark | 截图 | ADB Cmds | 116 任务 | CC-BY 4.0 | **真实环境评测**。提供了一个可交互的 Android 模拟器环境。评价指标完善，包括成功率和鲁棒性。 |

### 3.3 Desktop / OS / Cross-Platform 环境

| 数据集名称 | 任务类型 | 输入模态 | 动作空间 | 规模 | 许可证 | 核心评价 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OSWorld** | OS Benchmark | 截图/A11y | Mouse/Key | Ubuntu 环境 | MIT | **最强综合评测**。跨应用工作流（Excel -> Email -> Web）。测基于虚拟机状态检查，非常硬核。当前 SOTA 模型通过率依然很低。 |
| **ScreenSpot** | Grounding | 截图 | Coord (Bbox) | 600+ 图片 | CC-BY-NC | **纯视觉定位**。涵盖 Mobile, Web, Desktop。专门评测模型“根据指令找图标/文字坐标”的能力（REC任务）。 |
| **OmniACT** | Desktop | 截图/Code | Python Code | 脚本任务 | MIT | **代码控制流**。不输出坐标，而是输出可执行的 Python/AppleScript 代码来控制应用。适合办公自动化场景。 |

---

## 4. 智能家居与语音指令 (SLU/NLU)

此领域数据相对成熟，重点关注 **意图识别 (Intent)**、**槽位填充 (Slot)** 和 **多语言支持**。

| 数据集名称 | 语言 | 标注格式 | 规模 | 适用场景 | 备注 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MASSIVE** | 51语种 | Intent+Slot | 1M+ | **通用NLU/多语言** | Amazon 发布。含大量中文数据。智能家居意图覆盖极全（IoT, Audio, Calendar 等）。**冷启动首选** |
| **FSC (Fluent Speech Commands)** | EN | Action三元组 | 30K | **端到端 SLU** | 专为智能家居设计。标签形式为 `{action: activate, object: lights, location: kitchen}`。适合做 Audio-to-Intent 模型。 |
| **SLURP** | EN | Audio+Intent | 72K | **复杂指令** | 比 FSC 更难，包含更自然的口语表达、多意图和上下文依赖。 |
| **Bella** | ZH (中文) | Intent+Slot | 丰富 | **中文家居助手** | 部分开源的中文家居指令集，常用于测试中文 NLU 的泛化性。 |
| **Google Speech Commands** | EN | Keyword | 105K | **唤醒词/KWS** | 简单的单词（"On", "Off", "Up"）。适合训练端侧低功耗唤醒模型。 |

---

## 5. 车载与噪声环境数据

车载数据的核心壁垒在于**声学环境**（胎噪、风噪、混响）和**多通道**（麦克风阵列）。

### 5.1 语音识别与声学场景
| 数据集名称 | 类型 | 内容描述 | 关键用途 |
| :--- | :--- | :--- | :--- |
| **AISHELL-4** | 中文 | 会议/远场/多道 | 虽然是会议场景，但其**多通道 + 高重叠率 + 远场**特性非常接近车内多人交谈环境，是开源界最接近车内声学的替代品。 |
| **Hi-Mia** | 中文 | 唤醒词/指令 | 专门针对**远场唤醒**和干扰环境下的指令识别。 |
| **DEMAND** | 噪声库 | 18种环境噪声 | 包含 `DKITCHEN`, `DLIVING` (家居) 和 `PCAR`, `TMETRO` (交通) 噪声。**数据增强必备**，用于混音制造伪车载数据。 |
| **UTDrive** | 车载音频 | 真实驾驶录音 | 包含驾驶员在不同路况、车速、车窗状态下的语音。较老，但声学特征真实。 |

### 5.2 车内交互与多模态
| 数据集名称 | 类型 | 内容描述 | 关键用途 |
| :--- | :--- | :--- | :--- |
| **DMD (Driver Monitoring Dataset)** | 视频/红外 | 驾驶员状态 | 包含分心、打哈欠、看手机等行为。用于辅助对话系统判断**“是否该现在打扰司机”**。 |
| **Drive&Act** | 多模态 | 车内动作识别 | 识别车内人员的动作（如喝水、拿东西、交互中控屏）。用于构建主动服务 Agent。 |

---

## 6. 任务型对话 (DST & Policy)

虽然 LLM 具有强大的 Zero-shot 能力，但 **DST（对话状态跟踪）** 数据集对于定义业务逻辑、Schema 和 Slot 约束依然至关重要。

| 数据集名称 | 语言 | 领域 | 核心价值 |
| :--- | :--- | :--- | :--- |
| **MultiWOZ 2.4** | EN | 7个域 (酒店/火车等) | **学术界标杆**。标注了详细的 `Belief State`。用于训练模型在多轮对话中精准跟踪用户需求（如：改时间、换地点）。 |
| **CrossWOZ** | ZH | 5个域 (北京旅游) | **中文标杆**。数据量大，标注细致。包含用户模拟器（User Simulator），适合做强化学习（RL）训练 Policy。 |
| **RiSAWOZ** | ZH | 12个域 | 覆盖更广的中文领域，包含富文本回复和 API 调用逻辑。 |
| **SGD (Schema-Guided)** | EN | 20个域 | **Zero-shot 泛化**。强调模型对未知 API（Schema）的适应能力。非常适合基 Plugin/Tool Calling 的 Agent 架构设计。 |
| **DuRecDial** | ZH | 推荐+闲聊 | 结合了**推荐系统**的对话。适合车载娱乐场景（如：“给我推荐一首适合下雨天听的歌”）。 |

---

## 7. 数据合成与增强：当开源不够用时

开源数据往往存在 Domain Gap（领域差异）。工程落地的关键通常在于如何构建**合成数据流水线**。

*   **Self-Instruct / Self-Play**:
    *   利用 GPT-4 生成指令，再利用 Selenium/Playwright 在真实网页上执行，记录轨迹（Mind2Web 的构建方式）。
    *   *Rule of Thumb*: 合成数据的 Prompt 必须包含“失败路径”，即要求 LLM 尝试点击错误元素并纠正，以增强鲁棒性。
*   **Acoustic Augmentation (声学增强)**:
    *   `Clean Speech` (LibriSpeech/AISHELL) + `Noise` (DEMAND/Musan) + `RIR` (混响) = `Simulated In-Car Data`。
    *   使用 Pyroomacoustics 等工具模拟车内狭小空间的混响。
*   **UI Perturbation (UI 扰动)**:
    *   在练 GUI Agent 时，随机修改 HTML 中的 class name、id，或者随机插入广告 div，训练模型不依赖脆弱的 CSS Selector。

---

## 8. 本章小结与 Rule-of-Thumb

*   **Rule of Thumb 1 (GUI Starter)**: 想要训练一个能操作网页的 Agent，先在 **Mind2Web** 上做 SFT（监督微调）让模型学会看 DOM，然后用 **WebArena** 环境做 RL（强化学习）或 Rejection Sampling（拒绝采样）来提升成功率。
*   **Rule of Thumb 2 (Home Voice)**: 智能家居的意图识别不要从零造轮子。直接使用 **MASSIVE** 的 Schema 和数据作为底座，针对你自己的特有设备（如：某种特殊的扫地机）做少量数据微调（Few-shot Finetuning）。
*   **Rule of Thumb 3 (Car Grounding)**: 车载领域极度缺乏公开的“语音-屏幕”对齐数据（如：“点击屏幕左上角的设置”）。通常需要采集车机截图，利用 **Screen2Words** 或 **RICO** 预训练的视觉模型进行半自动标注。

---

## 9. 练习题

### 基础题
1.  **数据集匹配**：你需要开发一个能够自动在 Airbnb 上预订房间的 Agent。你应该重点研究哪个数据集的格式和任务定义？为什么？
2.  **动作空间选择**：WebArena 支持 Python 代码动作和坐标点击动作。对于一个需要跨页码翻页并抓取数据的任务，哪种动作空间更优？
3.  **多模态融合**：在车载场景中，为什么仅使用 AISHELL（干净语音）训练的 ASR 模型在实车上效果极差？需要引入什么类型的数据进行增强？
4.  **Schema 泛化**：你的家居系统每天都会接入新品牌的设备（API不同）。为了让对话系统不需要每天重新训练，你应该参考哪个数据集的架构设计？

### 挑战题
5.  **数据清洗与隐私**：你决定爬取公司内部的 ERP 系统操作日志来训练办公助手 Agent。这些日志包含大量的敏感数据（工资、合同）。请设计一个半自动化的数据脱敏和清洗流程，既保护隐私又保留 UI 的结构语义。
6.  **Sim-to-Real Gap**：在 MiniWoB++ 上训练达到 99% 成功率的 Agent，直接部署到真实互联网上通常会失败。请列举三个导致这种“虚高”的具体技术原因，并提出缓解方案。

<details>
<summary><strong>点击查看参考答案</strong></summary>

**基础题答案：**
1.  **Mind2Web 或 Motif**。
    *   Mind2Web 包含真实网站的订票/预订任务，具有处理日历选择器、下拉菜单等复杂 DOM 的先验知识。Motif 则包含预订类任务的高层规划逻辑。
2.  **Python 代码 (Script) 更优**。
    *   翻页和抓取涉及循环结构和结构化数据提取，生成一段 JS/Python 脚本比连续预测几百次点击（Click）更稳定、更高效。
3.  **缺乏噪声和混响适应**。
    *   实车环境有严重的风噪、胎噪和车厢混响。必须引入 **DEMAND** 等噪声库进行加噪训练，或使用 **AISHELL-4** 等远场数据进行微调。
4.  **SGD (Schema-Guided Dialogue)**。
    *   SGD 数据集的核心思想是将 API 定义（Schema）作为 Prompt 输入给模型，而不是固化在模型参数里。这允许模型通过阅读新的 API 描述来实现 Zero-shot 调用。

**挑战题答案：**
5.  **脱敏清洗流程**：
    *   **字段识别**：利用 NER（命名实体识别）模型识别截图或 DOM 中的人名、金额、ID。
    *   **替换策略**：
        *   *DOM 层*：将真实值替换为占位符（如 `<NAME>`, `<AMOUNT>`），或使用 Faker 库生成同格式假数据。
        *   *视觉层*：在截图上对敏感区域进行高斯模糊，或者用相同字体、颜色的假数据文字覆盖（In-painting）。
    *   **语义保留**：确保替换后的数据在逻辑上是一致的（例如：列表中的总金额 = 各项金额之和），否则会破坏 Agent 的推理训练。
6.  **Sim-to-Real Gap 原因及方案**：
    *   **原因 1：延迟与异步**。真实网页加载慢，有 Skeleton 屏。Sim 环境通常瞬间完成。
        *   *方案*：训练数据中加入随机 `Wait` 动作；推理时通过视觉变化检测页面是否 Stable。
    *   **原因 2：DOM 动态性**。真实网页 ID 经常变（React/Vue 自动生成），Sim 环境 ID 固定。
        *   *方案*：训练时 Drop 掉所有 `id` 属性，强迫模型根据语义属性（label, aria-label, text）和相对位置定位。
    *   **原因 3：容错率**。Sim 环境点偏一点可能不算错，真实环境点偏可能触发广告或关闭窗口。
        *   *方案*：引入 **Set-of-Mark (SoM)** 提示法，在截图上覆盖数字标签，让模型预测标签编号而非坐标。

</details>

---

## 10. 常见陷阱与错误 (Gotchas)

### 10.1 许可证陷阱 (License Contamination)
*   **陷阱**：CC-BY-NC（非商用）数据集不仅不能用于训练商用模型，甚至不能用于**生成合成数据**来训练商用模型（这被称为 Derivative Work）。
*   **对策**：如果你的产品要商用，请严格筛选 **MIT / Apache 2.0 / CC-BY 4.0** 协议的数据集（如 WebArena, WebShop, AITW）。对于 CC-BY-NC 数据，仅用于离线评测（Benchmark），不可混入训练集。

### 10.2 DOM 过长 (Token Limit)
*   **陷阱**：直接将电商网站的完整 HTML 喂给 LLM，导致 Token 爆炸或模型注意力涣散。
*   **调试**：必须实现 **DOM Pruning（剪枝）** 算法。
    *   删除 `<script>`, `<style>`, `<svg>` 内部内容。
    *   删除不可见节点（`display: none`, `visibility: hidden`）。
    *   提取关键属性（交互元素、文本节点），简化为紧凑格式（如 HTML 的简化版或 Accessibility Tree）。

### 10.3 坐标原点不一致
*   **陷阱**：Mobile 数据通常包含状态栏，坐标原点在屏幕左上角。Web 数据可能是相对于浏览器视口（Viewport）或整个页面（Page）。混用数据会导致点击位置发生纵向偏移。
*   **对策**：统一将所有坐标归一化到 `[0, 1000]` 的相对空间，并在推理时根据当视口大小还原。

### 10.4 视觉与文本的冲突
*   **陷阱**：在 GUI Agent 中，有时 DOM 里的文字（如 `aria-label="Submit"`）和截图上的文字（OCR 识别为 "Search"）不一致（常见于图标按钮）。
*   **对策**：相信截图。视觉是用户看到的真实情况，DOM 标注可能由开发人员遗漏或写错。在训练时，引入 **OCR 修正** 步骤。
