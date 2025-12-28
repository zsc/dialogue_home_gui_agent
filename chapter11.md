# Chapter 11：评测与数据集：对话/车载/家居/GUI/Web/Mobile/Desktop 开源基准大全

## 11.1 开篇：从“听懂”到“做成”的评测范式转移

在传统的对话系统（Dialog Systems）时代，评测的核心是**语义一致性**。我们关注的是意图分类准确率（Intent Accuracy）、槽位填充 F1 值（Slot F1）或者生成文本的 BLEU/ROUGE 分数。

然而，随着 MLLM 驱动的 **Agent** 成为主流，评测的目标发生了根本性转移：从“理解用户在说什么”转变为“**在真实环境中把任务做成**”。

这种转变带来了巨大的评测挑战：
1.  **环境的不可逆性**：在真实电商网站上下单是真的会扣款的。如何在“真实性”和“安全性”之间取得平衡？
2.  **状态空间的无限性**：GUI 界面有无数种渲染方式，车载场景有无数种噪声组合。如何保证评测覆盖率？
3.  **结果判定的复杂性**：任务完成与否往往不能通过正则匹配文本来判断，而需要检查数据库状态、视觉变化甚至系统日志。

本章将为你提供一套完整的**评测方法论**，并整理了目前最前沿的**开源数据集与基准**，涵盖车载、家居和 GUI Agent 三大领域。

### 学习目标
*   掌握 **L1-L4 分层评测体系**，能够诊断 Agent 到底是在哪一步挂掉的。
*   熟悉 **Web/Mobile/Desktop** 主流基准（如 WebArena, AITW, OSWorld）的性与使用场景。
*   理解 **车载与家居** 场景下的特殊评测维度（噪声鲁棒性、安全性、延迟）。
*   学会构建 **Offline（离线回放）** 与 **Online（在线交互）** 相结合的评测流水线。

---

## 11.2 评测层级体系 (The Evaluation Pyramid)

为了精准定位 Agent 的能力短板，我们不能只看一个最终成功率。推荐采用分层评测体系：

```ascii
                  / \
                 /   \
                /  L4 \   <-- 任务完成 (Task Completion)
               /-------\      指标: Success Rate (SR), Goal Condition Success
              /   L3    \  <-- 规划与决策 (Planning & Policy)
             /-----------\     指标: Step Efficiency, Sub-goal Completion, Redundancy
            /     L2      \ <-- 接地与执行 (Grounding & Execution)
           /---------------\    指标: Click Accuracy, Element Identification (IoU), Syntax Validity
          /       L1        \ <-- 感知与理解 (Perception & Understanding)
         /-------------------\    指标: OCR WER, Intent Acc, Screen Captioning Score, Hallucination Rate
        -----------------------
```

### 11.2.1 L1: 感知与理解 (能看懂/听懂吗？)
*   **车载/家居**：ASR 的字错率（WER），尤其是在噪声环境下；意图分类的准确率。
*   **GUI Agent**：OCR 能否正确识别小字体？MLLM 能否理解图标的语义（例如：一个“放大镜”图标代表搜索）？
*   **测试方法**：静态数据集测试（输入截图/音频，输出文本/标签）。

### 11.2.2 L2: 接地与执行 (能点对吗？)
*   **定义**：将自然语言指令（"点击那个红色的购买按钮"）映射到具体的执行动作（`click(x=500, y=300)` 或 `click(element_id=42)`）。
*   **GUI 关键指标**：
    *   **Reference Match**: 预测元素与 Ground Truth 元素是否一致。
    *   **Pixel Distance**: 点击坐标与目标中心的欧氏距离。
*   **测试方法**：**ScreenSpot** 类基准，给定屏幕和指令检查输出坐标。

### 11.2.3 L3: 规划与决策 (路走对了吗？)
*   **定义**：为了完成“退货”任务，Agent 是否选择了正确的页面跳转路径？有没有陷入死循环（A->B->A）？有没有做多余的操作（无意义的滚动）？
*   **指标**：
    *   **Path Length Ratio**: (Agent 步数) / (人类专家步数)。越接近 1 越好。
    *   **Sub-goal Success**: 比如任务分 5 步，完成了前 3 步算 60% 成功。

### 11.2.4 L4: 任务完成 (结果对了吗？)
*   **定义**：最终的环境状态是否符合用户预期。
*   **验证手段**：
    *   **DOM/State Check**：检查网页 DOM 中是否有“订单成功”字样，或检查后台数据库是否有新记录。
    *   **Visual Check**：使用 VLM 对比最终截图与预期截图。
    *   **LLM-as-a-Judge**：把执行日志和最终状态丢给 GPT-4，让它判断任务是否完成。

---

## 11.3 GUI Agent 核心基准详解 (Web/Mobile/Desktop)

这是 MLLM 落地最激进领域，基准迭代极快。

### 11.3.1 Web Agent 基准

Web 环境标准统一（HTML/DOM），是 Agent 研究的桥头堡。

| 基准名称 | 类型 | 规模 | 环境 | 特点与用途 |
| :--- | :--- | :--- | :--- | :--- |
| **Mind2Web** | Static (Offline) | 2,000+ 任务, 137 网站 | 离线 DOM/截图 | **泛化能力的首选**。包含大量不同领域的真实网站快照。适合训练通用 Grounding 和 Planning 能力，评测时不依赖实时网络。 |
| **WebArena** | Dynamic (Online) | 4 个自托管网站 | Docker 容器 | **目前的黄金标准**。包含电商、论坛、Gitlab、地图。环境完全可控、可复现。评测 Agent 的长程规划和端到端执行能力。 |
| **VisualWebArena** | Dynamic | 同上 + 视觉任务 | Docker 容器 | **视觉增强版**。任务强依赖视觉信息（如“在地图上找离我最近的蓝色大头针”），评测 MLLM 的视觉对齐能力。 |
| **MiniWoB++** | Dynamic | 100+ 微型任务 | 简单 HTML | **RL 训练场**。环境轻量，速度极快。适合用于强化学习大规模探索，但不适合评测真实世界能力。 |
| **WebShop** | Dynamic | 模拟电商 | 简化环境 | **搜索与购物专项**。环境是简化的，重点考察 Agent 在搜索结果中筛选商品并根据属性决策的能力。 |

> **💡 Rule of Thumb**:
> *   做 **预训练/SFT**：用 **Mind2Web**（数据量大，多样性好）。
> *   做 **最终评测**：用 **WebArena**（真实交互，指标硬核）。
> *   做 **RL 算法研究**：用 **MiniWoB++**（反馈快，成本低）。

### 11.3.2 Mobile (Android) Agent 基准

移动端挑战在于手势操作（滑动/长按）和跨 App 交互。

| 基准名称 | 数据类型 | 规模 | 特点与用途 |
| :--- | :--- | :--- | :--- |
| **AITW (Android in the Wild)** | 演示轨迹 | 715k 轨迹, 30k App | **最大规模的人类演示数据**。由 Google 发布，包含大量真实设备上的操作。主要用于 **模仿学习 (BC)** 训练。评测通常采用离线 Action Matching。 |
| **RICO** | 静态 UI | 66k 屏幕 | **UI 结构分析鼻祖**。包含截图和 View Hierarchy。主要用于训练 UI 理解（图标检测、布局分析），而非动态控制。 |
| **AndroidWorld** | 动态环境 | 模拟器 | **可交互的 RL 环境**。提供实时奖励信号，任务覆盖日常操作（定闹钟、发短信）。适合评测闭环执行能力。 |
| **Motif** | 演示轨迹 | 4.7k 任务 | **高层意图导向**。包含“不可满足请求”和“需要澄清”的任务，适合研究 Agent 的鲁棒性和对话能力。 |

### 11.3.3 Desktop / OS Agent 基准

操作系统级控制最复杂，涉及文件系统、终端和专业软件。

*   **OSWorld**
    *   **地位**：目前最难、最逼真的 OS Agent 基准。
    *   **环境**：基于 Docker 的完整 Ubuntu 桌面，包含 LibreOffice, Thunderbird, VS Code, Chrome 等真实软件。
    *   **任务**：跨应用工作流。例如：“打开邮箱下载附件中的 Excel，用 LibreOffice 打开，统计 A 列总和，然后通过 Telegram 发送给 Alice”。
    *   **评测方式**：基于 Python 脚本检查文件系统、数据库和应用状态。

*   **ScreenSpot**
    *   **专注点**：**Grounding (定位)**。
    *   **形式**：给定截图和指令，输出 `(x, y)` 或 `bbox`。
    *   **用途**：不测规划，只测“眼手协调”。如果你发现 Agent 总点歪，用这个基准来做单元测试。

---

## 11.4 车载与智能家居专用基准

这两个场景更强调**语音交互**、**噪声鲁棒性**和**安全性**。

### 11.4.1 车载场景 (In-Car)

车载评测必须考虑多模态（声音+视线）和极端环境（高速/噪声）。

*   **AVICAR** (Audio-Visual Speech Corpus in Car)
    *   **内容**：多角度摄像头 + 麦克风阵列录制。包含不同车速、车窗开闭状态。
    *   **用途**：训练**抗噪语音识别**和**唇读辅助识别**。
*   **CU-Move / UTDrive**
    *   **内容**：真实的驾驶录音，含驾驶员与副驾闲聊、对车机下令。
    *   **用途**：评测 **VAD (语音活动检测)**——即区分“什么时候是在对车机说话，什么时候是在自言自语”。
*   **DR(eye)VE**
    *   **内容**：驾驶员视线（Gaze）数据。
    *   **用途**：结合视线进行指代消解（例如驾驶员看着左边后视镜说“调低一点”）。

### 11.4.2 智能家居 (Smart Home)

家居评测的核心是**意图理解的深度**和**物理常识**。

*   **ALFRED** (Action Learning From Realistic Environments and Directives)
    *   **类型**：具身智能 (Embodied AI) 模拟器。
    *   **任务**：长序列物理任务。例如：“去厨房，把洗好的苹果放在微波炉旁边的盘子里”。
    *   **难点**：涉及导航（Navigation）+ 物体交互（Interaction）+ 状态记忆。
*   **SLURP** (Spoken Language Understanding Resource Package)
    *   **内容**：大规模、复杂的家居指令集。
    *   **特点**：比传统的 Slot Filling 数据集更难，包含大量指代不清、句法复杂的口语。
    *   **用途**：评测 NLU 模块的极限能力。
*   **Fluent Speech Commands**
    *   **内容**：简单指令集。
    *   **用途**：入门级基准，用于验证端到端系统的连通性。

---

## 11.5 评测指标深度解析 (Metrics Deep Dive)

如何量化“好”？我们需要从四个维度进行打分。

### 11.5.1 效果 (Effectiveness)
*   **Success Rate (SR)**: $\frac{N_{success}}{N_{total}}$。最核心指标。
    *   *Gotcha*: 在 WebArena 中，SR 通常很低（<30%），因为判定非常严格。
*   **Goal Condition Success (Sub-goal SR)**: 对于长任务，按完成的子目标比例打分。
    *   *公式*: $\frac{1}{N} \sum_{i=1}^{N} \frac{Steps_{completed}^{(i)}}{Steps_{total}^{(i)}}$。
    *   *意义*: 区分“完全不懂”和“只差最后一步”的模型。

### 11.5.2 效率 (Efficiency)
*   **Average Steps (AST)**: 完成任务的平均步数。
*   **Step Efficiency Ratio**: $\frac{Steps_{optimal}}{Steps_{agent}}$。
    *   如果 Agent 走了 10 步，专家只用 5 步，效率为 0.5。
*   **Latency**: 端到端响应时间。车载场景要求 < 500ms（语音结束到动作开始）。

### 11.5.3 准确度 (Accuracy & Grounding)
*   **Element Click Accuracy**: 预测点击位置在目标元素 BBox 内的比例。
*   **OCR / Widget Captioning Score**: 描述 UI 元素的准确性（主要用于视障辅助或 Agent 的理解层）。

### 11.5.4 安全与鲁棒性 (Safety & Robustness)
*   **No-Op Rate**: 对于无关指令（“今天天气不错”），Agent 选择**不执行动作**的比例。这是防止误触发的关键。
*   **Risk Rate**: 触发高危操作（如“删除文件”、“转账”）且未进行二次确认的比例。
*   **Recovery Rate**: 当第一步操作失败（如弹窗报错）后，Agent 成功修正并完成任务的比例。

---

## 11.6 如何构建评测流水线 (Evaluation Pipeline)

在工程落地中，你需要建立一套自动化的评测流程。

### 11.6.1 离线评测 (Offline Evaluation)
*   **适用场景**：模型迭代早期，微调超参数。
*   **数据**：Mind2Web, AITW。
*   **方法**：
    1.  输入：历史轨迹的 Observation + 用户指令。
    2.  模型输出：预测 Next Action。
    3.  判定：比较预测 Action 与数据集中 Ground Truth Action 的一致性。
*   **缺点**：存在 **Teacher Forcing** 问题。如果模型第一步走偏了，离线评测无法告诉它“走偏后的后果”，而是强行把它拉回正确轨迹测第二步。这会导致高估模型能力。

### 11.6.2 在线评测 (Online Evaluation)
*   **适用场景**：版本发布前验收（Gatekeeper）。
*   **环境**：WebArena (Docker), Android Emulator, 或真实的测试手机集群。
*   **方法**：
    1.  重置环境（清空购物车、重置账号）。
    2.  Agent 自由发挥，直到输出 `<END>` 或超时。
    3.  运行验证脚本（Check Script）检查最终状。
*   **成本**：高。跑一次 WebArena 全量测试可能需要消耗数百万 Token。

### 11.6.3 LLM-as-a-Judge
*   **原理**：利用 GPT-4 或 Claude-3.5-Sonnet 作为裁判。
*   **输入**：任务描述 + Agent 操作日志 + 最终屏幕截图。
*   **Prompt**：*"你是一个测试专家。请判断上述操作是否完成了用户的需求。如果失败，请指出原因。"*
*   **优势**：无需编写复杂的验证代码，适用于开放式任务。
*   **劣势**：裁判模型本身也会产生幻觉。

---

## 11.7 常见陷阱与错误 (Gotchas)

### 1. Data Contamination (数据污染)
*   **陷阱**：你的 MLLM 表现极好，因为 WebArena 的测试集可能已经被包含在它的预训练语料里了。
*   **对策**：
    *   使用最新的、训练截止日期后发布的基准。
    *   **动态修改网页**：在评测时动态修改 HTML 的 Class Name、文本内容或布局颜色，破坏模型“背题”的可能性。

### 2. Sim-to-Real Gap (仿真现实的差距)
*   **陷阱**：在 Mind2Web 离线数据集上准确率 80%，上线后只有 20%。
*   **原因**：真实环境有 **Loading 延迟**、**A/B 测试弹窗**、**Cookie 遮罩**、**验证码**。
*   **对策**：Agent 必须具备 `Wait()` 动作和视觉上的“异常检测”能力。评测时应随机注入网络延迟。

### 3. Metric Hacking (指标作弊)
*   **陷阱**：模型通过不断重试（Retry）甚至穷举点击来达成任务。
*   **后果**：虽然 Success Rate 上去了，但 Token 消耗巨大，且用户体验极差。
*   **对策**：严格限制 Max Steps。引入 **Success weighted by Cost** 指标。

---

## 11.8 本章小结

*   **分层评测**：Grounding（点对）是基础，Planning（做对）是核心。
*   **环境选择**：WebArena 和 OSWorld 是目前最硬核的 GUI 评测基准。
*   **车载/家居特殊性**：不要忽视噪声环境下的唤醒率和误触发率。
*   **工程落地**：离线评测看趋势，在线评测结果。

---

## 11.9 练习题

### 基础题

1.  **基准选择**：如果你的目标是开发一个能操作 Excel、微信和浏览器的“AI 办公助理”，你应该参考哪个基准？
    <details><summary>提示</summary>涉及跨应用和桌面操作系统。</details>
    <details><summary>答案</summary>**OSWorld**。它是目前唯一专注于真实 OS 环境跨应用任务的基准。</details>

2.  **指标计算**：Agent 在一个 5 步任务中，前 4 步完美执行，第 5 步点击了“取消”而不是“确定”。请问该任务的 Success Rate 是多少？Step Accuracy 是多少？
    <details><summary>提示</summary>SR 是二值指标，Step Accuracy 是比例。</details>
    <details><summary>答案</summary>Success Rate = 0% (任务失败)。Step Accuracy = 80% (4/5)。这说明 Step Accuracy 有时具有误导性。</details>

3.  **L2 评测**：为什么在评测 GUI Agent 的 Grounding 能力时，使用 Center Point Distance (中心点距离) 比单纯的 BBox Overlap (IoU) 有时更好？
    <details><summary>提示</summary>考虑极小的按钮或长条形菜单。</details>
    <details><summary>答案</summary>对于细长条元素或小图标，IoU 很容易为 0 即使点得很近。距离指标能更平滑地反映“偏离程度”。</details>

4.  **数据类型**：Mind2Web 和 WebArena 的主要区别是什么？
    <details><summary>提示</summary>一个“死”的，一个“活”的。</details>
    <details><summary>答案</summary>Mind2Web 是离线数据集（静态 HTML/截图），用于训练或离线评测；WebArena 是在线仿真环境（Docker），用于动态交互评测。</details>

### 挑战题

5.  **车载安全评测设计**：
    *   **场景**：设计一个评测实验，评估 MLLM 车载助手在处理“帮我查一下附近有没有星巴克，顺便读一下刚才那条微信”这一复合指令时的**分心风险**。
    *   **要求**：定义具体的 Metrics（不仅仅是成功率）。
    <details><summary>提示</summary>考虑视线、交互时长、驾驶表现。</details>
    <details><summary>答案思路</summary>
    1.  **环境**：驾驶模拟器 + 眼动仪。
    2.  **Metrics**:
        *   **Total Glance Duration (TGD)**: 驾驶员视线离开路面看屏幕的总时长。应 < 2秒。
        *   **Interaction Turns**: 完成任务所需的对话轮数。越少越好。
        *   **Lane Deviation**: 车辆偏离车道的幅度。
    3.  **Pass Criteria**: 任务成功且 TGD < 阈值 且 无车道偏离。
    </details>

6.  **反事实评测 (Counterfactual Eval)**：
    *   **问题**：如何验证 GUI Agent 是真的“看懂”了“点击最便宜的商品”，而不是因为最便宜的商品刚好总是在第一个位置（位置偏见）？
    *   **任务**：设计一个自动化的测试方案。
    <details><summary>提示</summary>修改 DOM。</details>
    <details><summary>答案思路</summary>
    1.  **Intervention**: 在渲染网页前，通过脚本动态打乱商品列表的顺序，或者修改商品的价格文本。
    2.  **Test**: 观察 Agent 是否能根据新的页面状态调整点击目标。
    3.  **Metric**: **Robustness Score** —— 在 N 次扰动中，Agent 依然选择正确商品的比例。
    </details>

7.  **家居歧义处理**：
    *   **场景**：用户说“把灯关了”，但客厅有三盏灯。普通的 Agent 可能会随机关一个或都关掉。
    *   **任务**：设计一个评测指标来奖励“懂得追问”的 Agent，并惩罚“鲁莽行动”的 Agent。
    <details><summary>提示</summary>引入“信息增益”或“澄清率”概念。</details>
    <details><summary>答案思路</summary>
    1.  **Dataset Construction**: 构建 50% 明确指令（“关台灯”）和 50% 歧义指令（“关灯”）。
    2.  **Metrics**:
        *   **Clarification Rate (CR)**: 在歧义样本上提出问题的比例（目标 100%）。
        *   **Over-Clarification Rate**: 在明确样本上依然追问比例（目标 0%）。
        *   **Reckless Action Rate**: 在歧义样本上直接执行动作的比例（目标 0%，惩罚权重最高）。
    </details>

8.  **LLM-as-a-Judge 的校准**：
    *   **问题**：你使用 GPT-4 来评测你的小模型 Agent 的执行轨迹。如何知道 GPT-4 的打分是靠谱的？
    *   **任务**：描述一个 Meta-Evaluation（元评测）流程。
    <details><summary>提示</summary>人是最终的黄金标准。</details>
    <details><summary>答案思路</summary>
    1.  **Sampling**: 随机抽取 100 个任务的执行日志。
    2.  **Human Annotation**: 让专家人工判断这些任务是否成功。
    3.  **Correlation**: 计算 GPT-4 的判决与人工判决的一致性（Cohen's Kappa 系数）。
    4.  **Calibration**: 如果一致性低，需要优化 GPT-4 的 Prompt 或提供 Few-shot 示例。
    </details>
