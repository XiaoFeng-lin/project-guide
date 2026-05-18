PS D:\code_test\my-skills\project-guide> claude
╭─── Claude Code v2.1.143 ───────────────────────────────────────────────────────────────────────────────────────────╮
│                                          │ Tips for getting started                                                │
│               Welcome back!              │ Run /init to create a CLAUDE.md file with instructions for Claude       │
│                                          │ ─────────────────────────────────────────────────────────────────────── │
│                  ▐▛███▜▌                 │ What's new                                                              │
│                 ▝▜█████▛▘                │ Added plugin dependency enforcement: `claude plugin disable` now refus… │
│                   ▘▘ ▝▝                  │ Added projected context cost (per-turn and per-invocation token estima… │
│                                          │ Added `worktree.bgIsolation: "none"` setting to let background session… │
│       kimi-2.6 · API Usage Billing       │ /release-notes for more                                                 │
│   D:\code_test\my-skills\project-guide   │                                                                         │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯

❯ 我们在开发一个名为 project-guide 的 Skill。

    ## 背景

    这是一个"项目分层导读"Skill，帮助人类读者快速上手并掌握新项目。与现有的
    code-documentation-doc-generate（纯技术文档生成）不同，本 Skill 的核心价值是"认知框架构建 + 阅读路径指引"。

    ## 关键决策（已确定，不可更改）

    1. **纯 SKILL.md 方案**：整个项目只有一个 SKILL.md 文件 + README.md，不依赖任何 Python/Node 代码。Claude
    通过深度阅读源码后直接生成高质量内容。
    2. **产物质量优先**：接受分析时间较长（5-10分钟），追求真正"读懂代码"后的文档，而非模板填充。
    3. **输出结构**：`docs/project-guide/` 目录下：
       - `项目导读.md`（索引文件，含时间戳和阅读指引）
       - `01-概览/`（项目速览.md + 语法快速入门.md + 图表）
       - `02-核心/`（架构与流程.md + 项目规范.md + 图表）
       - `03-深入/`（业务逻辑详解.md + 调试指南.md + 项目治理.md + 依赖分析.md + 图表）
    4. **图表**：只生成 `.mmd`（Mermaid 源码），不渲染 SVG。
    5. **路径选项**：默认放在项目根目录 `docs/project-guide/`，支持用户自定义基础路径（在其后拼接
    `docs/project-guide/`），执行结束后告知用户文件位置。
    6. **目录数量**：一级目录全部展示，二级展示关键的，三级及以下只展示核心入口文件，不设硬性上限。
    7. **触发方式**：Slash 命令 `/project-guide` + 自然语言触发（带确认对话框）+
  排除场景（单文件/单函数解释不触发）。
    8. **Skill 名称**：`project-guide`

    ## 当前状态

    - ✅ 设计文档已完成：`docs/superpowers/specs/project-guide-skill-design-2026-05-15.md`
    - ✅ 计划书已完成：`docs/superpowers/plans/2026-05-15-project-guide.md`
    - ⏳ **计划书待修改**：用户（我）对计划书还有需要修改的地方，修改完成后才开始正式编写 SKILL.md
    - ❌ SKILL.md 尚未编写
    - ❌ README.md 尚未编写

    ## 下一步

    1. 请先读取 `docs/superpowers/plans/2026-05-15-project-guide.md` 了解当前计划内容
    2. 询问用户（我）计划书需要修改哪些地方
    3. 根据用户意见修改计划书
    4. 用户确认计划书无误后，开始按任务执行编写 SKILL.md

    ## 注意事项

    - 设计文档和计划书是本项目的元文档，保存在 `docs/superpowers/` 下
    - 最终交付物 `SKILL.md` 和 `README.md` 放在项目根目录的 project-guide
  下，D:\code_test\my-skills\project-guide\project-guide 目录下只放和 skill 项目相关的东西，而
  D:\code_test\my-skills\project-guide 目录是项目级的，像设计文档、计划书等都可以放在此目录下
    - 执行过程中如需引用设计文档，路径为 `docs/superpowers/specs/project-guide-skill-design-2026-05-15.md`

  Read 1 file (ctrl+o to expand)

● 我已经读取了计划书，内容涵盖了从 SKILL.md 框架、触发条件、三阶段文档生成指令到约束边界和 README 的 9 个任务。

  计划书概要：
  - 任务 1：SKILL.md 头部元信息 + 触发方式（斜杠命令 / 自然语言 / 排除场景）
  - 任务 2：路径选择与初始化（默认 docs/project-guide/，支持自定义）
  - 任务 3：01-概览（项目速览、语法快速入门、图表）
  - 任务 4：02-核心（架构与流程、项目规范、图表）
  - 任务 5：03-深入（业务逻辑、调试指南、项目治理、依赖分析、图表）
  - 任务 6：索引生成与收尾（项目导读.md + 完成通知）
  - 任务 7：约束与边界（项目规模适配、语言支持、质量控制）
  - 任务 8：端到端测试
  - 任务 9：README.md

  请问你希望对这份计划书做哪些修改？ 可以直接指出具体任务/步骤的问题，或者描述你想要调整的方向。

✻ Churned for 19s

❯ 1、每个任务最后都有个 提交 git 的操作，没必要，这个工程也不是很大，等开发完之后，一次性提交就好了；2、计划书文件的
  名称我觉得不好，而且时间信息应该放在后面，像设计文档的名称就挺好，最起码看这个名字就能知道这个文档是干什么的，你有
  什么好的建议；3、生成这份计划文档的时候，上下文已经很大了，并且前面生成的两版质量很不好，这版是我反复和 claude
  对话修改出来了版本了。现在这个新会话上下文还很干净，所以你重新评审判断下这个计划文档，看看有哪些需要优化改进的点，
  等计划书确定好，我们就可以正式开始创造 skill 了

● 收到，三个需求都记下了。关于计划书重命名，建议采用与设计文档一致的命名风格：

  - 建议名称：project-guide-skill-plan-2026-05-16.md
  - （或更长些：project-guide-skill-implementation-plan-2026-05-16.md）

  你对文件名有什么偏好吗？

  ---
  下面是我在干净上下文下重新评审后发现的需要优化的问题，按重要性排列：

  1. 引用格式不一致（需要修改）
  任务4的 架构与流程.md 中要求"引用 diagrams/组件交互图.svg"，任务5的 业务逻辑详解.md 中要求"引用
  diagrams/核心业务流程图.svg"。但关键决策明确"只生成 .mmd，不渲染 SVG"。SKILL.md 中应统一为引用 .mmd 文件。

  2. "读取N个文件"的选择标准太模糊
  任务3要求"读取 10-20 个该语言的代表性源文件"，任务4要求"读取关键源码文件（最多 30
  个核心文件）"，任务5要求"读取核心业务代码（最多 20 个文件）"。但怎么选没有说明：
  - 是按文件大小？目录分布？调用关系？还是随机？
  - 建议补充筛选逻辑，例如：优先读取入口文件 → 被引用次数多的模块 → 各子目录至少一个代表文件。

  3. Monorepo 处理只有策略、没有执行指令
  任务7提到"为每个子包分别生成导读，根目录生成聚合索引"，但 SKILL.md 中如何识别这是一个 Monorepo？是检测 lerna.json /
  pnpm-workspace.yaml / 多个 package.json？检测到后如何循环执行？这个逻辑需要在计划书中展开。

  4. 架构分层假设过于 Web 应用导向
  任务3 项目速览.md 要求分析"系统分层（表示层/业务层/数据层等）"。如果是 CLI 工具、游戏引擎、算法库、嵌入式项目，这种
  分层模型并不适用。建议改为"根据项目类型推断合适的分层模型"，或提供多种分层模板（Web/CLI/库/其他）。

  5. 质量控制"自检"没有嵌入执行流程
  任务7提到"生成每个文件前，自检以下问题"，但在任务 3/4/5/6 的实际执行步骤中，没有明确在哪个环节执行自检。建议在
  SKILL.md 的每个阶段末尾加入一个明确的自检/确认步骤。

  6. 缺少错误处理和降级策略
  如果项目中没有 README.md、没有测试文件、没有 CI 配置、或 Glob 扫描不到预期的文件结构，SKILL.md
  应该如何优雅降级？（例如：跳过缺失章节，还是标注"未检测到"？）目前计划书假设的是"理想项目结构"。

  7. 多语言项目的语法速查冲突
  任务3的"语法快速入门"是单文件，但现代项目经常是前后端多语言（如 React +
  Go）。如果同时检测到两种主语言，是生成两个速查文件，还是只选占比最高的一个？需要明确策略。

  8. 触发方式的 Skill 规范兼容性问题
  任务2中的"弹出确认对话框"描述很清晰，但 Claude Code 的 Skill 系统对自然语言触发和确认对话框是否有特定的 YAML/JSON
  格式要求？计划书中目前只给了 Markdown 描述，需要确认转换成 SKILL.md 时的格式是否正确。

  9. 目录地图的"关键"和"核心"缺乏判断标准
  任务3说"二级目录列出关键的，三级及以下只展示核心入口文件"。在 SKILL.md 中，Claude
  如何判断哪些是"关键"的？建议给出信号：包含 main、index、app、core、utils 等关键词，或文件大小超过一定阈值。

  10. 任务 8 端到端测试的范围过大
  任务8要求"手动执行 SKILL.md 中的流程"来测试，但 SKILL.md 设计目标就是"分析时间长（5-10分钟）"。计划书中是否需要一个
  轻量级的自测项目（比如本仓库自身）作为测试靶子？否则测试迭代成本很高。

  ---
  以上就是我重新评审后的发现。你觉得哪些问题需要纳入修改，哪些可以先跳过？

✻ Brewed for 1m 20s

❯ 那要不你重新根据
  ‪D:\code_test\my-skills\project-guide\docs\superpowers\specs\project-guide-skill-design-2026-05-15.md
  生成一份新的计划书我看看呢？名称就按你提供的 project-guide-skill-plan-2026-05-16.md 吧

● 先读取设计文档，然后基于它和你提出的修改意见，重新生成一份改进的计划书。

  Reading 1 file… (ctrl+o to expand)
  ⎿  docs\superpowers\specs\project-guide-skill-design-2026-05-15.md

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 Create file
 docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
    1 # project-guide Skill 实现计划（纯 SKILL.md 方案）
    2
    3 > **针对执行者**：本计划按任务递进编写 SKILL.md 和 README.md。所有任务完成后一次性提交。
    4
    5 **目标**：构建一个纯 SKILL.md 的 Claude Code Skill，名为 `project-guide`。不依赖任何外部 Python/Node 代码，完
      全通过 Claude 的代码理解与生成能力，为代码库生成分层上手指南。
    6
    7 **架构**：交付物为 `SKILL.md`（Skill 定义 + 完整执行指令）和 `README.md`（安装使用说明）。
    8
    9 **技术栈**：无。纯 Prompt Engineering。
   10
   11 ---
   12
   13 ## 交付物清单
   14
   15 ```
   16 project-guide/
   17 ├── SKILL.md          # 唯一执行交付物
   18 └── README.md         # 安装和使用说明
   19 ```
   20
   21 ---
   22
   23 ## 任务 1：SKILL.md 框架与元信息
   24
   25 **涉及文件**：创建 `SKILL.md`
   26
   27 ### 步骤 1：编写 SKILL.md 头部元信息
   28
   29 按照 Claude Code Skill 规范编写 YAML frontmatter 和简介：
   30
   31 ```markdown
   32 ---
   33 name: project-guide
   34 description: 为任意代码库生成分层上手指南（01-概览/02-核心/03-深入/），包含架构图、语言速查和阅读路径。通过 C
      laude 深度理解代码后生成高质量人类可读文档，分析时间约 3-10 分钟。
   35 version: 1.0.0
   36 ---
   37
   38 # project-guide
   39
   40 帮助人类读者快速上手并掌握新项目的分层导读 Skill。
   41
   42 ## 设计原则
   43
   44 1. **深度理解优先**：不依赖模板填充，而是真正阅读源码后生成内容
   45 2. **分层递进**：01-概览（5分钟）→ 02-核心（30分钟）→ 03-深入（完整掌握）
   46 3. **人类可读**：输出是故事型/导读型，而非查阅型手册
   47 4. **按需生成**：根据项目实际内容决定深度，小型项目自动精简
   48 5. **图表即源码**：只生成 `.mmd`（Mermaid 源码），不渲染 SVG，可在 GitHub/GitLab/Notion/Typora 直接查看
   49 ```
   50
   51 ### 步骤 2：编写触发条件部分
   52
   53 ```markdown
   54 ## 触发方式
   55
   56 ### 斜杠命令
   57 - `/project-guide`
   58
   59 ### 自然语言触发
   60 当用户表达以下意图时，弹出确认对话框：
   61 - "帮我了解这个项目"
   62 - "分析一下这个项目"
   63 - "这个项目是做什么的"
   64 - "怎么上手这个项目"
   65
   66 确认对话框：
   67 > "是否运行 project-guide 生成完整的项目上手指南？这将深度分析代码库并生成分层文档（约需 3-10 分钟）。"
   68 > [确认] [取消]
   69
   70 ### 排除场景（绝不触发）
   71 - 解释单个文件、一段代码、一个函数
   72 - 修改某个具体实现
   73 - 生成单元测试、修复 Bug
   74 - 比较两个代码片段
   75
   76 **判定标准**：用户意图粒度为"代码片段/文件级"而非"项目级"。
   77 ```
   78
   79 ---
   80
   81 ## 任务 2：执行流程 — 阶段 0 路径选择 + 阶段 1 生成 01-概览
   82
   83 **涉及文件**：追加到 `SKILL.md`
   84
   85 ### 步骤 1：阶段 0 — 路径选择与初始化
   86
   87 ```markdown
   88 ## 执行流程
   89
   90 ### 阶段 0：路径选择与初始化
   91
   92 1. **检测 Monorepo 结构**：
   93    - 扫描是否存在 `lerna.json`、`pnpm-workspace.yaml`、`rush.json`、多个 `package.json`（不同子目录下）
   94    - 若检测到 Monorepo，询问用户："检测到本项目可能是 Monorepo，是否要为每个子包分别生成导读？"
   95    - 若选"否"，按单个项目处理；若选"是"，对每个子包递归执行本流程，最后在根目录生成聚合索引
   96
   97 2. **询问输出位置**：
   98    - "生成位置？A. 默认（项目根目录 `docs/project-guide/`）B. 自定义路径"
   99    - 若选 B，请用户输入基础路径，最终路径为 `基础路径/docs/project-guide/`
  100    - 若检测到项目已有 `docs/` 目录，复用该目录（避免 `docs/docs/` 嵌套）
  101
  102 3. **创建目录结构**：
  103    ```
  104    docs/project-guide/
  105    ├── 项目导读.md
  106    ├── 01-概览/
  107    │   └── diagrams/
  108    ├── 02-核心/
  109    │   └── diagrams/
  110    └── 03-深入/
  111        └── diagrams/
  112    ```
  113
  114 4. **记录生成时间**：所有生成文件顶部标注 `生成时间：YYYY-MM-DD HH:MM`
  115 ```
  116
  117 ### 步骤 2：阶段 1 — 生成 01-概览/
  118
  119 ```markdown
  120 ### 阶段 1：生成 01-概览/
  121
  122 **目标**：5 分钟速览，建立全局认知。
  123
  124 #### 1.1 项目速览.md
  125
  126 **文件扫描指令**：
  127 使用 Glob 扫描以下文件（如存在则读取，不存在则跳过并标注"未检测到"）：
  128 - `README.md`、`readme.md`、`README.rst`
  129 - `package.json`、`Cargo.toml`、`go.mod`、`pyproject.toml`、`requirements.txt`、`pom.xml`、`build.gradle`
  130 - `Dockerfile`、`docker-compose.yml`、`docker-compose.yaml`
  131 - `Makefile`、`makefile`、`Taskfile.yml`
  132 - 主入口文件（如 `main.py`、`index.js`、`main.go`、`App.java`、`src/main.rs`）
  133
  134 **目录扫描指令**：
  135 使用 Glob 扫描项目根目录下所有一级目录和文件。生成目录地图时：
  136 - **一级目录全部列出**，每行附一句话说明
  137 - **二级目录**列出包含以下信号的目录：`src/`、`lib/`、`cmd/`、`internal/`、`pkg/`、`app/`、`config/`、`test/`
      、`docs/`、`scripts/`、包含 `main`/`index`/`app` 的文件
  138 - **三级及以下**只展示包含核心入口文件（`main.*`、`index.*`、`app.*`、`server.*`）或 `README.md` 的路径
  139 - 格式：`目录名/` — 一句话说明
  140
  141 **生成内容结构**：
  142
  143 **# 项目简介**
  144 - 一句话描述项目是什么
  145 - 解决什么核心问题
  146 - 目标用户
  147 - 项目成熟度与维护状态（从最近提交时间和 issue 活动推断）
  148
  149 **# 技术栈**
  150 - 编程语言及版本（从配置文件中提取）
  151 - 主要框架/库
  152 - 数据库
  153 - 中间件
  154 - 部署工具/平台
  155
  156 **# 目录地图**
  157 （按上述目录扫描结果生成）
  158
  159 **# 快速启动**
  160 - 从 `git clone` 到跑起来的完整命令
  161 - 从 `README.md` 或配置文件中提取实际命令
  162 - 若未检测到启动命令，标注"未在 README 或配置文件中找到启动说明，建议补充"
  163
  164 **# 架构概览**
  165 - **按项目类型推断分层模型**：
  166   - Web/API 项目：表示层/业务层/数据层
  167   - CLI 工具：命令解析层/核心逻辑层/输出层
  168   - 算法库/包：公共接口层/核心算法层/工具层
  169   - 游戏/图形项目：渲染层/逻辑层/资源层
  170   - 无法归类时：按代码实际模块划分描述
  171 - 每个核心模块的一句话职责
  172 - 模块间依赖方向
  173
  174 #### 1.2 语法快速入门.md
  175
  176 **生成条件**：仅当检测到项目主语言时生成。多语言项目（如前后端分离）为每种主语言分别生成独立小节。
  177
  178 **主语言检测**：
  179 1. 统计项目根目录及常见源码目录（`src/`、`lib/`、`cmd/`、`pkg/`、`internal/`）下所有源代码文件的扩展名
  180 2. 按文件数量排序，取占比最高的语言作为主语言
  181 3. 若第二语言占比 > 20%，也为其生成速查小节
  182
  183 **文件选择标准**（选择 10-20 个代表性源文件）：
  184 1. 优先选择主入口文件（`main.*`、`index.*`、`app.*`）
  185 2. 优先选择被其他文件 import/require 次数多的模块（通过 Grep 搜索 `from 'xxx'`、`import xxx`、`require(xxx)`
      推断）
  186 3. 每个子目录至少选一个文件，确保覆盖不同模块
  187 4. 排除 `node_modules/`、`vendor/`、`dist/`、`build/` 等依赖目录
  188 5. 若文件总数不足 10 个，全部读取
  189
  190 **语法识别与分级**：
  191 1. 读取选中的源文件，识别实际出现的语法结构
  192 2. 按出现频率和重要性分级：
  193    - ★★★ 必须掌握：出现频率高，读懂大部分代码的基础（变量、函数、类、条件、循环）
  194    - ★★☆ 理解即可：项目中出现但属特定场景（装饰器、泛型、异步语法）
  195    - ★☆☆ 知道存在：偶尔出现，知道即可（元类、反射、宏）
  196 3. **排除项目中未使用的语法特性**
  197
  198 **每个语法条目的格式**：
  199 ```markdown
  200 ### 语法名称
  201
  202 **掌握优先级**：★★★ 必须掌握 / ★★☆ 理解即可 / ★☆☆ 知道存在
  203
  204 **基础示例**：
  205 ```语言
  206 // 不超过 5 行的极简示例
  207 ```
  208
  209 **在项目中的典型用法**：
  210 ```语言
  211 // 从本项目源码中提取的实际用法
  212 ```
  213
  214 **简要说明**：一句话解释
  215 ```
  216
  217 **暂不支持语言的处理**：若项目主语言不在优先支持列表（Python、JavaScript/TypeScript、Java/Kotlin、Go、C/C++、
      Rust、Ruby、PHP），生成文件并标注"暂不支持该语言的语法速查，建议参考官方文档"，但仍生成项目速览和架构分析。
  218
  219 #### 1.3 图表（01-概览/diagrams/）
  220
  221 生成以下 `.mmd` 文件：
  222
  223 - `系统架构图.mmd`：系统边界、外部依赖、核心层
  224 - `技术栈关系图.mmd`：各技术组件如何连接
  225
  226 **图表说明**：所有图表以 `.mmd`（Mermaid 源码）格式生成，可在 GitHub/GitLab/Notion/Typora 等支持 Mermaid 的平
      台上直接查看。如需离线查看 SVG，请安装 `@mermaid-js/mermaid-cli` 后手动渲染。
  227
  228 #### 1.4 阶段 1 自检
  229
  230 生成 01-概览/ 下所有文件后，自检：
  231 - [ ] 内容是否基于实际读取的文件，而非模板套话？
  232 - [ ] 目录地图是否覆盖了一级目录？二级关键目录是否准确？
  233 - [ ] 语法速查中的示例是否确实提取自本项目源码？
  234 - [ ] 若某部分信息不确定，是否标注了"（待确认）"而非编造？
  235 ```
  236
  237 ---
  238
  239 ## 任务 3：执行流程 — 阶段 2 生成 02-核心
  240
  241 **涉及文件**：追加到 `SKILL.md`
  242
  243 ### 步骤 1：阶段 2 — 生成 02-核心/
  244
  245 ```markdown
  246 ### 阶段 2：生成 02-核心/
  247
  248 **目标**：理解项目核心运转方式。
  249
  250 #### 2.1 架构与流程.md
  251
  252 **核心文件选择标准**（最多 30 个文件）：
  253 1. 主入口文件（必读取）
  254 2. 路由配置文件（Web 框架的路由定义）
  255 3. 核心业务模块（从目录名和文件名推断：`service/`、`handler/`、`controller/`、`domain/`、`biz/`、`core/`）
  256 4. 数据层/ORM 配置（`models/`、`entity/`、`schema/`、`repository/`、`dao/`）
  257 5. 中间件/插件配置
  258 6. 每个核心模块选 1-3 个最具代表性的文件
  259 7. 排除测试文件、Mock 文件、自动生成的代码
  260
  261 **生成内容**：
  262
  263 **# 架构详解**
  264 - 模块划分理由（基于代码结构推断：为什么这样分）
  265 - 各模块详细职责、边界、对外接口
  266 - 模块间调用关系（谁依赖谁）
  267 - 引用 `diagrams/组件交互图.mmd`
  268 - **注意**：若推断理由不确定，标注"基于代码结构的合理推断"
  269
  270 **# 入口索引**
  271 - 主程序入口文件路径
  272 - HTTP 路由入口（关键端点）
  273 - CLI 命令入口
  274 - 定时任务/后台任务入口
  275 - 事件监听入口
  276 - 若某类入口未检测到，标注"未检测到 XX 入口"
  277
  278 **# 数据流**
  279 - 请求从发起到响应的全链路
  280 - 数据持久化流程
  281 - 异步消息流（如有）
  282 - 引用 `diagrams/数据流架构图.mmd`
  283
  284 **# 模块指南**
  285 - 每个核心模块的关键文件清单
  286 - 与相邻模块的调用关系
  287 - 修改时的注意事项
  288
  289 #### 2.2 项目规范.md
  290
  291 **信号扫描**：
  292 - `.editorconfig`、`.prettierrc`、`.prettierrc.json`、`eslint.config.js`、`.eslintrc`、`.pylintrc`、`pyprojec
      t.toml`（tool 部分）
  293 - `CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`
  294 - 最近的 10 条 git commit message（`git log --oneline -10`）
  295 - CI/CD 配置文件（`.github/workflows/`、`.gitlab-ci.yml`、`Jenkinsfile`）中的检查项
  296 - 若以上信号均未检测到，标注"未检测到明确的规范配置文件，以下规范基于代码风格推断"
  297
  298 **生成内容**：
  299 - 代码风格
  300 - 提交信息格式
  301 - 目录组织原则
  302 - 代码审查要求
  303
  304 #### 2.3 图表（02-核心/diagrams/）
  305
  306 **通用图表**（所有项目必生成）：
  307 - `数据流架构图.mmd`
  308 - `组件交互图.mmd`
  309 - `启动流程图.mmd`
  310
  311 **条件图表**（按项目类型自动识别）：
  312
  313 | 图表 | 触发条件 | 检测方法 |
  314 |------|---------|---------|
  315 | `请求生命周期图.mmd` | Web 框架项目 | `package.json` 中有 Express/Fastify/Nest/Django/Flask/FastAPI，或 Go
      中有 HTTP 路由注册，或存在 `routes/`、`routers/` 目录 |
  316 | `状态管理流程图.mmd` | 前端项目 | React/Vue/Angular/Svelte 依赖占比 > 30%，或存在 `store/`、`redux/`、`vuex
      /`、`pinia/` 目录 |
  317 | `网络通信架构图.mmd` | 分布式项目 | 存在 `docker-compose.yml`、K8s 配置（`k8s/`、`helm/`）、多服务目录、gRP
      C proto 文件 |
  318
  319 #### 2.4 阶段 2 自检
  320
  321 - [ ] 架构详解是否基于实际代码结构，而非通用模板？
  322 - [ ] 入口索引是否完整？未检测到的类型是否已标注？
  323 - [ ] 数据流描述是否与代码中的实际调用链一致？
  324 - [ ] 图表是否准确反映了代码中的模块关系？
  325 ```
  326
  327 ---
  328
  329 ## 任务 4：执行流程 — 阶段 3 生成 03-深入
  330
  331 **涉及文件**：追加到 `SKILL.md`
  332
  333 ### 步骤 1：阶段 3 — 生成 03-深入/
  334
  335 ```markdown
  336 ### 阶段 3：生成 03-深入/
  337
  338 **目标**：完整掌握项目。
  339
  340 #### 3.1 业务逻辑详解.md
  341
  342 **核心业务文件选择**（最多 20 个文件）：
  343 1. 领域模型/实体定义文件
  344 2. 核心业务函数（从文件名推断：`service.*`、`usecase.*`、`domain.*`、`business.*`、`workflow.*`）
  345 3. 状态转换逻辑（包含 `status`、`state`、`transition`、`machine` 的文件）
  346 4. 业务规则配置文件
  347
  348 **生成内容**：
  349 - 核心业务流程（步骤化描述）
  350 - 领域模型（核心实体及关系）
  351 - 状态机（如有复杂状态流转）
  352 - 边界条件和异常场景
  353 - 引用 `diagrams/核心业务流程图.mmd`
  354
  355 #### 3.2 调试指南.md
  356
  357 **信号扫描**：
  358 - 日志配置文件：`logging.conf`、`log4j2.xml`、`logback.xml`、`winston` 配置、`zap` 配置等
  359 - 错误处理代码：全局 error handler、`try/catch`、`except`、`recover` 模式
  360 - `docker-compose.yml` 中的服务配置和日志挂载
  361 - 测试文件中的常见错误用例（搜索 `test_error`、`test_invalid`、`test_fail`）
  362 - 若未检测到相关配置，基于语言惯例提供通用调试建议
  363
  364 **生成内容**：
  365 - 日志位置和格式
  366 - 常用调试命令（根据语言提供）
  367 - 本地开发环境调试配置
  368 - Top 5-10 常见错误及排查步骤
  369 - 性能问题排查指引
  370
  371 #### 3.3 项目治理.md
  372
  373 **信号扫描**：
  374 - `CHANGELOG.md`、`ROADMAP.md`、`HISTORY.md`
  375 - 代码中的 `TODO`、`FIXME`、`HACK`、`XXX` 注释（使用 Grep 搜索，最多列出前 20 个）
  376 - `SECURITY.md`、`LICENSE`
  377 - 测试覆盖率报告（`coverage/`、`*.coverage`、CI 中的覆盖率检查）
  378
  379 **生成内容**：
  380
  381 **# 设计决策与权衡**
  382 - 关键架构选型及理由（从代码和配置中推断）
  383 - 已知的技术债务
  384 - **注意**：推断不确定时标注"（基于代码结构的推断）"
  385
  386 **# 测试策略**
  387 - 测试分层（单元/集成/E2E）
  388 - 如何写/跑/调试测试
  389 - 覆盖率要求（从 CI 配置或测试文件中推断）
  390
  391 **# 已知问题**
  392 - TODO/FIXME 汇总（列出前 20 个，含文件路径和行号）
  393 - 性能瓶颈和优化方向
  394 - 安全注意事项
  395 - 升级风险
  396
  397 #### 3.4 依赖分析.md
  398
  399 **读取依赖配置文件**：
  400 - `package.json` 的 dependencies/devDependencies
  401 - `requirements.txt`、`poetry.lock`、`Pipfile`
  402 - `Cargo.toml`、`go.mod`、`go.sum`
  403 - `pom.xml`、`build.gradle`
  404
  405 **生成内容**：
  406 - 核心第三方库清单（按重要性排序：被引用次数多、版本锁定严格、属于核心框架的优先）
  407 - 每个库的用途说明（基于库名和项目中使用方式推断）
  408 - 版本锁定原因
  409 - 弃用风险（检查版本是否过旧，是否标记 deprecated）
  410
  411 #### 3.5 图表（03-深入/diagrams/）
  412
  413 **通用图表**：
  414 - `核心业务流程图.mmd`
  415 - `构建部署流程图.mmd`（从 CI/CD 配置中推断流程）
  416 - `错误处理流程图.mmd`
  417
  418 **条件图表**：
  419
  420 | 图表 | 触发条件 | 检测方法 |
  421 |------|---------|---------|
  422 | `认证授权流程图.mmd` | 有 auth 逻辑 | 源码中出现 passport/jwt/oauth/auth/casbin/spring-security 等关键词或
      依赖 |
  423 | `数据同步流程图.mmd` | 有同步逻辑 | 源码中出现 sync/replica/offline/websocket/实时 等关键词 |
  424 | `关键算法流程图.mmd` | 有复杂算法 | 存在复杂循环/递归/图操作/状态机实现，或注释中出现 algorithm/sort/traver
      se/state machine |
  425
  426 #### 3.6 阶段 3 自检
  427
  428 - [ ] 业务逻辑描述是否与代码中的实际实现一致？
  429 - [ ] TODO/FIXME 是否确实从代码中提取（含文件路径和行号）？
  430 - [ ] 依赖分析的用途说明是否基于项目中的实际使用方式？
  431 - [ ] 若某部分信息不足，是否标注了"未检测到"而非编造？
  432 ```
  433
  434 ---
  435
  436 ## 任务 5：执行流程 — 阶段 4/5 索引与收尾 + 约束边界
  437
  438 **涉及文件**：追加到 `SKILL.md`
  439
  440 ### 步骤 1：阶段 4 — 生成项目导读.md
  441
  442 ```markdown
  443 ### 阶段 4：生成 项目导读.md
  444
  445 在 `docs/project-guide/` 下生成 `项目导读.md`，必须包含：
  446
  447 1. **生成时间戳**：顶部标注 `生成时间：YYYY-MM-DD HH:MM`
  448 2. **目的说明**：1-2 段，说明本文档是什么、由谁生成、面向谁
  449 3. **三个层级的阅读建议**：
  450    - 时间紧张 → `01-概览/`（5分钟）
  451    - 准备开发 → `01-概览/` + `02-核心/`（30分钟）
  452    - 重构/审计 → 全部阅读
  453 4. **资料地图**：生成的文档目录树状结构（不是项目源码目录）
  454 5. **按需求阅读指引表**：
  455
  456 | 你的情况 | 建议阅读路径 |
  457 |----------|-------------|
  458 | 刚加入团队，想快速知道这项目是干什么的 | `01-概览/项目速览.md` → `系统架构图.mmd` → `技术栈关系图.mmd` |
  459 | 准备接手一个需求，需要改代码 | `01-概览/` → `02-核心/架构与流程.md` → `项目规范.md` |
  460 | 从来没学过这门语言 | `01-概览/语法快速入门.md` → 找 ★★★ 标记的语法重点看 |
  461 | 线上出了 bug，需要排查 | `02-核心/架构与流程.md` → `03-深入/调试指南.md` |
  462 | 做技术评审或代码审计 | `03-深入/项目治理.md` → `依赖分析.md` |
  463 | 准备给项目写文档或做分享 | 全部阅读，重点看 `diagrams/` 下的图 |
  464 ```
  465
  466 ### 步骤 2：阶段 5 — 完成通知
  467
  468 ```markdown
  469 ### 阶段 5：完成通知
  470
  471 告知用户：
  472 > "项目导读已生成，完整文件位于：`[实际绝对路径]`"
  473 > "建议从 `项目导读.md` 开始阅读，根据你的需求选择阅读路径。"
  474 >
  475 > "所有图表以 `.mmd`（Mermaid 源码）格式生成，可在 GitHub/GitLab/Notion/Typora 等支持 Mermaid 的平台上直接查
      看。如需离线查看 SVG，请安装 `@mermaid-js/mermaid-cli` 后手动渲染。"
  476 >
  477 > "注：本文档为一次性分析结果，不会自动随代码变更而更新。如代码发生较大变化，建议重新运行 `/project-guide`。"
  478 ```
  479
  480 ### 步骤 3：约束与边界
  481
  482 ```markdown
  483 ## 约束与边界
  484
  485 ### 项目规模适配
  486
  487 | 规模 | 处理方式 |
  488 |------|---------|
  489 | 小型项目（< 10 个核心文件） | 仍生成全部分层，但内容精简，合并冗余章节，不生成过多图表 |
  490 | 中型项目（10-100 个核心文件） | 标准生成流程 |
  491 | 大型项目（> 100 个核心文件） | 每个阶段最多读取 30 个核心文件（按"文件选择标准"筛选代表性文件）；`03-深入/`
       可只生成最核心的部分；若分析超时，优先保证 `01-概览/` 和 `02-核心/` 的完整性 |
  492 | 单体仓库（Monorepo） | 为每个子包分别生成导读，根目录生成聚合索引 |
  493
  494 ### 语言支持
  495
  496 优先支持语法速查的语言：Python、JavaScript/TypeScript、Java/Kotlin、Go、C/C++、Rust、Ruby、PHP。
  497
  498 其他语言：仍生成项目速览、架构分析、图表，但语法快速入门文件标注"暂不支持该语言的语法速查，建议参考官方文档"
      。
  499
  500 ### 错误降级策略
  501
  502 执行过程中若遇到以下情况，优雅处理而非中断：
  503 - 预期文件不存在 → 跳过该部分，在生成的文档中标注"未检测到 XXX"
  504 - 项目结构非常规 → 基于实际结构推断，不确定时标注"（基于代码结构的推断）"
  505 - 读取文件失败 → 记录失败原因，继续分析其他文件
  506 - 某阶段超时 → 生成已分析部分的内容，标注"分析超时，以下内容可能不完整"
  507
  508 ### 质量控制
  509
  510 生成每个文件前，自检以下问题：
  511 - 内容是否基于实际代码，而非模板套话？
  512 - 是否有明显的错误或猜测？
  513 - 文件结构是否符合设计文档规范？
  514 - 若对某部分不确定，标注"（待确认）"或"未检测到"而非编造。
  515 ```
  516
  517 ---
  518
  519 ## 任务 6：README.md
  520
  521 **涉及文件**：创建 `README.md`
  522
  523 ### 步骤 1：编写 README.md
  524
  525 ```markdown
  526 # project-guide
  527
  528 帮助人类读者快速上手新项目的分层导读 Skill。
  529
  530 ## 特点
  531
  532 - **深度理解代码**：Claude 真正阅读源码后生成内容，非模板填充
  533 - **三层递进**：01-概览（5分钟）→ 02-核心（30分钟）→ 03-深入（完整掌握）
  534 - **零依赖**：纯 SKILL.md，无需安装 Python/Node
  535 - **语言速查**：根据项目实际使用的语法生成，非全量教程
  536 - **图表即源码**：生成 `.mmd` Mermaid 源码，在 GitHub/GitLab/Notion/Typora 直接渲染
  537
  538 ## 安装
  539
  540 ```bash
  541 # 作为 Claude Code Skill 安装
  542 npx skills add your-name/project-guide
  543 ```
  544
  545 或在 Claude Code 中：
  546 ```
  547 /plugins add your-name/project-guide
  548 ```
  549
  550 ## 使用
  551
  552 在任意项目目录下运行：
  553
  554 ```
  555 /project-guide
  556 ```
  557
  558 或说出：
  559
  560 ```
  561 帮我了解这个项目
  562 ```
  563
  564 ## 输出结构
  565
  566 ```
  567 docs/project-guide/
  568 ├── 项目导读.md          ← 总入口，含阅读指引
  569 ├── 01-概览/             ← 5分钟速览
  570 │   ├── 项目速览.md
  571 │   ├── 语法快速入门.md
  572 │   └── diagrams/
  573 │       ├── 系统架构图.mmd
  574 │       └── 技术栈关系图.mmd
  575 ├── 02-核心/             ← 30分钟核心
  576 │   ├── 架构与流程.md
  577 │   ├── 项目规范.md
  578 │   └── diagrams/
  579 │       ├── 数据流架构图.mmd
  580 │       ├── 组件交互图.mmd
  581 │       └── 启动流程图.mmd
  582 └── 03-深入/             ← 完整掌握
  583     ├── 业务逻辑详解.md
  584     ├── 调试指南.md
  585     ├── 项目治理.md
  586     ├── 依赖分析.md
  587     └── diagrams/
  588         ├── 核心业务流程图.mmd
  589         ├── 构建部署流程图.mmd
  590         └── 错误处理流程图.mmd
  591 ```
  592
  593 ## 图表说明
  594
  595 图表以 `.mmd`（Mermaid 源码）格式生成，可在以下平台直接查看：
  596 - GitHub / GitLab（Markdown 预览）
  597 - Notion
  598 - Typora
  599 - VS Code（安装 Mermaid 插件）
  600
  601 如需 SVG 文件，请安装 `@mermaid-js/mermaid-cli` 手动渲染。
  602
  603 ## 产物质量 vs 速度
  604
  605 本 Skill 追求**产物质量**而非速度：
  606 - Claude 会深度阅读源码后生成内容
  607 - 分析一个中型项目约需 3-10 分钟
  608 - 产物是真正"读懂了代码"的文档，而非模板套话
  609 ```
  610
  611 ---
  612
  613 ## 任务 7：端到端测试
  614
  615 **涉及文件**：使用本仓库自身作为测试靶子，验证 `SKILL.md` 中的流程
  616
  617 ### 步骤 1：轻量级测试
  618
  619 使用本仓库（`D:\code_test\my-skills\project-guide`）作为首个测试目标：
  620
  621 1. 创建 `docs/project-guide/` 目录
  622 2. 按阶段 0-5 手动执行 SKILL.md 中的分析流程
  623 3. 检查生成的文件：
  624    - [ ] `项目导读.md` 包含时间戳、阅读指引、资料地图
  625    - [ ] `01-概览/项目速览.md` 包含五合一内容（项目简介、技术栈、目录地图、快速启动、架构概览）
  626    - [ ] `01-概览/语法快速入门.md` 只包含实际语法（本仓库主要是 Markdown，应标注"非代码项目"或"暂不支持"）
  627    - [ ] `02-核心/架构与流程.md` 包含架构详解、入口索引、数据流、模块指南
  628    - [ ] `03-深入/项目治理.md` 包含 TODO/FIXME 汇总
  629    - [ ] 图表 `.mmd` 文件语法正确、可正常渲染
  630    - [ ] 所有 .mmd 文件无 .svg 引用（纯 SKILL.md 方案不生成 SVG）
  631    - [ ] 缺失文件的部分标注了"未检测到"而非编造内容
  632
  633 ### 步骤 2：修复发现的问题
  634
  635 根据测试结果，调整 SKILL.md 中的指令：
  636 - 补充遗漏的分析步骤
  637 - 修正文件路径或格式
  638 - 优化生成逻辑和文件选择标准
  639 - 完善错误降级策略
  640
  641 ---
  642
  643 ## 任务 8：最终提交
  644
  645 所有任务和测试修复完成后，一次性提交：
  646
  647 ```bash
  648 git add SKILL.md README.md
  649 git commit -m "feat: implement project-guide skill with layered project onboarding guides
  650
  651 - Add SKILL.md with complete execution flow (phases 0-5)
  652 - Add README.md with installation and usage instructions
  653 - Support three-layer documentation: 01-overview, 02-core, 03-deep
  654 - Generate .mmd diagrams only (no SVG rendering)
  655 - Include language-specific syntax quick-reference
  656 - Add monorepo detection and adaptive scaling"
  657 ```
  658
  659 ---
  660
  661 ## 自审检查表
  662
  663 ### 设计文档覆盖检查
  664
  665 | 设计文档章节 | 实现位置 |
  666 |-------------|---------|
  667 | 斜杠命令 `/project-guide` | 任务 1 |
  668 | 自然语言触发 + 确认对话框 | 任务 1 |
  669 | 排除场景 | 任务 1 |
  670 | 默认输出路径 `docs/project-guide/` | 任务 2 |
  671 | 已有 `docs/` 目录复用 | 任务 2 |
  672 | 自定义路径选项 | 任务 2 |
  671 | 已有 `docs/` 目录复用 | 任务 2 |
  672 | 自定义路径选项 | 任务 2 |
  如何判断哪些是"关键"的？建议给出信号：包含 main、index、app、core、utils 等关键词，或文件大小超过一定阈值。

  10. 任务 8 端到端测试的范围过大
  任务8要求"手动执行 SKILL.md 中的流程"来测试，但 SKILL.md 设计目标就是"分析时间长（5-10分钟）"。计划书中是否需要一个
  轻量级的自测项目（比如本仓库自身）作为测试靶子？否则测试迭代成本很高。

  ---
  以上就是我重新评审后的发现。你觉得哪些问题需要纳入修改，哪些可以先跳过？

✻ Brewed for 1m 20s

❯ 那要不你重新根据
  ‪D:\code_test\my-skills\project-guide\docs\superpowers\specs\project-guide-skill-design-2026-05-15.md
  生成一份新的计划书我看看呢？名称就按你提供的 project-guide-skill-plan-2026-05-16.md 吧

● 先读取设计文档，然后基于它和你提出的修改意见，重新生成一份改进的计划书。

  Read 1 file (ctrl+o to expand)

● Write(docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md)
  ⎿  Wrote 694 lines to docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md
      1 # project-guide Skill 实现计划（纯 SKILL.md 方案）
      2
      3 > **针对执行者**：本计划按任务递进编写 SKILL.md 和 README.md。所有任务完成后一次性提交。
      4
      5 **目标**：构建一个纯 SKILL.md 的 Claude Code Skill，名为 `project-guide`。不依赖任何外部 Python/Node 代
        码，完全通过 Claude 的代码理解与生成能力，为代码库生成分层上手指南。
      6
      7 **架构**：交付物为 `SKILL.md`（Skill 定义 + 完整执行指令）和 `README.md`（安装使用说明）。
      8
      9 **技术栈**：无。纯 Prompt Engineering。
     … +701 lines (ctrl+o to expand)

● 新计划书已生成：docs/superpowers/plans/project-guide-skill-plan-2026-05-16.md

  相比旧版，主要做了以下改进：

  结构性调整
  - 删除了每个任务末尾的 git 提交步骤，改为任务 8 一次性提交
  - 任务从 9 个精简为 8 个（将"约束边界"合并到任务 5）

  修复了关键不一致问题
  - 所有图表引用统一为 .mmd，消除了旧版中 .svg / .mmd 混用的矛盾
  - 完成通知中补充了"文档为一次性分析结果，不会自动更新"的说明

  补充了模糊地带的执行标准
  - 文件选择标准：任务 2/3/4 都给出了具体的筛选逻辑（入口文件优先 → 被引用次数多的模块 → 每个子目录至少一个代表）
  - Monorepo 识别：给出了 3 个检测信号（lerna.json、pnpm-workspace.yaml、多个 package.json）和分支处理逻辑
  - 目录地图"关键"判断：给出了明确的信号目录列表（src/、lib/、cmd/ 等）
  - 多语言项目：明确"若第二语言占比 > 20%，也为其生成速查小节"

  增强了鲁棒性
  - 架构分层从固定的"表示层/业务层/数据层"改为按项目类型推断（Web/CLI/库/游戏等）
  - 错误降级策略：明确 4 种异常情况的处理方式（文件不存在、结构非常规、读取失败、超时）
  - 每阶段自检清单：嵌入到任务 2/3/4/5 末尾，确保执行质量

  测试策略优化
  - 任务 7 明确建议使用本仓库自身作为首个测试靶子（轻量级、可快速迭代）

  你可以直接阅读新计划书，看看是否还有需要调整的地方。确认后我们就可以开始正式编写 SKILL.md 了。

✻ Cogitated for 4m 44s

※ recap: We are building the project-guide Skill using a pure SKILL.md approach. The revised plan is ready and waiting
   for your approval so we can begin writing SKILL.md. (disable recaps in /config)

❯ 我手动修改了 D:\code_test\my-skills\project-guide\docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md
  的一些内容，现在还有一点需要你帮我修改一下，就是 任务 8：最终提交 的时候，我希望提交信息是中文的，就比如 git commit
   -m "feat: implement project-guide skill with layered project onboarding guides，需要把 implement project-guide
  skill with layered project onboarding guides 部分变成中文的，之后我们就可以开始正式编写 SKILL.md 了
  ⎿  API Error: 400 The request was rejected because it was considered high risk




----------------------------------------------------------------------------------------------------




PS D:\code_test\my-skills\project-guide> claude
╭─── Claude Code v2.1.143 ───────────────────────────────────────────────────────────────────────────────────────────╮
│                                          │ Tips for getting started                                                │
│               Welcome back!              │ Run /init to create a CLAUDE.md file with instructions for Claude       │
│                                          │ ─────────────────────────────────────────────────────────────────────── │
│                  ▐▛███▜▌                 │ What's new                                                              │
│                 ▝▜█████▛▘                │ Added plugin dependency enforcement: `claude plugin disable` now refus… │
│                   ▘▘ ▝▝                  │ Added projected context cost (per-turn and per-invocation token estima… │
│                                          │ Added `worktree.bgIsolation: "none"` setting to let background session… │
│       kimi-2.6 · API Usage Billing       │ /release-notes for more                                                 │
│   D:\code_test\my-skills\project-guide   │                                                                         │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯

❯ 我手动修改了 D:\code_test\my-skills\project-guide\docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md
    的一些内容，现在还有一点需要你帮我修改一下，就是 任务 8：最终提交 的时候，我希望提交信息是中文的，就比如 git
  commit
     -m "feat: implement project-guide skill with layered project onboarding guides，需要把 implement project-guide
    skill with layered project onboarding guides 部分变成中文的，之后我们就可以开始正式编写 SKILL.md 了

  Read 1 file (ctrl+o to expand)

● Update(docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md)

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 Edit file
 docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md
╭─── Claude Code v2.1.143 ───────────────────────────────────────────────────────────────────────────────────────────╮
│                                          │ Tips for getting started                                                │
│               Welcome back!              │ Run /init to create a CLAUDE.md file with instructions for Claude       │
│                                          │ ─────────────────────────────────────────────────────────────────────── │
│                  ▐▛███▜▌                 │ What's new                                                              │
│                 ▝▜█████▛▘                │ Added plugin dependency enforcement: `claude plugin disable` now refus… │
│                   ▘▘ ▝▝                  │ Added projected context cost (per-turn and per-invocation token estima… │
│                                          │ Added `worktree.bgIsolation: "none"` setting to let background session… │
│       kimi-2.6 · API Usage Billing       │ /release-notes for more                                                 │
│   D:\code_test\my-skills\project-guide   │                                                                         │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯

❯ 我手动修改了 D:\code_test\my-skills\project-guide\docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md
    的一些内容，现在还有一点需要你帮我修改一下，就是 任务 8：最终提交 的时候，我希望提交信息是中文的，就比如 git
  commit
     -m "feat: implement project-guide skill with layered project onboarding guides，需要把 implement project-guide
    skill with layered project onboarding guides 部分变成中文的，之后我们就可以开始正式编写 SKILL.md 了

  Read 1 file (ctrl+o to expand)

● Update(docs\superpowers\plans\project-guide-skill-plan-2026-05-16.md)
  ⎿  Added 7 lines, removed 7 lines
      646
      647  ```bash
      648  git add SKILL.md README.md
      649 -git commit -m "feat: implement project-guide skill with layered project onboarding guides
      649 +git commit -m "feat: 实现 project-guide 技能，提供分层项目上手指南
      650
      651 -- Add SKILL.md with complete execution flow (phases 0-5)
      652 -- Add README.md with installation and usage instructions
      653 -- Support three-layer documentation: 01-overview, 02-core, 03-deep
      654 -- Generate .mmd diagrams only (no SVG rendering)
      655 -- Include language-specific syntax quick-reference
      656 -- Add monorepo detection and adaptive scaling"
      651 +- 添加 SKILL.md，包含完整执行流程（阶段 0-5）
      652 +- 添加 README.md，包含安装和使用说明
      653 +- 支持三层文档结构：01-概览、02-核心、03-深入
      654 +- 仅生成 .mmd 图表源码（不渲染 SVG）
      655 +- 包含语言特定的语法速查
      656 +- 支持 Monorepo 检测和自适应规模适配"
      657  ```
      658
      659  ---

● 已完成修改。任务 8 的 git commit 信息现在全部使用中文：

  feat: 实现 project-guide 技能，提供分层项目上手指南

  提交信息正文中的各条 bullet point 也已同步翻译。现在可以开始正式编写 SKILL.md 了。

✻ Cogitated for 38s

❯ 好的，可以开始工作了

● Skill(superpowers:executing-plans)
  ⎿  Successfully loaded skill

● 我正在使用 executing-plans 技能来实现这个计划。首先检查当前项目状态和计划内容。

● Bash(git status)
  ⎿  Error: Exit code 128
     fatal: not a git repository (or any of the parent directories): .git

  Listed 2 directories (ctrl+o to expand)

● 目录为空，状态清晰。现在我来创建任务列表并按计划逐步执行。

● 任务列表已创建，开始执行。首先完成任务 1。

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 Create file
 project-guide\SKILL.md
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
   1 ---
   2 name: project-guide
   3 description: 为任意代码库生成分层上手指南（01-概览/02-核心/03-深入/），包含架构图、语言速查和阅读路径。通过 Cl
     aude 深度理解代码后生成高质量人类可读文档，分析时间约 3-10 分钟。
   4 version: 1.0.0
   5 ---
   6
   7 # project-guide
   8
   9 帮助人类读者快速上手并掌握新项目的分层导读 Skill。
  10
  11 ## 设计原则
  12
  13 1. **深度理解优先**：不依赖模板填充，而是真正阅读源码后生成内容
  14 2. **分层递进**：01-概览（5-10分钟）→ 02-核心（30-60分钟）→ 03-深入（完整掌握）
  15 3. **人类可读**：输出是故事型/导读型，而非查阅型手册
  16 4. **按需生成**：根据项目实际内容决定深度，小型项目自动精简
  17 5. **图表即源码**：只生成 `.mmd`（Mermaid 源码），不渲染 SVG，可在 GitHub/GitLab/Notion/Typora 直接查看
  18
  19 ## 触发方式
  20
  21 ### 斜杠命令
  22 - `/project-guide`
  23
  24 ### 自然语言触发
  25 当用户表达以下意图时，弹出确认对话框：
  26 - "帮我了解这个项目"
  27 - "分析一下这个项目"
  26 - "帮我了解这个项目"
  27 - "分析一下这个项目"
● Skill(superpowers:executing-plans)
  ⎿  Successfully loaded skill

● 我正在使用 executing-plans 技能来实现这个计划。首先检查当前项目状态和计划内容。

● Bash(git status)
  ⎿  Error: Exit code 128
     fatal: not a git repository (or any of the parent directories): .git

  Listed 2 directories (ctrl+o to expand)

● 目录为空，状态清晰。现在我来创建任务列表并按计划逐步执行。

● 任务列表已创建，开始执行。首先完成任务 1。

● Write(project-guide\SKILL.md)
  ⎿  Wrote 41 lines to project-guide\SKILL.md
      1 ---
      2 name: project-guide
      3 description: 为任意代码库生成分层上手指南（01-概览/02-核心/03-深入/），包含架构图、语言速查和阅读路径。
        通过 Claude 深度理解代码后生成高质量人类可读文档，分析时间约 3-10 分钟。
      4 version: 1.0.0
      5 ---
      6
      7 # project-guide
      8
      9 帮助人类读者快速上手并掌握新项目的分层导读 Skill。
     … +32 lines (ctrl+o to expand)

  Read 1 file (ctrl+o to expand)

● Update(project-guide\SKILL.md)
  ⎿  Added 146 lines
       39  - 比较两个代码片段
       40
       41  **判定标准**：用户意图粒度为"代码片段/文件级"而非"项目级"。
       42 +
       43 +---
       44 +
       45 +## 执行流程
       46 +
       47 +### 阶段 0：路径选择与初始化
       48 +
       49 +1. **检测 Monorepo 结构**：
       50 +   - 扫描是否存在 `lerna.json`、`pnpm-workspace.yaml`、`rush.json`、多个 `package.json`（不同子目录
          +下）
       51 +   - 若检测到 Monorepo，询问用户："检测到本项目可能是 Monorepo，是否要为每个子包分别生成导读？"
       52 +   - 若选"否"，按单个项目处理；若选"是"，对每个子包递归执行本流程，最后在根目录生成聚合索引
       53 +
       54 +2. **询问输出位置**：
       55 +   - "生成位置？A. 默认（项目根目录 `docs/project-guide/`）B. 自定义路径"
       56 +   - 若选 B，请用户输入基础路径，最终路径为 `基础路径/docs/project-guide/`
       57 +   - 若检测到项目已有 `docs/` 目录，复用该目录（避免 `docs/docs/` 嵌套）
       58 +
       59 +3. **创建目录结构**：
       60 +   ```
       61 +   docs/project-guide/
       62 +   ├── 项目导读.md
       63 +   ├── 01-概览/
       64 +   │   └── diagrams/
       65 +   ├── 02-核心/
       66 +   │   └── diagrams/
       67 +   └── 03-深入/
       68 +       └── diagrams/
       69 +   ```
       70 +
       71 +4. **记录生成时间**：所有生成文件顶部标注 `生成时间：YYYY-MM-DD HH:MM`
       72 +
       73 +### 阶段 1：生成 01-概览/
       74 +
       75 +**目标**：5-10 分钟速览，建立全局认知。
       76 +
       77 +#### 1.1 项目速览.md
       78 +
       79 +**文件扫描指令**：
       80 +使用 Glob 扫描以下文件（如存在则读取，不存在则跳过并标注"未检测到"）：
       81 +- `README.md`、`readme.md`、`README.rst`
       82 +- `package.json`、`Cargo.toml`、`go.mod`、`pyproject.toml`、`requirements.txt`、`pom.xml`、`build.gr
          +adle`
       83 +- `Dockerfile`、`docker-compose.yml`、`docker-compose.yaml`
       84 +- `Makefile`、`makefile`、`Taskfile.yml`
       85 +- 主入口文件（如 `main.py`、`index.js`、`main.go`、`App.java`、`src/main.rs`）
       86 +
       87 +**目录扫描指令**：
       88 +使用 Glob 扫描项目根目录下所有一级目录和文件。生成目录地图时：
       89 +- **一级目录全部列出**，每行附一句话说明
       90 +- **二级目录列出关键的**包含以下信号的目录：`src/`、`lib/`、`cmd/`、`internal/`、`pkg/`、`app/`、`co
          +nfig/`、`test/`、`docs/`、`scripts/`、包含 `main`/`index`/`app` 的文件
       91 +- **三级及以下**只展示包含核心入口文件（`main.*`、`index.*`、`app.*`、`server.*`）或 `README.md` 的
          +路径
       92 +- 格式：`目录名/` — 一句话说明
       93 +
       94 +**生成内容结构**：
       95 +
       96 +**# 项目简介**
       97 +- 一句话描述项目是什么
       98 +- 解决什么核心问题
       99 +- 目标用户
      100 +- 项目成熟度与维护状态（从最近提交时间和 issue 活动推断）
      101 +
      102 +**# 技术栈**
      103 +- 编程语言及版本（从配置文件中提取）
      104 +- 主要框架/库
      105 +- 数据库
      106 +- 中间件
      107 +- 部署工具/平台
      108 +
      109 +**# 目录地图**
      110 +（按上述目录扫描结果生成）
      111 +
      112 +**# 快速启动**
      113 +- 从 `git clone` 到跑起来的完整命令
      114 +- 从 `README.md` 或配置文件中提取实际命令
      115 +- 若未检测到启动命令，标注"未在 README 或配置文件中找到启动说明，建议补充"
      116 +
      117 +**# 架构概览**
      118 +- **按项目类型推断分层模型**：
      119 +  - Web/API 项目：表示层/业务层/数据层
      120 +  - CLI 工具：命令解析层/核心逻辑层/输出层
      121 +  - 算法库/包：公共接口层/核心算法层/工具层
      122 +  - 游戏/图形项目：渲染层/逻辑层/资源层
      123 +  - 无法归类时：按代码实际模块划分描述
      124 +- 每个核心模块的一句话职责
      125 +- 模块间依赖方向
      126 +
      127 +#### 1.2 语法快速入门.md
      128 +
      129 +**生成条件**：仅当检测到项目主语言时生成。多语言项目（如前后端分离）为每种主语言分别生成独立小节。
      130 +
      131 +**主语言检测**：
      132 +1. 统计项目根目录及常见源码目录（`src/`、`lib/`、`cmd/`、`pkg/`、`internal/`）下所有源代码文件的扩展
          +名
      133 +2. 按文件数量排序，取占比最高的语言作为主语言
      134 +3. 若第二语言占比 > 20%，也为其生成速查小节
      135 +
      136 +**文件选择标准**（选择 10-20 个代表性源文件）：
      137 +1. 优先选择主入口文件（`main.*`、`index.*`、`app.*`）
      138 +2. 优先选择被其他文件 import/require 次数多的模块（通过 Grep 搜索 `from 'xxx'`、`import xxx`、`requi
          +re(xxx)` 推断）
      139 +3. 每个子目录至少选一个文件，确保覆盖不同模块
      140 +4. 排除 `node_modules/`、`vendor/`、`dist/`、`build/` 等依赖目录
      141 +5. 若文件总数不足 10 个，全部读取
      142 +
      143 +**语法识别与分级**：
      144 +1. 读取选中的源文件，识别实际出现的语法结构
      145 +2. 按出现频率和重要性分级：
      146 +   - ★★★ 必须掌握：出现频率高，读懂大部分代码的基础（变量、函数、类、条件、循环）
      147 +   - ★★☆ 理解即可：项目中出现但属特定场景（装饰器、泛型、异步语法）
      148 +   - ★☆☆ 知道存在：偶尔出现，知道即可（元类、反射、宏）
      149 +3. **排除项目中未使用的语法特性**
      150 +
      151 +**每个语法条目的格式**：
      152 +```markdown
      153 +### 语法名称
      154 +
      155 +**掌握优先级**：★★★ 必须掌握 / ★★☆ 理解即可 / ★☆☆ 知道存在
      156 +
      157 +**基础示例**：
      158 +```语言
      159 +// 不超过 5 行的极简示例
      160 +```
      161 +
      162 +**在项目中的典型用法**：
      163 +```语言
      164 +// 从本项目源码中提取的实际用法
      165 +```
      166 +
      167 +**简要说明**：一句话解释
      168 +```
      169 +
      170 +**暂不支持语言的处理**：若项目主语言不在优先支持列表（Python、JavaScript/TypeScript、Java/Kotlin、Go
          +、C/C++、Rust、Ruby、PHP），生成文件并标注"暂不支持该语言的语法速查，建议参考官方文档"，但仍生成项目
          +速览和架构分析。
      171 +
      172 +#### 1.3 图表（01-概览/diagrams/）
      173 +
      174 +生成以下 `.mmd` 文件：
      175 +
      176 +- `系统架构图.mmd`：系统边界、外部依赖、核心层
      177 +- `技术栈关系图.mmd`：各技术组件如何连接
      178 +
      179 +**图表说明**：所有图表以 `.mmd`（Mermaid 源码）格式生成，可在 GitHub/GitLab/Notion/Typora 等支持 Mer
          +maid 的平台上直接查看。如需离线查看 SVG，请安装 `@mermaid-js/mermaid-cli` 后手动渲染。
      180 +
      181 +#### 1.4 阶段 1 自检
      182 +
      183 +生成 01-概览/ 下所有文件后，自检：
      184 +- [ ] 内容是否基于实际读取的文件，而非模板套话？
      185 +- [ ] 目录地图是否覆盖了一级目录？二级关键目录是否准确？
      186 +- [ ] 语法速查中的示例是否确实提取自本项目源码？
      187 +- [ ] 若某部分信息不确定，是否标注了"（待确认）"而非编造？

  Read 1 file (ctrl+o to expand)

● Update(project-guide\SKILL.md)
  ⎿  Added 82 lines
      185  - [ ] 目录地图是否覆盖了一级目录？二级关键目录是否准确？
      186  - [ ] 语法速查中的示例是否确实提取自本项目源码？
      187  - [ ] 若某部分信息不确定，是否标注了"（待确认）"而非编造？
      188 +
      189 +---
      190 +
      191 +### 阶段 2：生成 02-核心/
      192 +
      193 +**目标**：理解项目核心运转方式。
      194 +
      195 +#### 2.1 架构与流程.md
      196 +
      197 +**核心文件选择标准**（最多 30 个文件）：
      198 +1. 主入口文件（必读取）
      199 +2. 路由配置文件（Web 框架的路由定义）
      200 +3. 核心业务模块（从目录名和文件名推断：`service/`、`handler/`、`controller/`、`domain/`、`biz/`、`co
          +re/`）
      201 +4. 数据层/ORM 配置（`models/`、`entity/`、`schema/`、`repository/`、`dao/`）
      202 +5. 中间件/插件配置
      203 +6. 每个核心模块选 1-3 个最具代表性的文件
      204 +7. 排除测试文件、Mock 文件、自动生成的代码
      205 +
      206 +**生成内容**：
      207 +
      208 +**# 架构详解**
      209 +- 模块划分理由（基于代码结构推断：为什么这样分）
      210 +- 各模块详细职责、边界、对外接口
      211 +- 模块间调用关系（谁依赖谁）
      212 +- 引用 `diagrams/组件交互图.mmd`
      213 +- **注意**：若推断理由不确定，标注"基于代码结构的合理推断"
      214 +
      215 +**# 入口索引**
      216 +- 主程序入口文件路径
      217 +- HTTP 路由入口（关键端点）
      218 +- CLI 命令入口
      219 +- 定时任务/后台任务入口
      220 +- 事件监听入口
      221 +- 若某类入口未检测到，标注"未检测到 XX 入口"
      222 +
      223 +**# 数据流**
      224 +- 请求从发起到响应的全链路
      225 +- 数据持久化流程
      226 +- 异步消息流（如有）
      227 +- 引用 `diagrams/数据流架构图.mmd`
      228 +
      229 +**# 模块指南**
      230 +- 每个核心模块的关键文件清单
      231 +- 与相邻模块的调用关系
      232 +- 修改时的注意事项
      233 +
      234 +#### 2.2 项目规范.md
      235 +
      236 +**信号扫描**：
      237 +- `.editorconfig`、`.prettierrc`、`.prettierrc.json`、`eslint.config.js`、`.eslintrc`、`.pylintrc`、
          +`pyproject.toml`（tool 部分）
      238 +- `CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`
      239 +- 最近的 10 条 git commit message（`git log --oneline -10`）
      240 +- CI/CD 配置文件（`.github/workflows/`、`.gitlab-ci.yml`、`Jenkinsfile`）中的检查项
      241 +- 若以上信号均未检测到，标注"未检测到明确的规范配置文件，以下规范基于代码风格推断"
      242 +
      243 +**生成内容**：
      244 +- 代码风格
      245 +- 提交信息格式
      246 +- 目录组织原则
      247 +- 代码审查要求
      248 +
      249 +#### 2.3 图表（02-核心/diagrams/）
      250 +
      251 +**通用图表**（所有项目必生成）：
      252 +- `数据流架构图.mmd`
      253 +- `组件交互图.mmd`
      254 +- `启动流程图.mmd`
      255 +
      256 +**条件图表**（按项目类型自动识别）：
      257 +
      258 +| 图表 | 触发条件 | 检测方法 |
      259 +|------|---------|---------|
      260 +| `请求生命周期图.mmd` | Web 框架项目 | `package.json` 中有 Express/Fastify/Nest/Django/Flask/FastAP
          +I，或 Go 中有 HTTP 路由注册，或存在 `routes/`、`routers/` 目录 |
      261 +| `状态管理流程图.mmd` | 前端项目 | React/Vue/Angular/Svelte 依赖占比 > 30%，或存在 `store/`、`redux
          +/`、`vuex/`、`pinia/` 目录 |
      262 +| `网络通信架构图.mmd` | 分布式项目 | 存在 `docker-compose.yml`、K8s 配置（`k8s/`、`helm/`）、多服务
          +目录、gRPC proto 文件 |
      263 +
      264 +#### 2.4 阶段 2 自检
      265 +
      266 +- [ ] 架构详解是否基于实际代码结构，而非通用模板？
      267 +- [ ] 入口索引是否完整？未检测到的类型是否已标注？
      268 +- [ ] 数据流描述是否与代码中的实际调用链一致？
      269 +- [ ] 图表是否准确反映了代码中的模块关系？

  Read 1 file (ctrl+o to expand)

● Update(project-guide\SKILL.md)
  ⎿  Added 99 lines
      267  - [ ] 入口索引是否完整？未检测到的类型是否已标注？
      268  - [ ] 数据流描述是否与代码中的实际调用链一致？
      269  - [ ] 图表是否准确反映了代码中的模块关系？
      270 +
      271 +---
      272 +
      273 +### 阶段 3：生成 03-深入/
      274 +
      275 +**目标**：完整掌握项目。
      276 +
      277 +#### 3.1 业务逻辑详解.md
      278 +
      279 +**核心业务文件选择**（最多 20 个文件）：
      280 +1. 领域模型/实体定义文件
      281 +2. 核心业务函数（从文件名推断：`service.*`、`usecase.*`、`domain.*`、`business.*`、`workflow.*`）
      282 +3. 状态转换逻辑（包含 `status`、`state`、`transition`、`machine` 的文件）
      283 +4. 业务规则配置文件
      284 +
      285 +**生成内容**：
      286 +- 核心业务流程（步骤化描述）
      287 +- 领域模型（核心实体及关系）
      288 +- 状态机（如有复杂状态流转）
      289 +- 边界条件和异常场景
      290 +- 引用 `diagrams/核心业务流程图.mmd`
      291 +
      292 +#### 3.2 调试指南.md
      293 +
      294 +**信号扫描**：
      295 +- 日志配置文件：`logging.conf`、`log4j2.xml`、`logback.xml`、`winston` 配置、`zap` 配置等
      296 +- 错误处理代码：全局 error handler、`try/catch`、`except`、`recover` 模式
      297 +- `docker-compose.yml` 中的服务配置和日志挂载
      298 +- 测试文件中的常见错误用例（搜索 `test_error`、`test_invalid`、`test_fail`）
      299 +- 若未检测到相关配置，基于语言惯例提供通用调试建议
      300 +
      301 +**生成内容**：
      302 +- 日志位置和格式
      303 +- 常用调试命令（根据语言提供）
      304 +- 本地开发环境调试配置
      305 +- Top 5-10 常见错误及排查步骤
      306 +- 性能问题排查指引
      307 +
      308 +#### 3.3 项目治理.md
      309 +
      310 +**信号扫描**：
      311 +- `CHANGELOG.md`、`ROADMAP.md`、`HISTORY.md`
      312 +- 代码中的 `TODO`、`FIXME`、`HACK`、`XXX` 注释（使用 Grep 搜索，最多列出前 20 个）
      313 +- `SECURITY.md`、`LICENSE`
      314 +- 测试覆盖率报告（`coverage/`、`*.coverage`、CI 中的覆盖率检查）
      315 +
      316 +**生成内容**：
      317 +
      318 +**# 设计决策与权衡**
      319 +- 关键架构选型及理由（从代码和配置中推断）
      320 +- 已知的技术债务
      321 +- **注意**：推断不确定时标注"（基于代码结构的推断）"
      322 +
      323 +**# 测试策略**
      324 +- 测试分层（单元/集成/E2E）
      325 +- 如何写/跑/调试测试
      326 +- 覆盖率要求（从 CI 配置或测试文件中推断）
      327 +
      328 +**# 已知问题**
      329 +- TODO/FIXME 汇总（列出前 20 个，含文件路径和行号）
      330 +- 性能瓶颈和优化方向
      331 +- 安全注意事项
      332 +- 升级风险
      333 +
      334 +#### 3.4 依赖分析.md
      335 +
      336 +**读取依赖配置文件**：
      337 +- `package.json` 的 dependencies/devDependencies
      338 +- `requirements.txt`、`poetry.lock`、`Pipfile`
      339 +- `Cargo.toml`、`go.mod`、`go.sum`
      340 +- `pom.xml`、`build.gradle`
      341 +
      342 +**生成内容**：
      343 +- 核心第三方库清单（按重要性排序：被引用次数多、版本锁定严格、属于核心框架的优先）
      344 +- 每个库的用途说明（基于库名和项目中使用方式推断）
      345 +- 版本锁定原因
      346 +- 弃用风险（检查版本是否过旧，是否标记 deprecated）
      347 +
      348 +#### 3.5 图表（03-深入/diagrams/）
      349 +
      350 +**通用图表**：
      351 +- `核心业务流程图.mmd`
      352 +- `构建部署流程图.mmd`（从 CI/CD 配置中推断流程）
      353 +- `错误处理流程图.mmd`
      354 +
      355 +**条件图表**：
      356 +
      357 +| 图表 | 触发条件 | 检测方法 |
      358 +|------|---------|---------|
      359 +| `认证授权流程图.mmd` | 有 auth 逻辑 | 源码中出现 passport/jwt/oauth/auth/casbin/spring-security 等
          +关键词或依赖 |
      360 +| `数据同步流程图.mmd` | 有同步逻辑 | 源码中出现 sync/replica/offline/websocket/实时 等关键词 |
      361 +| `关键算法流程图.mmd` | 有复杂算法 | 存在复杂循环/递归/图操作/状态机实现，或注释中出现 algorithm/so
          +rt/traverse/state machine |
      362 +
      363 +#### 3.6 阶段 3 自检
      364 +
      365 +- [ ] 业务逻辑描述是否与代码中的实际实现一致？
      366 +- [ ] TODO/FIXME 是否确实从代码中提取（含文件路径和行号）？
      367 +- [ ] 依赖分析的用途说明是否基于项目中的实际使用方式？
      368 +- [ ] 若某部分信息不足，是否标注了"未检测到"而非编造？

  Read 1 file (ctrl+o to expand)

● Update(project-guide\SKILL.md)
  ⎿  Added 69 lines
      366  - [ ] TODO/FIXME 是否确实从代码中提取（含文件路径和行号）？
      367  - [ ] 依赖分析的用途说明是否基于项目中的实际使用方式？
      368  - [ ] 若某部分信息不足，是否标注了"未检测到"而非编造？
      369 +
      370 +---
      371 +
      372 +### 阶段 4：生成 项目导读.md
      373 +
      374 +在 `docs/project-guide/` 下生成 `项目导读.md`，必须包含：
      375 +
      376 +1. **生成时间戳**：顶部标注 `生成时间：YYYY-MM-DD HH:MM`
      377 +2. **目的说明**：1-2 段，说明本文档是什么、由谁生成、面向谁
      378 +3. **三个层级的阅读建议**：
      379 +   - 时间紧张 → `01-概览/`（5-10分钟）
      380 +   - 准备开发 → `01-概览/` + `02-核心/`（30-60分钟）
      381 +   - 重构/审计 → 全部阅读
      382 +4. **资料地图**：生成的文档目录树状结构（不是项目源码目录）
      383 +5. **按需求阅读指引表**：
      384 +
      385 +| 你的情况 | 建议阅读路径 |
      386 +|----------|-------------|
      387 +| 刚加入团队，想快速知道这项目是干什么的 | `01-概览/项目速览.md` → `系统架构图.mmd` → `技术栈关系图.
          +mmd` |
      388 +| 准备接手一个需求，需要改代码 | `01-概览/` → `02-核心/架构与流程.md` → `项目规范.md` |
      389 +| 从来没学过这门语言 | `01-概览/语法快速入门.md` → 找 ★★★ 标记的语法重点看 |
      390 +| 线上出了 bug，需要排查 | `02-核心/架构与流程.md` → `03-深入/调试指南.md` |
      391 +| 做技术评审或代码审计 | `03-深入/项目治理.md` → `依赖分析.md` |
      392 +| 准备给项目写文档或做分享 | 全部阅读，重点看 `diagrams/` 下的图 |
      393 +
      394 +### 阶段 5：完成通知
      395 +
      396 +告知用户：
      397 +> "项目导读已生成，完整文件位于：`[实际绝对路径]`"
      398 +> "建议从 `项目导读.md` 开始阅读，根据你的需求选择阅读路径。"
      399 +>
      400 +> "所有图表以 `.mmd`（Mermaid 源码）格式生成，可在 GitHub/GitLab/Notion/Typora 等支持 Mermaid 的平台
          +上直接查看。如需离线查看 SVG，请安装 `@mermaid-js/mermaid-cli` 后手动渲染。"
      401 +>
      402 +> "注：本文档为一次性分析结果，不会自动随代码变更而更新。如代码发生较大变化，建议重新运行 `/project-
          +guide`。"
      403 +
      404 +---
      405 +
      406 +## 约束与边界
      407 +
      408 +### 项目规模适配
      409 +
      410 +| 规模 | 处理方式 |
      411 +|------|---------|
      412 +| 小型项目（< 10 个核心文件） | 仍生成全部分层，但内容精简，合并冗余章节，不生成过多图表 |
      413 +| 中型项目（10-100 个核心文件） | 标准生成流程 |
      414 +| 大型项目（> 100 个核心文件） | 每个阶段最多读取 30 个核心文件（按"文件选择标准"筛选代表性文件）；`
          +03-深入/` 可只生成最核心的部分；若分析超时，优先保证 `01-概览/` 和 `02-核心/` 的完整性 |
      415 +| 单体仓库（Monorepo） | 为每个子包分别生成导读，根目录生成聚合索引 |
      416 +
      417 +### 语言支持
      418 +
      419 +优先支持语法速查的语言：Python、JavaScript/TypeScript、Java/Kotlin、Go、C/C++、Rust、Ruby、PHP。
      420 +
      421 +其他语言：仍生成项目速览、架构分析、图表，但语法快速入门文件标注"暂不支持该语言的语法速查，建议参考
          +官方文档"。
      422 +
      423 +### 错误降级策略
      424 +
      425 +执行过程中若遇到以下情况，优雅处理而非中断：
      426 +- 预期文件不存在 → 跳过该部分，在生成的文档中标注"未检测到 XXX"
      427 +- 项目结构非常规 → 基于实际结构推断，不确定时标注"（基于代码结构的推断）"
      428 +- 读取文件失败 → 记录失败原因，继续分析其他文件
      429 +- 某阶段超时 → 生成已分析部分的内容，标注"分析超时，以下内容可能不完整"
      430 +
      431 +### 质量控制
      432 +
      433 +生成每个文件前，自检以下问题：
      434 +- 内容是否基于实际代码，而非模板套话？
      435 +- 是否有明显的错误或猜测？
      436 +- 文件结构是否符合设计文档规范？
      437 +- 若对某部分不确定，标注"（待确认）"或"未检测到"而非编造。

● Write(project-guide\README.md)
  ⎿  Wrote 83 lines to project-guide\README.md
       1 # project-guide
       2
       3 帮助人类读者快速上手新项目的分层导读 Skill。
       4
       5 ## 特点
       6
       7 - **深度理解代码**：Claude 真正阅读源码后生成内容，非模板填充
       8 - **三层递进**：01-概览（5-10分钟）→ 02-核心（30-60分钟）→ 03-深入（完整掌握）
       9 - **零依赖**：纯 SKILL.md，无需安装 Python/Node
      10 - **语言速查**：根据项目实际使用的语法生成，非全量教程
     … +73 lines (ctrl+o to expand)

  Listed 1 directory (ctrl+o to expand)

● Skill(superpowers:finishing-a-development-branch)
  ⎿  Successfully loaded skill

● 我正在使用 finishing-a-development-branch 技能来完成这项工作。

  当前环境不是 git 仓库，所以无法执行自动合并或创建 PR。让我先快速验证文件完整性，然后向你汇报。

  Read 1 file (ctrl+o to expand)

● 所有任务已完成，SKILL.md（437 行）和 README.md（83 行）已创建在 project-guide/ 目录下。

  当前工作目录不是 git 仓库，因此无法执行自动合并或创建 PR。接下来你可以选择：

  1. 初始化 git 并提交 — 运行 git init，然后按任务 8 的提交信息提交
  2. 先进行端到端测试 — 按照任务 7，用一个真实项目验证 SKILL.md 的流程
  3. 直接审阅文件 — 你手动检查 SKILL.md 和 README.md 的内容

  你想怎么处理？

✻ Cooked for 5m 39s

※ recap: Goal: Build the project-guide Skill. Status: SKILL.md and README.md created. Next: Review files, run tests,
  or git init and commit. (disable recaps in /config)

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯ 初始化 git 然后按任务 8 提交吧
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ⏵⏵ accept edits on (shift+tab to cycle)
