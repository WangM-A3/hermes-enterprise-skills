# Hermes Enterprise Skills

企业级AI Agent技能库 - 基于 agentskills.io 标准

## 技能列表

| 技能 | 描述 | 触发词 |
|------|------|--------|
| [openclaw-enterprise](openclaw-enterprise/) | 企业级AI Agent编排平台 | 多Agent协作、企业自动化、Agent编排 |
| [geo-agentops](geo-agentops/) | GEO获客AgentOps | GEO优化、AI搜索、ChatGPT内容策略 |
| [industrial-silicon-army](industrial-silicon-army/) | 工业级硅基军团 | 工业Agent、义乌模式、产业带运营 |

## 核心特性

### openclaw-enterprise
- 多Agent协作编排 (MAS架构)
- 企业级工作流自动化
- 支持 OpenAI / Claude / Anthropic API

### geo-agentops
- 6步GEO优化工作流
- AI模型配置与内容生成
- 跨平台AI引用洞察

### industrial-silicon-army
- 工业级Agent工厂
- 义乌模式可复制
- 产业带供应链优化

## agentskills.io 兼容

本仓库遵循 [Agent Skills](https://agentskills.io) 开放标准

## 安装使用

### via skills.sh
```bash
npx skills add https://github.com/WangM-A3/hermes-enterprise-skills
```

### 手动安装
```bash
git clone https://github.com/WangM-A3/hermes-enterprise-skills.git
cd hermes-enterprise-skills
cp -r openclaw-enterprise ~/.claude/skills/
```

## 版本要求

- Hermes Agent Runtime: v1.0.0+
- Node.js: 18+

## 许可证

MIT License

## 相关链接

- [ClawHub 发布页](https://clawhub.coze.space)
- [Agent Skills 官方文档](https://agentskills.io)
- [skills.sh 技能市场](https://skills.sh)
