# project-guide

帮助人类读者快速上手新项目的分层导读 Skill。

## 特点

- **深度理解代码**：Claude 真正阅读源码后生成内容，非模板填充
- **三层递进**：01-概览（5-10分钟）→ 02-核心（30-60分钟）→ 03-深入（完整掌握）
- **零依赖**：纯 SKILL.md，无需安装 Python/Node
- **语言速查**：根据项目实际使用的语法生成，非全量教程
- **图表即源码**：生成 `.mmd` Mermaid 源码，在 GitHub/GitLab/Notion/Typora 直接渲染

## 安装

```bash
# 作为 Claude Code Skill 安装
npx skills add your-name/project-guide
```

或在 Claude Code 中：
```
/plugins add your-name/project-guide
```

## 使用

在任意项目目录下运行：

```
/project-guide
```

或说出：

```
帮我了解这个项目
```

## 输出结构

```
docs/project-guide/
├── 项目导读.md          ← 总入口，含阅读指引
├── 01-概览/             ← 5-10分钟速览
│   ├── 项目速览.md
│   ├── 语法快速入门.md
│   └── diagrams/
│       ├── 系统架构图.mmd
│       └── 技术栈关系图.mmd
├── 02-核心/             ← 30-60分钟核心
│   ├── 架构与流程.md
│   ├── 项目规范.md
│   └── diagrams/
│       ├── 数据流架构图.mmd
│       ├── 组件交互图.mmd
│       └── 启动流程图.mmd
└── 03-深入/             ← 完整掌握
    ├── 业务逻辑详解.md
    ├── 调试指南.md
    ├── 项目治理.md
    ├── 依赖分析.md
    └── diagrams/
        ├── 核心业务流程图.mmd
        ├── 构建部署流程图.mmd
        └── 错误处理流程图.mmd
```

## 图表说明

图表以 `.mmd`（Mermaid 源码）格式生成，可在以下平台直接查看：
- GitHub / GitLab（Markdown 预览）
- Notion
- Typora
- VS Code（安装 Mermaid 插件）

如需 SVG 文件，请安装 `@mermaid-js/mermaid-cli` 手动渲染。

## 产物质量 vs 速度

本 Skill 追求**产物质量**而非速度：
- Claude 会深度阅读源码后生成内容
- 分析一个中型项目约需 3-10 分钟
- 产物是真正"读懂了代码"的文档，而非模板套话
