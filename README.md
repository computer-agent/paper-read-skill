# Paper Analysis Skill

让 AI Agent 深度阅读论文的 prompt 集合。根据论文类型（Benchmark / 方法论 / 综述与观点）自动路由到对应的分析框架。

## 安装

```bash
npx skills add Ayanami0730/paper-read-skill -g
```

或手动复制 `skills/paper-analysis/` 到 `~/.cursor/skills/`。

## 支持的论文类型

- **Benchmark 论文**：评测数据集与评估框架的深度剖析
- **方法/算法论文**：模型架构、训练策略与技术创新的全面分析
- **综述/观点/博客**：论点结构、覆盖完整性与批判性审视

## 工具需求

各 agent 自带的 web fetch 工具即可完整获取 arxiv 论文内容（abstract + HTML 全文），无需额外配置 Firecrawl 等付费抓取服务。

## 兼容的 Agent

Cursor · Claude Code · Codex · OpenCode

## License

MIT
