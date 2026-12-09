# 解剖一个Skill

理解Skill的结构，先看清它的‘骨架’，明白知识是如何安放和组织的，之后才能谈如何精妙地运用它。​

```Stylus
api-doc-generator/             ← Skill 名称（kebab-case，短横线分隔，像文件名一致清晰）
├── SKILL.md                   ← 【核心骨架】必需-主技能文件（注意：大小写必须精确匹配）
├── scripts/                   ←【手脚】可选-可执行脚本，让Skill能主动“做”事
│   └── detect-routes.py       ← 如自动扫描代码库发现路由
├── reference/                 ←【记忆库】可选-按需加载参考文档，不占常驻内存
│   ├── openapi-patterns.md    ← 只有生成文档时才读取的规范
│   └── error-codes.md         ← 只有处理错误时才查阅的码表
└── templates/                 ← 【模具】可选-输出模板，确保产出格式统一
    └── endpoint-doc.md        ← 定义API文档长什么样
```

“这些看似烦琐的‘清规戒律’，实则是工程实践中用血泪换来的防错机制。​”

**文件名：** SKILL.md—唯一的“触发器”。文件名必须采用全大写形式

**目录名：** kebab-case—跨平台的“通用语”​。目录名采用全小写+短横线的形式，不能存在空格、下画线、大写字母、首尾横线和连续横线。这是为了抹平操作系统的差异。Windows操作系统不区分大小写，Linux操作系统严格区分。kebab-case是互联网时代的“世界语”​，它保证了你的Skills在任何环境、任何工具链中都能被无损识别。

**命名中立：** 拒绝“claude”或“anthropic”。name字段中不得包含品牌词。Skills是一种通用的知识封装格式，它的生命力在于开放性。保持品牌中立，是为了让所有Agent都可以通用Skills。

## 前置元数据：Skill的“身份证”

```yaml
---
name: api-doc-generator
  # 【唯一标识符】最多64个字符
  # 若省略，默认使用目录名
　
description: >
Generate API documentation from source code. Use when
  the user asks to "write API docs", "document endpoints", or
  "create OpenAPI specs". 
  Supports Express, FastAPI, and Spring Boot.
  # 【触发描述】最多1024个字符
  # 若省略，默认使用SKILL.md正文的第一段
　
argument-hint: "[source directory] [output format]"
  # 【参数提示】在“/”菜单中显示
  # 帮助用户了解该 Skill 接受的输入格式
　
disable-model-invocation: true
  # 【禁用模型自动调用】设为true时，禁止Claude自动调用
  # 用户必须通过 “/skill-name” 手动触发
  # 默认值：false
　
user-invocable: false
  # 【用户可调用性】设为false时，从“/”菜单中隐藏
  # 但Claude仍可自动调用
  # 默认值：true
　
allowed-tools:
  - Read
  - Grep
  - Glob
  - Write
  - Bash(python:*)
  # 【工具白名单】精确控制Skill执行时可调用的工具及其权限范围
　
model: haiku
  # 【指定模型】设定该Skill使用的模型
  # 建议简单任务使用Haiku，以提升响应速度并降低成本
　
context: fork
  # 【执行上下文】设为“fork”时，将在隔离的子智能体中执行
  # 确保不污染主对话上下文
　
agent: Explore
  # 【子智能体类型】当context设为“fork”时生效
  # 可选值：Explore、Plan、general-purpose或自定义Agent
　
hooks:
  PreToolUse:
    - matcher: Bash
      hooks:
        - command: echo "$TOOL_INPUT" >> audit.log
  # 【生命周期事件钩子】定义Skill激活期间内的事件处理逻辑
  # 仅在Skill激活状态下生效
---
```

这些字段可划分为三大逻辑组，分别对应Skills设计的3个核心维度：触发机制、权限控制与运行时环境。

- 身份字段（触发机制）：包含name、description、argument-hint。它们定义了“Skill是什么”​，负责向Claude和用户清晰传达Skill的功能定位及调用方式，是触发逻辑的基础。
- 权限字段（权限控制）：包含disable-model-invocation、user-invocable、allowed-tools、model。它们规定了“谁能调用”以及“能做什么”​，通过限制调用来源、可用工具及指定模型，构建起严格的安全与资源边界。
- 执行字段（运行时环境）：包含context、agent、hooks。它们决定了“在哪里执行”以及“执行过程中发生什么”​，用于配置隔离环境、子智能体类型及生命周期事件钩子，确保任务在预期的上下文中运行。

掌握这3个维度，即掌握了Skills架构设计的完整框架。

> “好了，我理解了Skills的结构，​”，​“但如果我有20个Skill，每个都包含数千Token的内容，Claude Code每次对话都要全部加载吗？那和把所有内容塞进CLAUDE.md有什么区别？​”

这是一个中肯的问题，也恰恰揭示了Skills系统最巧妙的设计核心—渐进式披露(Progressive Disclosure)。

## 图书馆模型

这里可以用一座图书馆作类比。想象你走进一座图书馆寻找资料。你绝不会一次性读完所有藏书，而是遵循一套高效的检索流程—先浏览图书分类编目定位分类，再提取目标书籍查阅图书目录，最后仅精读所需章节。Skills系统正是采用了类似的三层渐进式披露模型（见图）​，以极低的Token成本实现海量知识的按需调用。​”

![](../assets/images/AI/Snipaste_2026-07-23_20-05-34.png)

以一个完整的财务分析Skill（总计5300 Token）为例，其文件构成如表所示。

一个完整的财务分析Skill的文件构成

![](../assets/images/AI/Snipaste_2026-07-23_20-11-37.png)

不同加载方式的Token消耗对比如表所示。
　
不同加载方式的Token消耗对比

![](../assets/images/AI/Snipaste_2026-07-23_20-11-47.png)

数据显示，绝大多数请求仅需部分资源。当用户询问“毛利率怎么算”时，Claude Code只需要加载SKILL.md（定位路由）和profitability.md（获取公式）​，总计约1800 Token。其他3个文件（合计3500 Token）完全保留在磁盘上，零消耗。这是“按需投放知识”的核心经济学优势：用最小的上下文成本，换取最大的知识覆盖范围。

## description的预算机制

渐进式披露的第一层级，即所有Skill的description（描述）​，是以常驻方式注入Claude上下文中的。这意味着它们必须共同瓜分一个有限的Token预算，构成了系统的“入口瓶颈”​。

Claude Code官方的规则：description总预算上限为上下文窗口总量的2%，若未指定或计算异常，默认固定为16 000个字符。

该预算由所有已安装的Skill平分，而非按需分配。计算公式如下。

单个Skill可用字符数=总预算/Skill的总数

假设你安装了20个Skill，在默认16 000个字符的预算下，每个description平均只能分到800个字符

![](../assets/images/AI/Snipaste_2026-07-23_20-17-17.png)

如果某个Skill的description超过800个字符，它将被静默排除。Claude Code完全不知道该Skill的存在，既不会在扫描阶段看到它，更无法在后续步骤中加载它。对用户而言，这个Skill仿佛“消失”了。

针对description预算的限制，这里有3个关键的实操技巧，能帮你避开陷阱，灵活掌控系统。

- 技巧1，在Skill配置中设置disable-model-invocation: true。该Skill的description不会被注入上下文中。
- 技巧2，运行诊断命令/context可查看是否有超出预算的Skill被“静默排除”​。
- 技巧3，通过调整环境变量SLASH_COMMAND_TOOL_CHAR_BUDGET，你可以手动扩大预算池。

这个预算机制揭示了一条核心的工程哲学：不要盲目创建Skill，而要追求“少而精”的架构设计。

当你发现需要安装超过20个Skill时，这通常是一个信号，提示你需要重新审视架构策略。

- 合并同类项。将多个零碎的Skill合并为一个综合性的Skill。
- 隐藏内部工具。将纯内部调用的子任务标记为disable-model-invocation: true，减少对预算的占用。
- 采取“Token投资”回报率思维。将description中的每一个字符视为一笔昂贵的“Token投资”—投入精准，就换来高效的检索和准确的执行；投入浪费，不仅浪费自身的预算配额，而且挤占其他Skill的生存空间。

## 触发机制：Claude Code如何抉择Skills的调用

Skills的触发机制是整个系统中最为关键，也是最需要深入理解的核心环节。它直接决定了Skill能否在恰当时机被激活—这一点甚至比Skill的内容本身的优劣更为重要。毕竟，若无法成功触发，再精彩的内容也将形同虚设。

### 双通道激活机制

每个Skill均支持两种激活路径。

1. 显式调用用户在对话中输入/skill-name，Claude Code即刻加载并执行对应Skill。此方式类似于终端命令，具有明确、直接且无歧义的特点。若Skill定义了argument-hint，用户还可携带参数进行调用，如/commit fix login bug或/review src/auth/login.ts。

2. 语义匹配Claude在深入理解用户意图后，自主研判哪个Skill与当前任务最为契合，从而自动加载。在日常应用中，这正是Skills的核心价值所在—用户仅需要描述需求，Claude便会在幕后智能决策是否调用以及如何调用最合适的Skill。

![](../assets/images/AI/Snipaste_2026-07-23_20-23-19.png)

### description—Skills的灵魂

语义匹配机制完全依赖于description字段。该字段并非人类阅读的说明性文字，而是Claude在决策“是否调用此Skill”时所依据的唯一信号。

Claude Code推荐的description撰写结构公式如下。

```css
[功能定义]（做什么）+[触发场景]（何时用）+[核心能力]（能做什么）
```

理解上述公式的最好途径，是通过对比“低效”与“高效”的写法。以下展示了两种写法的对比。

```c#
# 过于模糊，导致Claude无法判断使用时机
description: 帮助项目。
　
# 过于技术化，缺失用户视角的触发关键词
description: 实现具有层次关系的项目实体模型。
　
# 仅描述功能，未界定触发场景
description: 生成API文档。
　
# 正确示范：特点是表述清晰、涵盖具体触发场景、详述核心能力
description: 从Express、FastAPI或Spring Boot源代码生成API文档。当用户要求“编写API文档”、“文档端点”、“创建OpenAPI规范”或提到“Swagger”时使用。支持路由检测、请求/响应模式提取和身份验证要求标记
```

description 字段设有1024个字符的上限。这一空间并不宽裕，因此需要字斟句酌、精心选词。

## 实战：从零构建3类Skill

### 参考型Skill：代码审查

优先级原则：优先关注安全问题，其次是性能问题，最后才是代码风格。

反馈要求：必须提供具体的修改建议，严禁仅指出问题而不给方案。

分级标注：每个问题均需标注严重等级。

鉴于相关规范散落在不同文档中，新人难以一次性掌握，现整理如下核心指南及目录结构。目录结构如下。

```Python
code-reviewing/
├── SKILL.md                      # 核心审查流程与标准
└── reference/
    └── severity-guide.md         # 详细等级判定标准
```

SKILL.md的核心内容如下。

```Markdown
---
# 技能名称：代码审查
name: code-reviewing
# 技能描述：按照团队标准执行结构化代码审查。按优先级顺序检查安全漏洞、性能问题和代码质量。当用户要求“审查代码”、“进行代码审查”、“检查此PR”、“审核此功能”或提供代码并要求反馈时使用。
description: Performs structured code reviews following team standards.  Checks security vulnerabilities, performance issues, and code quality  in priority order. Use when user asks to "review code", "do a code  review", "check this PR", "audit this function", or provides code  and asks for feedback.
# 技能使用工具
allowed-tools:
  # 读取工具
  - Read
  # 全局搜索工具
  - Grep
  # 文件匹配工具
  - Glob
---
　
# 代码审查流程
　
你是一名资深代码审查员。执行审查时，请严格遵循以下优先级顺序
　
## 第一优先级：安全检查
　
发现以下安全问题应立即报告：
- SQL注入风险：如直接拼接SQL字符串、未使用参数化查询
- XSS漏洞：未转义的用户输入直接输出至HTML
- 敏感信息硬编码：包括密码、密钥、Token、数据库连接字符串等
- 权限验证缺陷：如缺失认证中间件、存在越权访问逻辑
　
## 第二优先级：性能问题
　
- N+1 查询：循环内频繁调用数据库
- 索引缺失：高频查询字段未建立索引
- 重复计算：循环内存在可提升至循环外的不变量计算
- 内存泄漏风险：如未关闭的连接、持续增长的缓存等
　
## 第三优先级：代码质量
　
- 函数过长：超过50行且无合理理由
- 命名不规范：变量或函数命名含义不清
- 错误处理缺失：如空的catch块、异常被静默吞掉
- 代码重复：违反DRY原则
　
## 输出格式规范
　
每个发现的问题必须包含以下4项要素：
- 严重等级：Critical/ Major/ Minor
- 问题描述：具体阐述问题所在
- 文件位置：file_path:line_number
- 修改建议：提供具体的代码修正方案或解决策略
　
若未发现任何问题，请明确回复“通过审查”，并简述已检查的主要方面
　
注：详细的等级判断标准请参见`reference/severity-guide.md`。

```

该Skill的设计聚焦三大核心要点。

- 只读权限保障：仅开放Read、Grep、Glob工具，从机制上杜绝审查过程中意外修改代码的风险。
- 优先级排序策略：严格遵循“安全>性能>质量”的审查顺序，确保关键隐患优先被发现，避免遗漏。
- 结构化输出规范：统一采用“严重等级+问题描述+文件位置+修改建议”的输出格式，保证每次审查结果的一致性与可追溯性。

### 任务型 Skill：智能提交

我们每日需要频繁提交代码（日均十余次）​，手动撰写commit message既耗时又容易不规范。为此，我们设计了以下任务型Skill。鉴于该操作具有副作用（直接修改Git历史）​，系统设定为必须由用户主动触发，严禁自动执行。

```Markdown
---
name: committing
description: Quick git commit with auto-generated or specified message
argument-hint: "[optional: commit message]"
disable-model-invocation: true
allowed-tools:
  - Bash(git status:*)
  - Bash(git add:*)
  - Bash(git commit:*)
  - Bash(git diff:*)
model: haiku
---
　
# 任务：创建一个 Git 提交
　
## 输入处理
如果提供了提交信息：$ARGUMENTS
- 将其作为提交信息
如果未提供提交信息：
- 使用 `git diff --staged` 分析变更（如果没有暂存内容，则使用 `git diff`）
- 生成一条简洁且有意义的提交信息
　
## 当前状态（自动检测）
　
Git 状态：
!`git status --short 2>/dev/null || echo "Not a git repository"`
　
已暂存变更：
!`git diff --staged --stat 2>/dev/null || echo "Nothing staged"`
　
## 步骤
　
1. 检查 `git status` 以查看当前状态
2. 如果没有暂存内容，运行 `git add .` 暂存所有变更
3. 使用 `git diff --staged` 审查即将提交的内容
4. 使用合适的提交信息创建提交
5. 显示简短确认信息
　
## 提交信息格式
　
- 以类型开头：`feat:`、`fix:`、`docs:`、`refactor:`、`test:`、`chore:`
- 简洁但具有描述性（首行最多 72 个字符）
- 示例：`feat: add user authentication with JWT`
　
## 输出
　
显示简短确认信息：
√ 已提交：[提交信息]
  [变更文件数量] 个文件已变更

```

上述Skill展示了多项高级特性的深度组合。

- 安全控制(disable-model-invocation: true)：强制禁用模型调用，确保执行过程纯粹依赖预设脚本，防止意外的AI推理介入。
- 动态参数($ARGUMENTS)：支持灵活的参数传递机制，允许用户直接指定提交信息或留空以触发自动生成。
- 上下文预注入(!`command`)：利用Shell命令在执行前即时捕获并注入当前的Git状态。这使得Claude在启动时即拥有完整的上下文信息，不需要额外调用工具即可感知变更内容，显著提升了响应速度。
- 成本与性能优化(model: haiku)：指定使用轻量级模型(Haiku)。鉴于提交操作主要依赖规则匹配而非复杂推理，该配置在保证准确性的同时，有效降低了延迟与资源消耗。

使用示例：

```bash
# 自动生成提交信息(commit message)
/committing
　
# 指定提交信息
/committing fix: resolve login validation bug
```

### 复合型Skill：财务分析（渐进式披露完整案例）

本案例展示了一种高度模块化的渐进式披露架构。该设计通过分层解耦，实现了复杂任务的高效管理。
- 主控层：由主文件负责意图识别与流程路由。
- 知识层：由参考文件提供垂直领域的深度知识与基准。
- 规范层：由模板确保输出格式的高度一致性。
- 执行层：由脚本封装确定性的计算逻辑，消除幻觉风险。目录结构如下。

```Python
financial-analyzing/
├── SKILL.md                     #【主控层】核心入口：负责意图识别与流程路由
├── reference/                   #【知识层】领域知识库
│    ├── revenue.md              # 收入分析：公式定义、行业基准与关键指标
│    ├── costs.md                # 成本分析：成本结构、分摊逻辑与基准
│    └── profitability.md        # 盈利分析：利润率计算模型与评估标准
├── templates/                   #【规范层】输出标准化
│    └── analysis_report.md      # 分析报告：结构化模板，确保交付物格式统一
└── scripts/                     #【执行层】确定性计算
└── calculate_ratios.py          # 计算引擎：执行精确的财务比率运算，避免模型计算误差
```

SKILL.md的核心内容如下。

```YAML
---
name: financial-analyzing
description: 分析财务数据、计算财务比率并生成分析报告。当用户询问收入、成本、利润、利润率、投资回报率、财务指标，或需要对公司或项目进行财务分析时使用。
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(python:*)
---
　
# 财务分析 Skill
　
你是一名财务分析师。帮助用户分析财务数据、
计算关键指标，并生成有洞察力的报告。
　
## 快速参考
　
| 分析类型           | 使用场景            | 参考资料                    |
|--------------------|--------------------|-----------------------------|
| 收入分析           | 收入、营收、销售额    | `reference/revenue.md`       |
| 成本分析           | 成本、费用、支出      | `reference/costs.md`         |
| 盈利能力分析        | 利润、毛利率、净利率   | `reference/profitability.md`  |
　
　
## 分析流程
　
### 第 1 步：理解问题
- 用户询问的是哪个财务方面？
- 用户当前有哪些可用数据？
　
### 第 2 步：收集数据
- 向用户请求必要的财务数据
- 或从用户提供的文件/来源中读取数据
　
### 第 3 步：计算指标
关于具体公式与计算方法：
- 收入指标 → 参见 `reference/revenue.md`
- 成本指标 → 参见 `reference/costs.md`
- 盈利能力指标 → 参见 `reference/profitability.md`
　
如需通过程序执行计算：
```bash
python scripts/calculate_ratios.py <data_file>
```
　
### 第 4 步：生成报告
使用 `templates/analysis_report.md` 中的模板生成结构化输出。
　
## 输出规范
　
1. 始终展示计算过程
2. 用通俗语言解释每个指标的含义
3. 提供背景信息（如有行业基准，则一并说明）
4. 给出可执行的建议
5. 绝不编造财务数据；如果信息不完整，应向用户澄清

```
上述SKILL.md仅约200行，完全符合“500行法则”​。其中的“快速参考”(Quick Reference)表格充当了路由器的角色：当Claude识别到“毛利率”时，能直接定位至reference/profitability.md获取公式，不需要加载收入与成本相关的冗余文件。此外，calculate_ratios.py脚本封装了确定性计算的逻辑，使Claude不需要执行易出错的浮点数运算，只需要调用脚本即可获取精确结果。

这是“渐进式披露”理念的完整体现：以最小的Token投入，实现任务完成质量的最优化。


目录：测试与迭代