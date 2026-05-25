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
│       └── svg/         ← SVG 渲染结果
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
    ├── 代码走读.md      ← 核心代码串联指引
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
