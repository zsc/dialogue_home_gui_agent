# Chapter 9：基于 MLLM 的 GUI Agent：规划、记忆、执行与自我纠错

## 1. 开篇段落

在解决了“看见并定位”（Grounding）的问题后，我们来到了 GUI Agent 最核心的控制中枢。如果说多模态理解是 Agent 的“眼睛”，那么本章探讨的规划、记忆与执行机制则是它的“大脑”与“四肢”。

一个能够完成真实世界任务的 Agent，绝不仅仅是一个“下一步预测器”。它必须具备**长程规划能力**以拆解复杂任务，拥有**记忆机制**以处理多页面的状态流转，掌握**鲁棒的执行策略**以应对网络延迟与动态渲染，最重要的是，它需要具备**反思与自我纠**的能力——当页面报错或操作无效时，不是呆滞地重复，而是像人类一样寻找替代方案。本章将深入探讨 Observe-Plan-Act 闭环中的核心算法与工程实践。

---

## 2. 规划：从“下一步点哪”到“全局策略”

在 GUI 场景中，任务的复杂度往往呈非线性增长。简单的“点击搜索”只需单步决策，而“订一张下周去北京且价格最低的机票并报销”则涉及搜索、筛选、比价、填表、支付、截图保存等一些列具有强依赖关系的操作。

### 2.1 规划架构：分层与模块化

为了解决长程任务中的“迷失”问题（Lost in the Middle），工程上通常放弃单体的大模型端到端控制，转而采用**分层规划（Hierarchical Planning）**架构。

*   **Meta-Planner（元规划器 / 策略层）**
    *   **职责**：负责任务拆解与状态管理。它不关心具体的按钮坐标，只关心业务逻辑。
    *   **输入**：用户指令、当前任务度摘要。
    *   **输出**：自然语言描述的子任务队列（Sub-goal Queue）。
    *   *示例*：`["登录系统", "导航到报销页面", "新建申请单", "上传发票", "提交审核"]`。
*   **Action-Planner（动作规划器 / 执行层）**
    *   **职责**：将当前的子任务转化为具体的 UI 动作序列。它负责与当前页面的 DOM/截图打交道。
    *   **输入**：当前子任务（如“新建申请单”）、当前屏幕截图、DOM 树。
    *   **输出**：原子动作或代码片段（如 `click('#create-btn')`）。

```ascii
User Instruction: "Download all invoices from last month and email them to Finance."
       |
       v
+-----------------------+
|  Meta-Planner (LLM)   | <--- (Long-term Memory & Rules)
+-----------------------+
       |
       | Generates Plan: [Login, Filter Date, Download Loop, Open Email, Attach, Send]
       v
+-----------------------+       +-------------------------+
|   Sub-goal Dispatcher | ----> | Action-Planner (MLLM)   |
+-----------------------+       +-------------------------+
       ^                                  |
       | Update Status (Done/Fail)        | Generates Actions
       |                                  v
+-----------------------+       +-------------------------+
|   State Tracker       | <---- | Environment (Browser/OS)|
+-----------------------+       +-------------------------+
```

### 2.2 动态重规划（Dynamic Replanning）

传统的自动化脚本是线性的，而 Agent 是适应性的。环境的不确定性（如弹出的广告、库存不足提示、页面布局 AB 测试）要求 Agent 必须具备重规划能力。

*   **前置条件检查（Pre-condition Check）**：在执行子任务前，先判断当前页面状态是否符合预期。例如，要执行“登录”，必须先确认当前在“登录页”。
*   **错误触发重规划**：当 Action-Planner 连续多次失败，或者遇到无法处理的弹窗时，控制权上交回 Meta-Planner。Meta-Planner 可能会决定：“无法自动下载，改为截图保存”，从而生成新的子任务队列。

> **Rule of Thumb (规划粒度)**
> **“想得远，做得近”。** 全局计划（Meta-Plan）应该覆盖整个任务流程，但具体的动作执行（Action-Plan）应该仅限于当前可见的屏幕范围。切忌让 Agent 一次性生成跨页面的具体点击步骤，因为页面加载后的状态几乎总是不可预测的。

---

## 3. 记忆机制：克服“金鱼记忆”

GUI 交互通常产生大量的 Tokens（DOM 树极大，截图也是高维数据）。受限于上下文窗口（Context Window），Agent 无法将所有历史帧都塞入 Prompt。因此，设计高效的记忆系统至关重要。

### 3.1 记忆分层设计

1.  **感知记忆（Sensory Memory / Working Memory）**
    *   **内容**：**当前**页面的完整 DOM、A11y Tree 和高分辨率截图。
    *   **作用**：用于 Grounding 和当前步的决策。
    *   **生命周期**：极短，通常只保留最 1-2 帧。
2.  **情景记忆（Episodic Memory / Trajectory History）**
    *   **内容**：过去的操作轨迹摘要。
    *   **格式**：`(Step 1: Clicked "Search", Result: Page loaded; Step 2: Typed "Apple", Result: List updated)`。
    *   **压缩策略**：随着步数增加，必须对早期步骤进行文本摘要，甚至丢弃 DOM 信息，只保留“做过什么”和“结果如何”的语义描述。
3.  **语义/程序记忆（Semantic/Procedural Memory）**
    *   **内容**：RAG 检索库。包含“如何使用该网站”的手册、常见的图标含义、账号密码（需加密）、用户偏好。
    *   **作用**：跨任务复用经验。例如，Agent 记住了“在这个 CRM 系统里，保存按钮通常在右上角的三个点菜单里”。

### 3.2 状态追踪（State Tracking）

除了被动的记忆，Agent 还需要主动维护一个**世界状态（World State）**。这通常是一个结构化的 JSON 对象：

```json
{
  "current_app": "Gmail",
  "logged_in": true,
  "task_progress": "3/5 sub-goals completed",
  "clipboard_content": "Invoice_001.pdf",
  "last_error": null
}
```
每次动作执行后，Agent 不仅要根据视觉反馈更新记忆，还要显式更新这个状态对象，以保证跨应用操作的一致性。

---

## 4. 执行：动作原语与同步难题

有了计划和记忆，Agent 需要通过“手”来改变世界。执行层是将抽象决策转化为底层系统调用的关键。

### 4.1 动作空间（Action Space）的选择

动作空间的设计决定了 Agent 的上限。常见的有三种范式：

1.  **坐标动作（Coordinate-based）**：
    *   `click(x, y)`。通用性最强，适用于所有 OS 和游戏，但最脆弱（分辨率一变就挂）。
2.  **语义/元素动作（Element-based）**：
    *   `click(element_id="submit_btn")`。Web Agent 的主流，依赖 DOM 解析。鲁棒性较好，但无法处理 Canvas 或远程桌面。
3.  **代码生成（Code Generation）**：
    *   Agent 直接生成 Python/Selenium/Playwright 代码块。
    *   **优点**：支持逻辑控制（if/loop）。例如：“遍历表格里的每一行，直到找到'张三'”。
    *   **风险**：生成的代码可能死循环或包含危险操作。

### 4.2 最大的工程挑战：异步等待（Handling Asynchrony）

人类操作 GUI 时，会下意识地等待“转圈”结束。Agent 如果没有这个机制，会以毫秒级速度连续点击，导致任务失败。

*   **视觉轮询（Visual Polling）**：
    *   执行动作后，Agent 启动一个轻量级视觉模型（或传统 CV 算法），以 100ms 为间隔检查屏幕变化（像素差异 Diff）。只有当屏幕静止（Settled）超过阈值时间，才认为动作完成。
*   **DOM 变动监听（Mutation Observer）**：
    *   在 Web 环境下，注入 JS 脚本监听 DOM 树变化。当网络请求（Network Idle）归零且 DOM 不再剧烈抖动时，通知 Agent 继续。

---

## 5. 验证与自我纠错（Verify & Correct）

这是区分“脚本”与“智能体”的分水岭。脚本在遇到错误时会崩溃，而 Agent 会尝试修复。

### 5.1 验证环路（Verification Loop）

每一次执行（Act）后，都必须跟随一次观察（Observe）和评估（Evaluate）。

*   **隐式验证**：通过对比前后两帧截图。如果截图完全一样，通常意味着点击无效（没点中或页面卡死）。
*   **显式断言**：Agent 在生成动作时，同时生成预期的**后置条件（Post-condition）**。
    *   *Action*: `click("登录")`
    *   *Expectation*: `Look for text "Welcome" or element "#user-avatar"`
    *   *Check*: 检查 Expectation 是否满足。

### 5.2 纠错策略（Correction Strategies）

当验证失败时，Agent 进入反思模式（Self-Reflection）：

1.  **参数微调（Parameter Tweak）**：
    *   *场景*：点击没反应。
    *   *对策*：可能是坐标偏差。尝试在目标区域中心向外扩散点击，或切换到基于文本的定位。
2.  **环境重置（Environment Reset）**：
    *   *场景*：页面白屏或弹出未知遮罩。
    *   *对策*：刷新页面（Refresh），或点击浏览器的“后退”按钮，回到上一个已知的稳态。
3.  **策略回退（Strategy Rollback）**：
    *   *场景*：本该有的按钮不存在（如“添加到购物车”消失，可能是缺货）。
    *   *对策*：修改 Meta-Plan，放弃当前路径，尝试搜索同款商品的其他链接。
4.  **求助（Human Handoff）**：
    *   *场景*：遇到验证码（CAPTCHA）或高风险确认（转账）。
    *   *对策*：暂停执行，截图并弹窗询问用户。

```ascii
[ Plan ] -> [ Act ] -> [ Observe ]
                           |
                           v
                  [ Verification ]
                  /      |       \
            (Success)  (Fail)   (Uncertain)
                |        |          |
            [Next Step] [Reflect] [Ask User]
                         |
                 (Generate Correction)
                         |
                  [Retry / Rollback]
```

---

## 6. 多应用与跨窗口工作流

现实任务往往不局限于单一浏览器窗口。

*   **剪贴板中转**：剪贴板是 OS 级别的通用数据总线。Agent 必须具备可靠的 `read_clipboard()` 和 `write_clipboard()` 能力，并将其作为一种“不可见的模态”纳入感知。
*   **焦点管理**：在发送键盘指令前，必须显式调用 `activate_window()`。很多失败是因为 Agent 对着后台窗口疯狂输入。
*   **文件系统**：涉及上传/下载时，GUI 往往会弹出系统级的文件选择器。这是 Web Agent 的噩梦（因为 DOM 消失了）。解决方案通常是退化到基于视觉（CV）的坐标点击，或使用 OS 级别的 Accessibility API。

---

## 7. 本章小结

*   **分层规划**：利用 Meta-Planner 处理业务逻辑，Action-Planner 处理 UI 交互，解耦复杂性。
*   **记忆压缩**：区分瞬时的感知记忆和长期的情景记忆，历史轨迹进行语义摘要以节省 Token。
*   **执行鲁棒性**：动作不仅仅是点击，还包括“等待”和“确认”。解决 UI 异步加载是工程稳定性的关键。
*   **自我纠错**：建立 Observe-Expect-Verify-Correct 闭环，允许 Agent 在失败中学习和恢复。
*   **状态一致性**：跨应用操作时，显式追踪剪贴板、焦点和文件状态。

---

## 8. 练习题

### 基础题 (50%)

**Q1. 动作与规划分离**
为什么建议将“业务规划”和“UI 动作执行”分开成两个模块（或两次 LLM 调用），而不是让一个 LLM 一次性生成所有步骤？

<details>
<summary>点击查看提示与答案</summary>

*   **提示**：考虑上下文窗口限制、误差累积以及 UI 的动态性。
*   **参考答案**：
    1.  **容错性**：如果一次性生成所有步骤，一旦中间某一步 UI 变化（如弹出广告），后续所有步骤都会失效。分步执行允许每一步都基于最新状态调整。
    2.  **上下文长度**：具体的 DOM/截图信息量巨大，无法一次性塞入整个任务流程的观测数据。分层允许 High-level Planner 只看摘要，Low-level Planner 只看当前页。
    3.  **专注度**：分离后，High-level 专注逻辑（买票还是订房），Low-level 专注操作（点这个坐标还是那个图标），减少了模型顾此失彼的概率。

</details>

**Q2. 异步等待实现**
编写一段伪代码，描述一个鲁棒的 `click_and_wait` 函数。要求包含动作执行、等待条件以及超时处理。

<details>
<summary>点击查看提示与答案</summary>

*   **提示**：不要只用 `sleep`。考虑 Snapshot 比较或 DOM 监听。
*   **参考答案**：
    ```python
    def click_and_wait(element, timeout=5000):
        # 1. 记录初始状态
        start_dom_hash = get_dom_hash()
        start_screenshot = take_screenshot()

        # 2. 执行动作
        perform_click(element)

        # 3. 循环检查稳定性
        elapsed = 0
        while elapsed < timeout:
            current_dom_hash = get_dom_hash()
            # 如果 DOM 变了且最近 500ms 没再变（Settled）
            if current_dom_hash != start_dom_hash and is_network_idle():
                return "Success: Page Updated"
            sleep(100)
            elapsed += 100

        # 4. 超时处理（可能点击没反应，或者页面本身就不该变）
        return "Warning: Timeout with no visual change"
    ```

</details>

**Q3. 记忆摘要**
Agent 已经操作了 20 步。请设计一个策略，如何构建 Prompt 传给 LLM，既能让它知道之前的操作历史，又不至于撑爆 Token 上下文？

<details>
<summary>点击查看提示与答案</summary>

*   **提示**：最近的步骤需要详细，久远的步骤只需要意图。
*   **参考答案**：
    采用**滑动窗口 + 语义摘要**策略：
    1.  **最近 3 步**：保留完整信息（Action + 简化的 Observation + 结果反馈）。
    2.  **第 4-20 步**：将其缩为自然语言描述。例如："Steps 4-10: Successfully logged in and navigated to the settings page."
    3.  **初始目标**：始终保留用户的原始指令（Original Instruction）。
    4.  **Prompt 结构**：`[System Prompt] + [Original Task] + [Summarized History] + [Recent History (Detailed)] + [Current State] -> Next Action`。

</details>

### 挑战题 (50%)

**Q4. 幻觉与验证 (场景分析)**
Agent 正在操作一个电商网站。它执行了 `click("Add to Cart")`。
(1) MLLM 可能会产生哪种“成功幻觉”？
(2) 请设计至少 3 层验证逻辑来戳破这种幻觉。

<details>
<summary>点击查看提示与答案</summary>

*   **提示**：模型可能会因为点击了这个动作就认为成功了，而忽略了页面上的红色报错小字。
*   **参考答案**：
    *   **幻觉类型**：Agent 认为只要发出了点击指令且程序没报错，任务就完成了。实际上可能库存不足，或者未选择尺码。
    *   **3层验证逻辑**：
        1.  **视觉验证 (Visual)**：检查页面是否出现了确认弹窗（Toast）或购物车图标上的数字是否 +1。
        2.  **DOM 状态验证 (State)**：检查原本的 "Add to Cart" 按钮文案是否变成了 "Added" 或者按钮是否变灰。
        3.  **反事实验证 (Counterfactual)**：如果前两者都不确定，Agent 应尝试点击购物车图标进入购物车页面，检查商品列表中是否存在该商品。这是最“昂贵”但最可靠的验证。

</details>

**Q5. 跨应用数据流转架构**
设计一个 Agent 架构，任务是从 Excel 读取姓名，去 CRM 系统查询，然后发邮件。如果 CRM 系统查询结果为空，或者 Excel 单元格为空，Agent 该如何处理？请画出包含“控制流”和“数据流”的逻辑图。

<details>
<summary>点击查看提示与答案</summary>

*   **提示**：需要引入变量存储和条件判断（If-Else）。
*   **参考答案**：
    需要引入**工作记忆（Variables）**和**逻辑控制器**：
    1.  **Read Excel** -> 将单元格内容存入 `memory.current_name`。
    2.  **Check Empty** -> 逻辑门：If `memory.current_name` is None, Skip to next row.
    3.  **Search CRM** -> Type `memory.current_name` -> Get Result.
    4.  **Parse Result** -> MLLM 判断结果页面。If "No results found" -> Mark "Not Found" in Excel -> Continue loop.
    5.  **Send Email** -> Only if CRM result valid -> Draft email.
    *   **关键点**：Agent 不能只是“看和点”，必须具备将屏幕上的像素转化为**结构化数据**并存储在本地变量中的能力，以便在后续步骤中使用或进行逻辑判断。

</details>

**Q6. 死循环打破机制 (Deadlock Breaking)**
Agent 陷入了这样的循环：点击“下一步” -> 页面弹出“请勾选协议”（弹窗很小，Agent 没注意到） -> 页面没跳转 -> Agent 以为没点到，再次点击“下一步” -> ...
如何设计一种通用的机制来检测并打破这种死循环？

<details>
<summary>点击查看提示与答案</summary>

*   **提示**：利用截图哈希（Hash）或动作历史 N-gram。
*   **参考答案**：
    1.  **循环检测**：维护一个最近动作和页面状态的队列。如果发现 `(Action=Click_Next, State_Hash=0xA1)` 连续出现了 3 次，触发死循环警报。
    2.  **打破策略（Breakout Heuristic）**：
        *   **策略 A (视觉重扫)**：强制对全屏进行 OCR 和极细粒度的检测，寻找包含 "Error", "Required", "Please" 等关键词的区域。
        *   **策略 B (随机扰动)**：如果策略 A 失败，尝试点击屏幕上的空白处（关闭可能的隐形遮罩），或者按 ESC 键。
        *   **策略 C (求助)**：将当前截图发给用户，附言：“我卡在这里了，看似点击无效，请指示。”

</details>

---

## 9. 常见陷阱与错误 (Gotchas)

1.  **DOM 树过大导致的截断风险**
    *   *问题*：真实网页（如淘宝、亚马逊）的 DOM 极其庞大，超过 Token 限制直接被截断，导致底部的按钮“不可见”。
    *   *对策*：**必须**实施 DOM 剪枝（Pruning）。剔除 `<script>`, `<style>`, 隐藏元素（`display: none`），以及没有交互属性的嵌套 `div`。或者，仅依赖 Accessibility Tree。

2.  **状态污染 (State Pollution)**
    *   *问题*：上一个任务登录了账号 A，下一个任务需要账号 B，但 Agent 忘记登出，导致直接在 A 的环境下操作，引发数据泄露或任务失败。
    *   *对策*：在任务开始前，强制执行“环境清理”（如隐身模式、清空 Cookies）。在 Agent 的元数据中明确记录当前的 Login State。

3.  **对“成功”的盲目自信**
    *   *问题*：Action-Planner 执行了点击，没有报错，就向 Meta-Planner 汇报“完成”。Meta-Planner 接着执行下一步，结果在错误的页面上乱点。
    *   *对策*：**Never trust the click.** 所有的“完成”汇报必须附带证据（Evidence），例如“我点击了提交，页面跳转到了 /success，且看到了'提交成功'字样”。

4.  **忽视系统级弹窗**
    *   *问题*：Web Agent 往往只关注浏览器视口。当浏览器弹出“是否允许获取位置”或“保存密码”的**原生**对话框时，Agent 完全看不到（因为它们不在 DOM 里），导致卡死。
    *   *对策*：必须混合使用 DOM 信息和**纯视觉（Screenshot）**信息。当 DOM 操作无效时，回退到纯视觉模式去寻找这些覆盖在浏览器之上的系统 UI。
