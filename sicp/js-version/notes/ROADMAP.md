SICP 学习 ROADMAP（工程 / 系统导向版）

本路线不是刷完整本 SICP，而是战略性覆盖 1–4 章的核心抽象能力，
并将关键模型迁移到 C / 系统编程 / CSAPP 方向。

⸻

🎯 学习目标（Done Definition）

完成本 ROADMAP 后，你应当能够：
• 理解 递归 / 迭代 / 高阶过程 的本质区别
• 理解 数据抽象（list / tree / symbol）在内存中的真实结构
• 清楚解释 state / environment / closure 的工作方式
• 构建一个 最小解释器（eval / apply / env）
• 能将以上模型 用 C 语言重新实现或解释其内存语义

⸻

🧭 总体策略
• 语言策略
• JavaScript：快速跟课、验证思想
• C：关键模型重写（形成系统级理解）
• 不追求：刷完全部习题
• 只追求：每一题都能转化为「可解释、可迁移的能力」

⸻

Phase 1：Chapter 1 — Procedures & Recursion

关键词：递归 / 迭代 / 抽象过程

🟢 必做习题
• 1.1 —— 求值模型（热身）
• 1.11 —— 递归 vs 迭代（建议 JS + C）
• 1.16 —— 迭代式 exponentiation
• 1.18 —— 快速乘法（状态演化）
• 1.29 —— 高阶过程（函数作为参数）
• 1.31 —— accumulate 抽象
• 1.32 —— 抽象的再抽象

✅ Phase 完成标准
• 能清楚说明：什么是 process，而不是语法递归
• 能用 C 把递归过程改写成迭代过程

⸻

Phase 2：Chapter 2 — Data Abstraction（重点）

关键词：pair / list / tree / symbol / expression as data

🟢 必做（强制）

数据抽象（pair / list）
• 2.1 / 2.2 抽象接口
• 2.4 / 2.5 非直观实现 pair

要求：
• JS 实现一版
• C 实现一版（struct + 指针）

⸻

列表 / 树结构
• 2.17 / 2.18 / 2.23 列表 & 树
• 2.27 / 2.28 树递归

思考重点：
• 递归遍历 vs 显式栈
• 在 C 中如何表示树结构

⸻

符号数据 & 表达式
• 2.53 / 2.54 符号数据
• 2.56 / 2.57 表达式作为数据

为 Chapter 4 的解释器打基础

⸻

🟡 选做（任选 1–2）
• 2.59 / 2.61 —— 集合的不同实现
• 2.67–2.69 —— Huffman 编码

✅ Phase 完成标准
• 能画出 list / tree 在内存中的结构图
• 能解释：为什么这些结构天然适合解释器 / 编译器

⸻

Phase 3：Chapter 3 — State & Environment

关键词：state / closure / environment model

🟢 必做
• 3.1 —— 带状态的过程
• 3.2 —— 状态叠加
• 3.3 —— Account 模型
• 3.4 —— 状态保护

⸻

环境模型（非常关键）
• 3.9 / 3.10 环境模型

思考重点：
• 变量绑定在哪里？
• environment chain 如何实现？
• C 中是栈？堆？谁负责生命周期？

⸻

🟡 选做
• 3.5 —— Stream
• 3.6 —— 延迟求值

✅ Phase 完成标准
• 能解释 closure 捕获的到底是什么
• 能把 JS 的 closure 映射到 C 的数据结构

⸻

Phase 4：Chapter 4 — Metalinguistic Abstraction

关键词：eval / apply / interpreter

🟢 必做（最小解释器）
• 4.1 / 4.2 / 4.3 最小解释器

要求：
• JS：完整跑通 evaluator
• C：实现 mini evaluator（literal / variable / call）

⸻

🟡 选做（只选 1 个）
• 4.11 —— 环境表示
• 4.27 —— Lazy evaluation

✅ Phase 完成标准
• 能解释一门语言「如何解释自己」
• evaluator 的 env / AST / eval 流程清晰

⸻

📊 总量评估
• Chapter 1：约 7–8 题
• Chapter 2：约 12 题（重点）
• Chapter 3：约 6 题
• Chapter 4：约 3–5 题

👉 总计 ~30 题，但全部是高价值题目

⸻

🚀 后续衔接建议

完成本 ROADMAP 后，建议直接进入：
• CSAPP（Machine Level / Memory / Linking）
• 编译原理（AST / IR / VM）
• OS / Runtime / VM 实现

SICP 在这里的角色是：为系统级学习打抽象地基

⸻

📝 README 可用表述（示例）

• 覆盖 SICP 1–4 章核心抽象
• 所有关键模型都能解释其内存 / 状态含义
• 部分模型已用 C 重写
• 为 CSAPP / OS / Compiler 打下基础
