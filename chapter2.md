# Chapter 2：传统方法回顾：从规则到端到端（得失）

## 1. 开篇与学习目标

在 ChatGPT 和 GPT-4 横空出世之前，任务型对话系统（Task-Oriented Dialogue Systems, TODS）已经经历了三十年的演进。从早期的电话银行 IVR（互动式语音应答），到苹果 Siri、亚马逊 Alexa，再到车载语音助手，这些系统支撑了数以亿计的设备。

然而，作为开发者，我们往往对这些系统感到“爱恨交加”：
*   **爱**它的**确定性**：一旦写好规则，它绝对不会在“打开空调”时突然给你讲个笑话。
*   **恨**它的**僵化**：用户只要稍微换个说法（“这屋里太闷了”），系统就能回复“对不起，我没听懂”。

本章将深入解剖传统对话系统的“内脏”。我们不仅要看它们是如何工作的，更要看它们**为什么会失败**。理解这些局限性（特别是 NLU 的脆弱性和状态跟踪的复杂性），是设计新一代基于 MLLM 的 Agent 的先决条件——因为 MLLM 的核心优势正是填补这些坑，而 MLLM 的劣势（幻觉、延迟）又恰恰是传统方法的强项。

**本章学习目标**：
1.  **解构流水线**：深入理解 ASR、NLU、DST、Policy、NLG 五大组件的数据协议。
2.  **掌握 Schema 设计**：学会如何定义意图（Intent）和槽位（Slot），并理解“本体设计（Ontology Design）”的难点。
3.  **洞察错误传播**：理解级联失效（Cascading Failure）现象，为什么 ASR 的一个小错误会导致整个任务崩溃。
4.  **GUI 自动化的前世**：回顾基于 DOM 树和坐标的脚本自动化（RPA），理解其面对动态网页时的脆弱性。
5.  **工程直觉**：建立“何时使用规则，何时使用模型”的判断力。

---

## 2. 经典流水线：ASR → NLU → DST/DM → NLG → TTS

这是工业界最标准的架构，通常被称为 **Pipeline Architecture**。系统被切分为独立模块，通过结构化数据（JSON/XML）进行通信。

### 2.1 组件详解与数据流全景图

```ascii
[ 用户世界 (User World) ]                 [ 系统世界 (System World) ]
        |
    (声波/Audio)
        v
+----------------+
|      ASR       |  <-- 自动语音识别
| (Speech Recog) |      挑战：噪声、方言、尾点检测(VAD)
+----------------+
        |  输出: "帮我定张去上海的票" (Text Hypothesis)
        v
+----------------+
|      NLU       |  <-- 自然语言理解 (核心瓶颈之一)
| (Understanding)|      任务1：Intent Classifier (意图分类)
+----------------+      任务2：Slot Tagger (槽位填充)
        |
        |  输出: Frame { Intent: BookTicket, Slots: {Dest: Shanghai} }
        v
+-------------------------+
|           DM            |  <-- 对话管理 (大脑)
| (Dialogue Management)   |
| +---------------------+ |
| | DST (State Tracker) | |  <-- 记忆模块：更新状态
| | State: {Dest=Shanghai}||      History + New Frame = Current State
| +---------------------+ |
|           |             |
| +---------------------+ |
| | Policy (Decision)   | |  <-- 决策模块：下一步干啥？
| | Action: Ask(Date)   | |      Lookup Table / RL / Rules
| +---------------------+ |
+-------------------------+
        |  输出: System Action { Act: Request, Slot: Date }
        |        (或者调用 Backend API 执行操作)
        v
+----------------+
|      NLG       |  <-- 自然语言生成
|  (Generation)  |      传统做法：基于模板 (Template-based)
+----------------+      "请问您想预订哪天的票？"
        |
        v
+----------------+
|      TTS       |  <-- 语音合成
|   (Synthesis)  |
+----------------+
        v
    (声波/Audio)
```

### 2.2 核心数据结构：语义帧 (Semantic Frame)

在传统系统中，模块间传递的不是“思想”，而是**语义帧**。这是 MLLM Function Calling 的前身。

*   **Intent (意图)**: 用户想要执行的原子动作。
    *   例如：`QUERY_WEATHER`, `SET_NAV_DEST`, `PLAY_MUSIC`.
*   **Slot (槽位/实体)**: 动作的参数。
    *   例如：`Location`, `Date`, `Artist`, `SongName`.

**示例 JSON**:
```json
{
  "text": "帮我把空调调到24度",
  "intent": "CONTROL_HVAC",
  "slots": {
    "device": "ac",
    "operation": "set_temp",
    "target_value": "24",
    "unit": "celsius"
  },
  "confidence": 0.98
}
```

> **关键洞察**：传统 NLU 的天花板取决于**Schema 设计**。如果你的 Schema 里没有定义 `target_value` 这个槽位，用户说破喉咙，系统也提取不出来。

---

## 3. 规则驱动时代：FSM 与“人工智障”的来源

在深度学习普及之前，对话管理（DM）主要依靠 **有限状态机 (Finite State Machine, FSM)**。即便现在，多车载系统的核心安全模块（如车辆设置）仍采用此逻辑。

### 3.1 状态机逻辑示例

假设我们要设计一个“拨打电话”的对话：

*   **State 0 (Idle)**: 等待唤醒。
*   **State 1 (Listening)**: 接收到 "Call X"。
    *   *Condition A*: 通讯录有 X -> **Action**: 拨打, 转 State 0。
    *   *Condition B*: 通讯录无 X -> **Action**: 询问 "没找到 X，请重说", 转 State 2。
    *   *Condition C*: 也就是 X 有歧义 (老张 vs 老章) -> **Action**: 询问 "是哪个？", 转 State 3。

### 3.2 优缺点分析

*   **优点 (Pros)**:
    1.  **白盒可控**: 每一个跳转路径都是程序员写死的，容易调试。
    2.  **资源极低**: 几 KB 内存就能跑，不需要 GPU。
    3.  **无幻觉**: 它绝不会自己编造一个电话号码拨出去。

*   **缺点 (Cons) —— 为什么被称为“人工智障”**:
    1.  **死板的流程**: 用户一旦跳出流程（例如在 State 3 突然问 "明天天气怎么样"）状态机通常无法处理上下文切换，只能报错或强行退出。
    2.  **维护爆炸**: 随着功能增加，状态数量呈指数级增长。一个全功能的车载助手可能包含数千个状态，维护这个庞大的 `if-else` 森林是开发者的噩梦。

---

## 4. 统计学习时代：泛化与级联失效

为了解决“死板”问题，2015-2020 年间，基于 BERT/LSTM 的 NLU 成为主流。

### 4.1 序列标注 (Sequence Labeling)

如何从“播放周杰伦的七里香”中提取信息？这被建模为一个分类任务。

**BIO 标注体系**:
*   **B (Begin)**: 实体开始
*   **I (Inside)**: 实体内部
*   **O (Outside)**: 无关词

| 输入 | 播放 | 周 | 杰 | 伦 | 的 | 七 | 里 | 香 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **标签** | O | B-Artist | I-Artist | I-Artist | O | B-Song | I-Song | I-Song |

这种方法的进步在于**泛化**：模型学到了上下文结构。即使用户说“播放 **张三丰** 的 **太拳**”，即使模型没见过张三丰，只要语境相似，它也能猜出这是 Artist 和 Song。

### 4.2 级联失效 (The Cascading Failure Problem)

这是流水线架构最致命的弱点。错误像滚雪球一样放大。

1.  **Level 1: ASR 错误**
    *   用户说：“我想去 **外滩** (Wai Tan)”。
    *   ASR 识别为：“我想去 **海滩** (Hai Tan)”。
2.  **Level 2: NLU 错误 (基于错误文本的“正确”理解)**
    *   NLU 尽职尽责地分析“我想去海滩”。
    *   Intent: `Navigation`, Slot: `Destination=Beach`。
3.  **Level 3: DM/Action 错误**
    *   DM 搜索地图，发现最近的“海滩”在几百公里外。
    *   系统回复：“正在为您导航去金山城市沙滩，距离 80 公里”。
4.  **Level 4: 用户崩溃**
    *   用户：“不仅听错了，还真的给我导过去了？”

> **MLLM 的区别**：在 MLLM 端到端方案中，模型可能拥有常识（Context Awareness）。如果上下文是“我在上海市旅游”，模型可能会质疑“海滩”这个识别结果，或者根据用户的纠正行为进行推理，而不是盲目执行。

---

## 5. 对话状态跟踪 (DST): 核心难题

**Dialogue State Tracking (DST)** 是对话系统的核心。它的任务是：**综合多轮对话历史，维护当前所有的已知信息 (Belief State)**。

### 5.1 为什么 DST 很难？

考虑以下对话：

> **User**: "找一家附近的川菜馆。"
> *   State: `Class=Sichuan`, `Range=Nearby`
>
> **System**: "找到俏江南，要去吗？"
>
> **User**: "太贵了，换个便宜点的。"
> *   State: `Class=Sichuan`, `Range=Nearby`, **`Price=Cheap`**
>
> **User**: "算了，还是去吃麦当劳吧。"
> *   State: **`Class=FastFood`**, **`Name=McDonalds`**, `Range=Nearby` (Price 约束可能需要移除，也可能保留)

DST 必须解决：
1.  **指代消解**: "换个" 指的是换什么？
2.  **状态修改**: "吃麦当劳" 意味着要覆盖掉 `Class=Sichuan`。
3.  **信息继承**: "麦当劳" 依然继承 `Range=Nearby` 这个约束。

传统 DST (如 TRADE, TripPy) 通常基于规则或专门的模型，一旦逻辑复杂（涉及修改、否定、条件约束），准确率会急剧下降。

---

## 6. GUI 自动化前史：脚本与 RPA 的局限

在 Agent 概念火热之前，GUI 自动化主要存在于**测试领域** (Selenium, Appium) 和 **RPA (Robotic Process Automation)** 领域。

### 6.1 基于 DOM 的自动化

传统脚本通过“选择器”定位元素：
`driver.find_element(By.XPATH, "//div[@id='submit-btn']").click()`

*   **隐性假设**:
    1.  **DOM 结构不变**: 如果开发者在外面套了一层 `div`，XPath 就挂了。
    2.  **属性不变**: 如果 id 从 `submit-btn` 变成了 `btn-submit-v2`，脚本就挂了。
    3.  **元素可见**: DOM 里有这个元素，但可能被弹窗挡住了，或者 CSS `display: none`。脚本强行点击会报错。

### 6.2 缺乏“视觉”的代价

传统 RPA 是“盲人”。它不知道：
*   这个按是红色的（表示危险）。
*   这个弹窗虽然有关闭按钮，但实际上是一个诱导广告。
*   页面布局错位了，文字重叠了。

这就是为什么传统 GUI Automation 只能用于**高度重复、环境受控**的内部流程，而无法做成通用的“智能助理”。

---

## 7. 本章小结：从流水线到 Agent 的进化契机

| 特性 | 传统流水线 (Pipeline) | 基于 MLLM 的 Agent |
| :--- | :--- | :--- |
| **架构** | 模块化 (ASR/NLU/DM) | 端到端 或 混合架构 (Observe-Think-Act) |
| **输入** | 主要是文本 (Text) | 多模态 (Text + Image + Audio) |
| **泛化性** | **弱**: 只能处理定义好的 Intent/Slot | **强**: Zero-shot 理解未见指令 |
| **鲁棒性** | **脆**: ASR 错一个字可能全错 | **韧**: 能通过语义纠错，或利用视觉辅助 |
| **开发成本** | 初期低，后期维护极高 (堆规则) | 初期高 (Prompt/Eval)，后期维护相对容易 |
| **可解释性** | **高**: 能定位是哪个模块的 Bug | **低**: "模型觉得该这么做" |
| **延迟** | **极低** (毫秒级) | **高** (秒级，云端推理) |

**结论**: MLLM 并不是要彻底抛弃传统方法。最好的系统往往是 **Hybrid (混合)** 的：用规则守住安全底线（如刹车、转账），用 MLLM 处理复杂交互和长尾需求。

---

## 8. 练习题

### 基础题 (熟悉材料)

<details>
<summary><strong>习题 2.1：状态更新逻辑 (DST)</strong> (点击展开)</summary>

**题目**:
维护一个简单的 DST 状态 `JSON`。
1. T1 User: "我想订一个大床房。"
   * State: `{ "room_type": "king" }`
2. T2 User: "要带窗户的。"
   * State: `?`
3. T3 User: "算了，改成双床房吧。"
   * State: `?`

请写出 T2 和 T3 时刻完整的 State JSON。

**提示**: 注意区分“增加约束”和“修改约束”。

<br>
<details>
<summary><strong>参考答案</strong></summary>

*   **T2 State**:
    ```json
    { "room_type": "king", "has_window": true }
    ```
    (约束叠加：继承 T1 的房型，增加了窗户要求)

*   **T3 State**:
    ```json
    { "room_type": "twin", "has_window": true }
    ```
    (约束修改：room_type 被覆写，但 has_window 依然保留)
</details>
</details>

---

<details>
<summary><strong>习题 2.2：Schema 设计陷阱</strong> (点击展开)</summary>

**题目**:
你需要设计一个控制车窗的 Intent。
初级工程师设计了两个意图：`OpenDriverWindow` (开主驾窗) 和 `OpenPassengerWindow` (开副驾窗)。
当用户说：“把所有窗户都打开”时，这个设计会遇到什么困难？请提出改进的 Schema 设计方案。

**提示**: 避免意图过度细分，应使用 Slot 来区分对象。

<br>
<details>
<summary><strong>参考答案</strong></summary>

*   **困难**: 如果用独立意图，系统可能无法同时触发两个意图，或者需要设计第三个意图 `OpenAllWindows`，导致意图数量组合爆炸（如果车有天窗、后窗，组合更多）。
*   **改进方案**:
    *   **Intent**: `ControlWindow`
    *   **Slot 1 (Action)**: `Open` / `Close` / `Half`
    *   **Slot 2 (Target)**: `Driver`, `Passenger`, `RearLeft`, `RearRight`, `All` (或者是一个 List)
    *   当用户说“全开”时，NLU 输出 `{Intent: ControlWindow, Action: Open, Target: All}`，由后端代码解析 `All` 并执行循环操作。
</details>
</details>

### 挑战题 (深入思考)

<details>
<summary><strong>习题 2.3：级联失效的防御</strong> (点击展开)</summary>

**题目**:
场景：语音控制导航。
ASR 经常把“去 **古北** (Gu Bei)” 识别成 “去 **湖北** (Hu Bei)”。
在不更换 ASR 模型的前提下，作为下游 DM (对话管理) 的开发者，你可以结合**车辆当前状态** (Context) 设计什么策略来缓解这个问题？

**提示**: 利用 GPS 信息和先验概率（Prior Probability）。

<br>
<details>
<summary><strong>参考答案</strong></summary>

**策略：基于地理围栏 (Geo-fencing) 的重排序/置信度加权**

1.  **获取下文**: DM 读取车辆 GPS，发现车在“上海市”。
2.  **距离计算**:
    *   候选 A (ASR 结果): “湖北” -> 距离上海 800km。
    *   候选 B (ASR N-Best 列表中的低分项): “古北” -> 距离当前位置 5km。
3.  **常识逻辑**: 用户在市区短途驾驶时，突然要求导航去 800km 外的一个省份的概率较低。
4.  **策略执行**:
    *   如果 ASR 结果是超远距离地点，且存在发音相似的近距离地点（通过拼音模糊匹配或 ASR 混淆矩阵），**主动发起澄清**：“您是想去附近的‘古北’，还是去‘湖北’省？”
    *   或者直接**提升**近距离地点的权重进行搜索。
</details>
</details>

---

<details>
<summary><strong>习题 2.4：从 RPA 到 Agent 的思维转变</strong> (点击展开)</summary>

**题目**:
传统 RPA 脚本：`Wait(3s) -> Click(x=200, y=500)`。
这种脚本经常因为网页加载慢了 1 秒而失败。
如果是基于 MLLM 的 GUI Agent，它应该如何利“视觉”能力来替代 `Wait(3s)` 这种死板的逻辑？请描述 Agent 的 Observe-Act 循环。

**提示**: Agent 是看屏幕的，它可以“确认”状态。

<br>
<details>
<summary><strong>参考答案</strong></summary>

**MLLM Agent 的 Closed-Loop 逻辑**:

1.  **Action**: Agent 发出点击指令。
2.  **Observe (Loop)**:
    *   Agent 不会死等 3 秒。它会每隔 0.5 秒截屏一次。
    *   **Visual Check**: 将截图输入 VLM (Visual Language Model)，询问：“页面加载完成了吗？期待的弹窗出现了吗？”
    *   如果 VLM 回答“还在加载 (Loading Spinner is visible)”，Agent 选择继续等待。
    *   如果 VLM 回答“出现了”，Agent 立即进行下一步。
    *   如果 VLM 回答“出现错误提示”，Agent 进入纠错流程。
3.  **优势**: 自适应网速，既不会白等，也不会抢跑。
</details>
</details>

---

## 9. 常见陷阱与错误 (Gotchas)

### 1. "Happy Path" 谬误
*   **现象**: 开发者只测试把空调开到26度”，测试通过就觉得做完了。
*   **陷阱**: 真实用户会说“有点冷”、“声音太大了”、“别吹我”。
*   **对策**: 在测试集中必须包含 **Negative Cases** (不支持的指令) 和 **Implicit Constraints** (隐式指令)。

### 2. 槽位值归一化 (Normalization) 的缺失
*   **现象**: NLU 提取到了 `Time="明天下午三点"`, `Time="明儿个下午3点"`, `Time="15:00 tomorrow"`.
*   **陷阱**: 后端 API 只能接收 ISO 时间戳。如果 NLU 没做归一化，后端代码里就要写无数个正则来处理这些变体。
*   **Best Practice**: NLU 层必须负责将自然语言的值转为标准值 (Canonical Value)。

### 3. 过度依赖 LLM 修复 ASR
*   **误区**: 认为有了 GPT-4，ASR 烂一点没关系，反正 GPT 能猜对。
*   **现实**: 专有名词（人名、地名、歌名）没有上下文可言。如果 ASR 听错了人名，GPT 再强也修不回来（因为它不知道你的通讯录里到底有谁）。
*   **Rule-of-Thumb**: 专有名词识别依然依赖于传统的**热词增强 (Hot-word Boosting)** 技术，不能完全指望大模型。
