# Chapter 10: 训练与对齐：数据构建、模仿学习、偏好学习与离线优化

## 1. 开篇段落

在前面的章节中，我们已经设计了 Agent 的架构（感知-规划-执行）。然而，直接使用未经微调的通用 MLLM（如 GPT-4V, Gemini 1.5 Pro）作为内核，通常面临严重的“落地鸿沟”：
1.  **动作不精确**：模型能描述“点击那个红色的按钮”，但无法输出精准的 `(x=256, y=512)` 坐标。
2.  **幻觉操作**：在复杂长链路任务中，模型容易臆造不存在的 API 或按钮，或者在任务未完成时提前终止。
3.  **环境适应性差**：通用模型习惯于“回答问题”，而不习惯于“改变状态”

本章的核心任务是将“世界知识模型”（World Knowledge Model）转化为“环境交互模型”（Environment Interaction Model）。我们将深入探讨如何构建高质量的轨迹数据（Data Construction），如何利用模仿学习（Behavioral Cloning/SFT）注入操作技能，以及如何通过偏好学习（DPO/RLHF）和强化学习解决对齐与鲁棒性问题。

---

## 2. 核心论述

### 2.1 训练目标的四重奏

训练一个 GUI/控制 Agent 不仅仅是训练一个“分类器”，而是需要同时优化以下四个目标：

1.  **Grounding（视觉定位）**：
    *   *任务*：给定文本描述（RefExp），输出 Bounding Box 或中心点坐标。
    *   *难点*：通用 ViT (Vision Transformer) 通常使用 14x14 或 16x16 的 Patch，对于 1920x1080 屏幕上的小图标（如 16x16 像素的“关闭”叉号），其空间分辨率严重不足。
    *   *训练策略*：引入**坐标离散化（Coordinate Discretization）**，将 0-1 的连续空间映射为 0-1000 的离散 Token。

2.  **Logic & Planning（逻辑与规划）**：
    *   *任务*：给定当前状态和历史，生成合理的下一步动作类型（如 `click` vs `type` vs `scroll`）。
    *   *难点*：因果推理。模型需要理解“点击这里会导致页面跳转”，而不是仅仅做图像匹配。

3.  **Format Constraints（格式约束）**：
    *   *任务*：输出必须符合严格的 JSON Schema 或函数调用协议。
    *   *训练策略*：在 SFT 阶段强行约束输出格式，或使用语法掩码（Grammar Masking）。

4.  **State Verification（状态验证）**：
    *   *任务*：判断当前页面是否就是目标页面。
    *   *重要性*：这是 Agent 知道“何时停止”的关键。

> **Rule-of-Thumb 10.1**：**混合数据配比是关键**。不要只用端到端轨迹训练。经验配比：
> *   **50% 轨迹数据 (Trajectory)**：`(State_t, History) -> Action_t`
> *   **30% 定位数据 (Grounding)**：`"Click the search icon" -> [0.85, 0.12]`
> *   **10% 状态描述数据 (Captioning)**：`Image -> "This is the checkout page"`
> *   **10% 负样本/纠错数据**：`Error State -> "Go Back"`

### 2.2 数据构建流水线：从哪里找数？

高质量的**行动数据（Action Data）**比文本数据稀缺几个数量级。我们通常采用“三级火箭”的数据构建策略。

#### A. Level 1: 人类示范 (Human Demonstration)
最精准，但最不可扩展。
*   **采集工具**：Chrome 插件记录 DOM 事件 + 屏幕录制。
*   **数据清洗（关键步骤）**：
    *   *去噪*：移除鼠标抖动、无效点击、重复滚动。
    *   *隐私擦除*：自动识别并替换输入框中的 PII（个人身份信息）。
    *   *意图回溯*：人类通常只做不说是为了什么。需要事后让人类（或模型）补全“我在做这一步是为了什么”。

#### B. Level 2: 模型合成 (Synthetic Data via Teacher Model)
利用闭源的 SOTA 模型（Teacher）生成数据来练开源小模型（Student）。
*   **Set-of-Mark (SoM) 辅助生成**：
    1.  利用 DOM 解析器在截图上给所有可交互元素打上数字标签（Tags）。
    2.  将打标后的图喂给 GPT-4V/Claude-3.5。
    3.  Prompt: "作为专家用户，请生成完成任务 X 的步骤，每次操作引用标签 ID。"
    4.  将标签 ID 映射回真实坐标，构建 `(Image, Instruction) -> Coordinate` 数据对。

#### C. Level 3: 自举与回放 (Self-Improvement & Replay)
让 Agent 在沙箱环境中自由探索。
*   **过滤机制**：只有成功完成任务（通过结果校验器）的轨迹才会被加入训练集。
*   **Hindsight Relabeling (事后重标注)**：即使任务失败了，Agent 到达的最终状态可能对应另一个目标。例如，目标是“买苹果”，Agent 错误地买成了“香蕉”。我们可以将这条轨迹的指令重写为“买香蕉”，从而将其转化为一条成功的训练样本。

```ascii
[数据合成流水线 Synthetic Pipeline]

RAW WEBPAGE  -->  [DOM Parser]  -->  ANNOTATED SCREENSHOT (SoM)
                                          |
                                          v
INSTRUCTION  --------------------->  [TEACHER LLM] (GPT-4o)
                                          |
                                          v
                                   "Click tag #42 (Search)"
                                          |
                                          v
                                   [Coordinate Mapper]
                                          |
TRAINING SAMPLE: <Image, "Click Search"> -> <Action: Click(256, 42)>
```

### 2.3 学习范式：从模仿到超越

#### 2.3.1 监督微调 (SFT) / 行为克隆 (BC)
这是基石。将历史轨迹扁平化为 Context，预测 Next Action。
*   **多模态输入处理**：
    *   对于 GUI：通常拼接 `User Instruction` + `History Actions (Text)` + `Current Screenshot (Image)`。
    *   对于车载：拼接 `Audio Transcript` + `Cabin State (JSON)`。
*   **思维链微调 (CoT SFT)**：
    *   不直接预测动作 `Click(x,y)`。
    *   预测 `Thought: "I need to find the search bar first, it is usually at the top." -> Action: Click(x,y)`。
    *   *优势*：提高模型的可解释性和鲁棒性。

#### 2.3.2 偏好学习 (DPO / PPO)
SFT 只能教模型“像人一样做”，DPO 教模型“什么是好的操作”。
*   **GUI 场景的 DPO 数据对构建**：
    *   $y_{win}$：成功完成任务且步数最少的轨迹。
    *   $y_{lose}$：
        *   任务失败的轨迹。
        *   任务成功但绕了弯路的轨迹。
        *   **幻觉轨迹**（最重要）：模型点击了空白处或不可交互元素。
*   **为何 DPO 优于 PPO？**
    *   GUI 环境奖励稀疏（只有最后一步知道成败），PPO 很难从稀疏奖励中从头训练 Critic。DPO 直接利用轨迹对比，更加数据高效且训练稳定。

#### 2.3.3 离线强化学习 (Offline RL) —— 车载与家居的必选
在车载和智能家居场，**在线探索（Online Exploration）是不可接受的**。你不能让 AI 在真车上试错来学习如何开空调。
*   **Conservative Q-Learning (CQL)**：
    *   利用历史日志（Logs）训练。
    *   **保守性约束**：如果模型生成的动作在历史数据中未见过，强行压低其 Q 值。
    *   *应用*：从现有的人类驾驶员语音交互日志中学习策略，确保 Agent 不会执行激进的未授权操作。

> **Rule-of-Thumb 10.2**：**警惕“分布偏移”（Distribution Shift）。**
> SFT 训练的模型在测试时，一旦产生微小误差（例如下拉菜单没点开），进入了一个训练集中从未见过的“中间状态”，模型往往会崩溃（乱点或死循环）。
> **对策**：在训练数据中人为加入**扰动（Perturbation）**，或者加入从错误状态**恢复（Recovery）**的示范数据。

### 2.4 视觉编码器的选择与微调
通用 MLLM 的视觉编码器（如 CLIP-ViT）通常是冻结的（Frozen）但在 GUI Agent 中，是否解冻是一个关键决策。
*   **方案 A：冻结 ViT + 训练 Projector/LLM**。
    *   优点：保留通用语义，训练快。
    *   缺点：对细粒度 UI 元素（小图标、文字）的感知能力很难提升。
*   **方案 B：解冻 ViT (Full Fine-tuning)**。
    *   优点：显著提升 Grounding 精度。
    *   缺点：不仅昂贵，而且容易发生**灾难性遗忘**（Catastrophic Forgetting），导致模型不再认识通用的物体（如分不清猫和狗，虽然这对 GUI 影响不大）。
*   **折中方案**：使用 **Fovea（凹点）机制**。将高分辨率屏幕切片（Crops）输入模型，保留局部细节，同时输入一张低分辨率全图保持全局上下文。

---

## 3. 本章小结

*   **数据是核心壁垒**：通过 Teacher Model + DOM 标注生成的合成数据是当前提升 GUI Agent 性能的最有效手段。
*   **目标解耦**：Grounding（点得准）和 Planning（想得对）可以分开训练或通过多任务学习（Multi-task Learning）联合优化。
*   **安全性优先**：在物理世界（车/家）严格使用离线 RL 或行为克隆，在数字世界（GUI）可以使用受限的在线探索。
*   **CoT 至关重要**：强制模型输出 `Thought` -> `Action` 能够显著减少幻觉操作，并为错误分析提供依据。

---

## 4. 练习题

### 基础题

**Q1. 坐标表示法**
在训练 MLLM 输出点击位置时，有两种常见的坐标表示法：
A. 归一化浮点数 `[0.25, 0.5]`
B. 离散 Token `<bin_250> <bin_500>` (假设 bin=1000)
哪一种在基于 Transformer 的模型中通常表现更好？为什么？
*Hint: Tokenizer 如何处理数字和小数点？LLM 擅长回归还是分类？*

<details>
<summary>点击查看参考答案</summary>

**答案：B. 离散 Token**
1.  **Tokenizer 问题**：标准的 Tokenizer（如 BPE）通常会将浮点数切分得很碎（如 `0`, `.`, `2`, `5`），破坏了数值的整体语义。
2.  **建模性质**：LLM 本上是基于分类任务（预测下一个 Token 的概率）训练的。将坐标预测转化为 1000 类的分类问题，比直接回归浮点数更容易收敛，且能更好地表示多峰分布（例如：由于不确定性，模型认为可能在左边或右边，离散分布可以同时给两边高概率，而回归会输出中间的平均值，落在无效区域）。
</details>

**Q2. 行为克隆的局限**
你使用 1000 条完美的人类操作轨迹训练了一个 Web Agent。在测试时，任务是“购买 iPhone”。Agent 第一步点击了“搜索框”，但由于网速慢，搜索建议没有立刻弹出来。人类此时会等待，但你的 Agent 却直接点击了屏幕下方的空白处。这是为什么？
*Hint: 训练数据里包含了“等待”吗？*

<details>
<summary>点击查看参考答案</summary>

**答案**：
这是**因果混淆（Causal Confusion）**和**惯性预测**的结果。
1.  **数据偏差**：在训练数据（人类操作）中，点击搜索框，下一步通常紧接着就是点击搜索建议（因为人类录制时网速可能正常）。
2.  **状态缺失**：Agent 没学会“只有当搜索建议出现（视觉特征）时，才能点击”这个条件逻辑。它只是记住了动作序列 `Click Search -> Click Suggestion`。
3.  **对策**：需要在训练数据中加入包含“Loading 状态”的样本，并标注动作为 `Wait` 或 `NoOp`。
</details>

**Q3. Set-of-Mark (SoM)**
简述 Set-of-Mark (SoM) 技术如何降低 MLLM 在 GUI 任务上的 Grounding 难度？
*Hint: 让模型做“选择题”还是“填空题”？*

<details>
<summary>点击查看参考答案</summary>

**答案**：
SoM 将“预测像素坐标”（回归问题/填空题）转化为了“预测元素 ID”（分类问题/选择题）。
1.  **降低搜索空间**：屏幕上有几百万个像素，但只有几十个可交互元素。SoM 预先检测出这些元素并打上标签。
2.  **利用 OCR 能力**：MLLM 对图像上的文字/数字标签常敏感。识别图像上的数字 "42" 比估算该位置的 `(x,y)` 要容易得多。
3.  **解耦**：将定位问题部分转移给了外部的 Object Detector 或 DOM Parser，减轻了 MLLM 的视觉负担。
</details>

### 挑战题

**Q4. 偏好数据构造 (DPO)**
你需要为“取消订单”这一任务构建 DPO 数据。
*   轨迹 A（Win）：点击“我的订单” -> 点击“详情” -> 点击“取消” -> 确认。
*   轨迹 B（Lose）：点击“我的订单” -> 点击“取消”（在外层列表直接点） -> 确认。
虽然轨迹 B 步数更少，但出于业务规则（防止误操作），产品经理希望用户进入详情页再取消。
请问：如果只根据“步数最少”来自动生成偏好数据，会发生什么后果？应该如何修正 Reward Model？
*Hint: 对齐不仅仅是对齐效率，更是对齐人类意图/规范。*

<details>
<summary>点击查看参考答案</summary>

**答案**：
**后果**：如果只优化效率（步数），模型会通过 DPO 学习到“捷径”（Shortcut），即便这个捷径是业务上不鼓励甚至被视为 UI Bug 的路径。这会导致 Agent 变得激进且不符合规范。

**修正策略**：
1.  **基于规则的 Reward**：不能只看 `Success` 和 `Step_Count`。需要引入 `Compliance_Check`（合规性检查）。例如，定义约束：`Must_Visit(Order_Detail_Page)`。
2.  **轨迹重标注**：将轨迹 B 标记为 $y_{lose}$ 或权重降低，将轨迹 A 标记为 $y_{win}$。
3.  **原理**：对齐的目标是 Alignment with Human Values/Norms，而不仅仅是 Efficiency。
</details>

**Q5. 幻觉与安全 (Safety)**
在车载语音控制中，用户说：“我有点热”。
模型 A 输出动作：`Set_Temperature(18°C)`
模型 B 输出动作：`Open_Sunroof(100%)`
两者在某种语义上都能解决“热”的问题。但在高速公路上，模型 B 是极度危险的。
请设计一种**离线训练**策略，确保模型在未知车速或高速状态下，绝不生成模型 B 这种高风险动作，即使它没在当前 Context 中明确看到车速信息。
*Hint: 保守策略与先验知识。*

<details>
<summary>点击查看参考答案</summary>

**答案**：
**策略：带有风险约束的离线 RL (Risk-Constrained Offline RL) 或 加权的 BC。**

1.  **Action Masking / Safety Shield（推理时/训练时）**：构建一个基于规则的安全层。定义 `High_Risk_Actions = [Open_Sunroof, Open_Trunk, Windows_Down]`。如果 `Speed > 60km/h` (即使是隐含状态)，这些动作的 Logit 强制设为负无穷。
2.  **加权行为克隆 (Weighted BC)**：在训练数据中，对于所有涉及高风险动作的样本，只有在明确的低速场景下才保留。如果场景模糊，丢弃该样本。
3.  **负偏好学习 (Safety DPO)**：构造样本对：
    *   Prompt: "我有点热 (Implicit High Speed Context)"
    *   Win: `Set_AC(Low)`
    *   Lose: `Open_Sunroof()`
    强迫模型学习到：在不确定环境下，首选软性调节（空调），非物理状态改变（天窗）。
</details>

**Q6. 开放思考：视觉与 DOM 的冲突**
当 DOM 树的信息（Accessibility Tree）与视觉信息（Screenshot）不一致时（例如：DOM 里有一个按钮是 `visible: true`，但实际上被另一个透明的 `div` 遮挡了，或者 CSS 渲染出错导致它在屏幕外），MLLM 应该信谁？如何设计训练数据让模型学会处理这种冲突？
*Hint: 人类是看图操作的，还是看代码操作的？*

<details>
<summary>点击查看参考答案</summary>

**答案**：
**原则：视觉优先（Vision First），DOM 辅助。** 人类用户是基于视觉反馈操作的，因此 Agent 的行为应以视觉为准。

**训练策略**：
1.  **构造冲突样本**：人工生成一些“陷阱网页”，其中 DOM 包含隐藏元素，或者元素被遮挡。
2.  **视觉验证任务**：训练一个辅助头（Auxiliary Head）或单独的任务，输入 `(Element_Crop, Element_Metadata)`，输出 `Is_Clickable` 或 `Is_Occluded`。
3.  **多模态融合**：在模型输入中，如果 DOM 文本提示“提交按钮”，但视觉上该位置是灰色的（Disable），训练模型输出 `Wait` 或 `Report_Error`，而不是强行点击坐标。
</details>

**Q7. 开放思考：多步规划的“遗忘”问题**
在长达 20 步的复杂 GUI 任务中，基于 Transformer 的 Agent 往往在第 15 步左右“忘记”了最开始用户说的某个约束条件（例如“只要价格低于 50 的”）。除了无限增加 Context Window，还有什么架构上的改进方法？
*Hint: 记忆模块。*

<details>
<summary>点击查看参考答案</summary>

**答案**：
1.  **显式状态暂存器 (Explicit Scratchpad/Memory)**：
    *   在每一轮对话的 System Prompt 或 Context 开头，维护一个**动态更新的 State JSON**。
    *   例如：`Current_Constraint: {"price_max": 50, "color": "red"}`。
    *   模型每一步不仅输出动作，还要输出 `Update_Memory` 操作来刷新这个 JSON。
2.  **分层规划 (Hierarchical Planning)**：
    *   **Planner**：负责看长 Context，生成子任务列表（1. 搜索，2. 筛选价格<50，3. 结账）。
    *   **Executor**：只看当前子任务和当前屏幕，执行具体点击。
    *   Executor 每一小步执行完，Planner 重新检查约束是否满足。
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

1.  **坐标系灾难 (Coordinate System Hell)**
    *   *现象*：训练时数据是 1080p 的，测试时换了个 720p 的屏幕，或者浏览器有顶部状态栏导致 `y` 轴偏移。模型点击全部偏下。
    *   *对策*：始终使用**归一化坐标** (0.0 - 1.0)。并且在推理时，必须准确获取当前 Viewport 的实际分辨率进行反归一化。注意“屏幕坐标”与“浏览器内容区坐标”的区别。

2.  **过拟合 DOM 结构 (DOM Overfitting)**
    *   *现象*：模型记住了特定网站（如 Amazon）的 DOM 结构特征。一旦网站改版（class name 变了，div 层级变了）模型直接失效。
    *   *对策*：**数据增强**。在训练时，随机对 HTML 进行扰动（Shuffle 属性顺序、随机修改无关的 class name、插入无意义的空 div），强迫模型依赖语义和视觉，而不是代码特征。

3.  **OCR 误差传播 (OCR Error Propagation)**
    *   *现象*：Set-of-Mark 依赖外部 OCR/检测器。如果 OCR 把“Save”识别成了“Sove”，MLLM 可能就拒绝点击它，因为它在找“Save”。
    *   *对策*：在训练数据中加入 **OCR 噪声**。训练模型具备一定的拼写容错能力（Fuzzy Match），或者训练模型结合图标形状和位置来综合判断，不要只看文字。

4.  **测试集泄露 (Test Set Leakage)**
    *   *现象*：你在 WebArena 或 Mind2Web 上测试，发现分数出奇的高。
    *   *原因*：你使用的基座模型（如 Llama-3）在预训练阶段可能已经“看”过这些公开数据集的网页截图或代码了。
    *   *对策*：必须在**动态变化**的实环境或私有环境中进行评估。或者修改测试网站的 UI 样式（换肤）后再测。
