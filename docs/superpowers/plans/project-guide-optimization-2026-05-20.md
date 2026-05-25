# project-guide Skill 优化 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 优化 project-guide Skill 的 SKILL.md 和 README.md，修复 7 项问题（目录结构、安装说明、导读结构、图表双格式、语法入门质量、项目结构、勘误机制、代码走读）。

**Architecture:** 直接修改 skill 定义文件（SKILL.md）和项目级 README，所有变更集中在两个文件内，无代码编译/测试环节，验证方式为对照设计文档逐条检查。

**Tech Stack:** Markdown, Git

---

## 当前文件状态

- `project-guide/SKILL.md` — skill 定义文件（438 行，需大幅修改）
- `project-guide/README.md` — 当前在 skill 目录内，需移到仓库根目录并重写

---

## Task 1: 移动并重写 README.md

**Files:**
- Create: `README.md`（仓库根目录）
- Delete: `project-guide/README.md`

- [ ] **Step 1: 编写新的根目录 README.md**

参考 `auto-debug/README.md` 格式，创建 `D:\code_test\my-skills\project-guide\README.md`：

```markdown
# project-guide

帮助人类读者快速上手并掌握新项目的分层导读 Skill。

**目标平台**：Claude Code、Codex 及其他支持 Skill 机制的 Agent/插件平台。

**核心特性**：
- 深度理解优先 — Claude 真正阅读源码后生成内容，非模板填充
- 分层递进 — 01-概览 → 02-核心 → 03-深入
- 人类可读 — 输出是故事型/导读型，而非查阅型手册
- 图表双格式 — 同时生成 Mermaid 源码和 SVG 渲染文件
- 代码走读 — 提供文件→函数→跳转路径的串联式代码指引

---

## 安装

### 方式一：npx skills add（推荐）

```bash
npx skills add XiaoFeng-lin/project-guide --skill project-guide
```

**为什么需要 `--skill project-guide`**：
本仓库根目录包含开发文档（docs/、CLAUDE.md 等），Skill 的实际内容位于 `project-guide/` 子目录中。使用 `--skill project-guide` 可确保只安装必要的 skill 文件，避免把开发文档带入你的 skill 目录。

### 方式二：手动复制

```bash
git clone https://github.com/XiaoFeng-lin/project-guide.git
mkdir -p ~/.claude/skills/project-guide
cp project-guide/SKILL.md ~/.claude/skills/project-guide/
```

---

## 更新

```bash
npx skills update project-guide
npx skills update project-guide -y
```

---

## 使用

在任意项目目录下运行：

```
/project-guide
```

或说出：

```
帮我了解这个项目
```

---

## 输出结构

```
docs/project-guide/
├── 项目导读.md          ← 总入口，含阅读指引
├── 01-概览/             ← 速览
│   ├── 项目速览.md
│   ├── 语法快速入门.md
│   └── diagrams/
│       ├── mmd/         ← Mermaid 源码
│       │   ├── 系统架构图.mmd
│       │   └── 技术栈关系图.mmd
│       └── svg/         ← SVG 渲染结果
│           ├── 系统架构图.svg
│           └── 技术栈关系图.svg
├── 02-核心/
│   ├── 架构与流程.md
│   ├── 项目规范.md
│   └── diagrams/
│       ├── mmd/
│       └── svg/
└── 03-深入/
    ├── 业务逻辑详解.md
    ├── 调试指南.md
    ├── 项目治理.md
    ├── 依赖分析.md
    ├── 代码走读.md      ← 新增：核心代码串联指引
    └── diagrams/
        ├── mmd/
        └── svg/
```

---

## 文档索引

- **优化设计**：[`docs/superpowers/specs/project-guide-optimization-design-2026-05-20.md`](docs/superpowers/specs/project-guide-optimization-design-2026-05-20.md)

---

## 状态

持续优化中。
```

- [ ] **Step 2: 删除旧的 project-guide/README.md**

Run: `rm project-guide/README.md`

- [ ] **Step 3: Commit**

```bash
git add README.md project-guide/README.md
git commit -m "chore: 移动 README 到仓库根目录，更新安装说明"
```

---

## Task 2: 修改 SKILL.md — 目录结构与图表双格式

**Files:**
- Modify: `project-guide/SKILL.md`

- [ ] **Step 1: 更新阶段 0 目录结构创建指令**

在 SKILL.md 第 59-69 行附近，将目录结构从：

```
docs/project-guide/
├── 项目导读.md
├── 01-概览/
│   └── diagrams/
├── 02-核心/
│   └── diagrams/
└── 03-深入/
    └── diagrams/
```

改为：

```
docs/project-guide/
├── 项目导读.md
├── 01-概览/
│   └── diagrams/
│       ├── mmd/
│       └── svg/
├── 02-核心/
│   └── diagrams/
│       ├── mmd/
│       └── svg/
└── 03-深入/
    └── diagrams/
        ├── mmd/
        └── svg/
```

- [ ] **Step 2: 更新所有图表生成指令（01-概览、02-核心、03-深入）**

在以下章节中，将所有 ".mmd 文件" 的生成指令改为同时生成 `.mmd` 和 `.svg`：

- 1.3 图表（01-概览/diagrams/）
- 2.3 图表（02-核心/diagrams/）
- 3.5 图表（03-深入/diagrams/）

将原有描述：
> 生成以下 `.mmd` 文件

改为：
> 生成以下图表，同时保存为 `.mmd`（Mermaid 源码，位于 `diagrams/mmd/`）和 `.svg`（渲染结果，位于 `diagrams/svg/`）

- [ ] **Step 3: 更新阶段 5 完成通知文案**

将原有通知：
> "所有图表以 `.mmd`（Mermaid 源码）格式生成，可在 GitHub/GitLab/Notion/Typora 等支持 Mermaid 的平台上直接查看。如需离线查看 SVG，请安装 `@mermaid-js/mermaid-cli` 后手动渲染。"

改为：
> "所有图表已同时生成 `.mmd` 源码（位于 `diagrams/mmd/`）和 `.svg` 渲染文件（位于 `diagrams/svg/`）。Mermaid 源码可在 GitHub/GitLab/Notion/Typora 中直接查看和编辑，SVG 文件可直接嵌入文档或离线查看。"

- [ ] **Step 4: Commit**

```bash
git add project-guide/SKILL.md
git commit -m "feat: 图表支持 mmd + svg 双格式输出"
```

---

## Task 3: 修改 SKILL.md — 项目速览结构调整

**Files:**
- Modify: `project-guide/SKILL.md:77-169`（阶段 1 区域）

- [ ] **Step 1: "目录地图" 改为 "项目结构" 并取消数量限制**

找到阶段 1.1 中关于"目录地图"的所有描述，执行以下替换：

1. 标题 `# 目录地图` → `# 项目结构`
2. 删除或修改任何暗示"限制数量"的指令，例如：
   - "二级目录列出关键的" — 改为 "二级及以下目录列出核心/重点的"
   - 删除类似"最多列出 X 个"、"限制在 Y 以内"的表述
3. 在目录扫描指令中新增说明："根据项目实际体量决定列出数量，核心和重点的目录/文件均应列出，不因数量限制而遗漏"

- [ ] **Step 2: 在"技术栈"后新增"核心文件索引"章节**

在项目速览.md 的生成内容结构中，在 `# 技术栈` 章节之后、`# 快速启动` 之前，插入：

```markdown
**# 核心文件索引**
- 主程序入口文件
- 核心业务模块文件
- 数据层/持久化文件
- 配置文件
- 按功能列出最关键的文件路径，附一句话说明
```

- [ ] **Step 3: Commit**

```bash
git add project-guide/SKILL.md
git commit -m "feat: 项目速览结构调整，目录地图改为项目结构，新增核心文件索引"
```

---

## Task 4: 修改 SKILL.md — 语法快速入门重设计

**Files:**
- Modify: `project-guide/SKILL.md:127-171`（阶段 1.2 语法快速入门区域）

- [ ] **Step 1: 重写语法快速入门生成指令**

将阶段 1.2 的完整内容替换为以下指令：

```markdown
#### 1.2 语法快速入门.md

**生成条件**：仅当检测到项目主语言时生成。多语言项目（如前后端分离）为每种主语言分别生成独立小节。

**主语言检测**：
1. 统计项目根目录及常见源码目录（`src/`、`lib/`、`cmd/`、`pkg/`、`internal/`）下所有源代码文件的扩展名
2. 按文件数量排序，取占比最高的语言作为主语言
3. 若第二语言占比 > 20%，也为其生成速查小节

**文件选择标准**（选择 10-20 个代表性源文件）：
1. 优先选择主入口文件（`main.*`、`index.*`、`app.*`）
2. 优先选择被其他文件 import/require 次数多的模块（通过 Grep 搜索 `from 'xxx'`、`import xxx`、`require(xxx)` 推断）
3. 每个子目录至少选一个文件，确保覆盖不同模块
4. 排除 `node_modules/`、`vendor/`、`dist/`、`build/` 等依赖目录
5. 若文件总数不足 10 个，全部读取

**语法识别与分级**：
1. 读取选中的源文件，识别实际出现的语法结构
2. 按出现频率和重要性分级：
   - ★★★ 必须掌握：出现频率高，读懂大部分代码的基础（变量、函数、类、条件、循环等）
   - ★★☆ 理解即可：项目中出现但属特定场景（装饰器、泛型、异步语法等）
   - ★☆☆ 知道存在：偶尔出现，知道即可（元类、反射、宏等）
3. **排除项目中未使用的语法特性**
4. **严格排序**：正文中所有语法条目必须按优先级分组，★★★ 全部在前，然后 ★★☆，最后 ★☆☆，组内不得混排

**生成内容结构**：

**# 学习路线图**
在正文之前，列出该项目涉及的全部重点语法清单，按以下格式：
```markdown
## 必须掌握（★★★）
- 语法 A、语法 B、语法 C...

## 理解即可（★★☆）
- 语法 D、语法 E...

## 知道存在（★☆☆）
- 语法 F...
```
让读者在阅读正文前对需要学习的内容有一个整体观感。

**# 正文 — 语法详解**

每个语法条目的格式：
```markdown
### 语法名称

**掌握优先级**：★★★ 必须掌握 / ★★☆ 理解即可 / ★☆☆ 知道存在

**基础示例**：
```语言
// 不超过 5 行的极简示例
```

**在项目中的典型用法**：
```语言
// 从本项目源码中提取的实际用法
```

**在阅读代码时你会遇到什么**：
一句话说明该语法在项目中出现的典型场景，以及为什么需要掌握它才能读懂代码。

**简要说明**：一句话解释语法本身
```

**# 扩展学习资源**
文档末尾列出以下资源：
- 该编程语言的官方文档链接
- 深受好评的教程或书籍推荐（2-3 个）
- 一句话说明每个资源适合什么阶段的读者

**暂不支持语言的处理**：若项目主语言不在优先支持列表（Python、JavaScript/TypeScript、Java/Kotlin、Go、C/C++、Rust、Ruby、PHP），生成文件并标注"暂不支持该语言的语法速查，建议参考官方文档"，但仍生成项目速览和架构分析。

**重要原则**：
- 不追求阅读速度，追求阅读后的理解深度
- 目标是让读者学习完本文档后，能够读懂项目的绝大部分代码
- 速度不是主要因素，系统性和实用性才是
```

- [ ] **Step 2: Commit**

```bash
git add project-guide/SKILL.md
git commit -m "feat: 重写语法快速入门生成指令，增加学习路线图和扩展资源"
```

---

## Task 5: 修改 SKILL.md — 项目导读.md 结构调整

**Files:**
- Modify: `project-guide/SKILL.md:372-402`（阶段 4 项目导读区域）

- [ ] **Step 1: 移除"构建命令速查"**

在阶段 4 的生成内容中，删除"构建命令速查"部分（如果存在）。确保 `项目导读.md` 不再包含与 `项目速览.md` 中"快速启动"重复的构建命令。

- [ ] **Step 2: 调整"快速索引"内容**

如果阶段 4 中包含"快速索引 > 核心文件位置"，将其移除（该内容已移至项目速览.md 的"核心文件索引"章节）。

`项目导读.md` 必须包含的内容精简为：
1. 生成时间戳
2. 目的说明
3. 三个层级的阅读建议
4. 资料地图（文档目录树状结构）
5. 按需求阅读指引表
6. 图表查看说明
7. 注意事项

- [ ] **Step 3: Commit**

```bash
git add project-guide/SKILL.md
git commit -m "refactor: 精简项目导读.md 结构，移除重复内容"
```

---

## Task 6: 修改 SKILL.md — 勘误机制与准确性保障

**Files:**
- Modify: `project-guide/SKILL.md:191-269`（阶段 2 区域）
- Modify: `project-guide/SKILL.md:273-368`（阶段 3 区域）

- [ ] **Step 1: 阶段 2 增加准确性要求**

在 2.1 架构与流程.md 的"生成内容"区域开头，插入：

```markdown
**准确性要求**：
- 引用的函数名、类名、方法名必须从实际源码中确认
- 不确定时标注"（待确认）"，严禁编造
- 模块划分理由若不确定，标注"基于代码结构的合理推断"
```

- [ ] **Step 2: 阶段 3 增加准确性要求**

在 3.1 业务逻辑详解.md 的"生成内容"区域开头，插入：

```markdown
**准确性要求**：
- 核心业务流程必须基于实际代码中的分支逻辑和调用链绘制
- 不得遗漏代码中实际存在的主要分支路径
- 状态机和流程图必须与代码中的实际逻辑一致
```

- [ ] **Step 3: 增强自检清单**

阶段 2 自检清单（约第 264-269 行）增加：
- `[ ] 所有引用的函数名、类名、文件名是否经源码验证？`

阶段 3 自检清单（约第 363-368 行）增加：
- `[ ] 流程图是否覆盖了代码中实际存在的所有主要分支？`
- `[ ] 业务逻辑描述是否与代码中的实际实现一致？`（保留原有）

- [ ] **Step 4: Commit**

```bash
git add project-guide/SKILL.md
git commit -m "feat: 增加勘误机制，强化准确性要求"
```

---

## Task 7: 新增 03-深入/代码走读.md 生成指令

**Files:**
- Modify: `project-guide/SKILL.md`

- [ ] **Step 1: 在阶段 3 目录结构中增加代码走读.md**

在阶段 0 的目录结构示例中，03-深入/ 下增加 `代码走读.md`。

在阶段 3 的 3.1 之后，插入新的 3.x 章节：

```markdown
#### 3.2 代码走读.md

**目标**：提供文件→函数→跳转路径的串联式代码指引，让读者跟随核心业务流程走读项目核心代码。

**文件位置**：`03-深入/代码走读.md`

**核心业务流程选择**（不限制数量，尽量全覆盖）：
1. 从阶段 3.1 已分析的业务流程中，选取所有核心流程
2. 优先选择：最频繁执行的流程、最复杂的流程、最能体现架构设计的流程

**内容结构**：
```markdown
# 代码走读：核心业务流程

## 流程一：XXX
1. **入口**：`文件路径:行号`
   - 函数：`ClassName::methodName()`
   - 职责：一句话说明该节点在流程中的作用
   - -> 跳转到：`文件路径:行号`

2. **下一节点**：`文件路径:行号`
   - 函数：`ClassName::methodName()`
   - 职责：...
   - -> 跳转到：`文件路径:行号`

   - **分支 A**：`文件路径:行号`
     - 条件：说明触发该分支的条件
     - 函数：`ClassName::methodName()`
     - -> 跳转到：...
   - **分支 B**：...

3. **...**

## 流程二：YYY
...
```

**生成要求**：
- 每个节点必须包含：文件路径、行号/范围、函数/类名、一句话职责、下一步跳转目标
- 节点间用 "-> 跳转到" 串联，形成完整阅读路径
- 分支逻辑（if/else、switch 等）用缩进子列表表示，标明分支条件
- 每个流程的节点控制在合理范围，过于冗长的流程可拆分为子流程
- 不必面面俱到深入细枝末节，目的是让读者尽快掌握项目的核心代码框架和核心业务流程
- 如果某函数的实现在当前文件中跨度过大，可标注关键行号范围
```

- [ ] **Step 2: 调整后续章节编号**

由于插入了 3.2，原有的 3.2-3.5 需要相应调整为 3.3-3.6：
- 原 3.2 调试指南.md → 3.3 调试指南.md
- 原 3.3 项目治理.md → 3.4 项目治理.md
- 原 3.4 依赖分析.md → 3.5 依赖分析.md
- 原 3.5 图表（03-深入/diagrams/） → 3.6 图表（03-深入/diagrams/）
- 原 3.6 阶段 3 自检 → 3.7 阶段 3 自检

- [ ] **Step 3: Commit**

```bash
git add project-guide/SKILL.md
git commit -m "feat: 新增代码走读.md 生成指令"
```

---

## Task 8: 最终验证

- [ ] **Step 1: 逐条对照设计文档验证**

打开 `docs/superpowers/specs/project-guide-optimization-design-2026-05-20.md`，逐条检查：

| 设计项 | 验证点 | 状态 |
|--------|--------|------|
| 1. 目录结构 | `README.md` 在根目录，`project-guide/` 下只有 `SKILL.md` | |
| 2. 安装说明 | README 中包含 `npx skills add/update` | |
| 3. 导读结构 | SKILL.md 阶段 4 无"构建命令速查"，项目速览有"核心文件索引" | |
| 4. 图表双格式 | diagrams 下有 `mmd/` 和 `svg/` 子目录，通知文案已更新 | |
| 5. 语法入门 | 有"学习路线图"、严格排序、"扩展学习资源" | |
| 6. 项目结构 | "目录地图"已改为"项目结构"，无数量限制 | |
| 7. 勘误机制 | 阶段 2/3 有准确性要求，自检清单已增强 | |
| 8. 代码走读 | 03-深入/ 下有代码走读.md 生成指令 | |

- [ ] **Step 2: 检查通用性**

搜索 SKILL.md 全文，确认没有出现任何具体第三方项目的业务逻辑（如文件上传下载的具体分支模式）。

Run: `grep -n "秒传\|分块上传\|断点续传\|sync-core\|smart-sync" project-guide/SKILL.md`
Expected: 无匹配（或仅有通用描述）

- [ ] **Step 3: 最终 Commit（如需要）**

如有修正，执行：
```bash
git add -A
git commit -m "fix: 验证修正"
```

---

## Self-Review Checklist

- [ ] **Spec coverage**: 设计文档中的 8 项改进是否都有对应任务？
- [ ] **Placeholder scan**: 计划中无 TBD/TODO/"实现细节待定"等占位符？
- [ ] **Type consistency**: 文件名、章节编号在全文一致？
- [ ] **No project-specific logic**: 计划中未引入任何第三方项目的具体业务逻辑？
