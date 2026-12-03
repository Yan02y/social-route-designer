<p align="center">
  <h1 align="center">Social Route Designer</h1>
  <p align="center"><b>把社交平台热度，翻译成可执行的旅游路线。</b></p>
  <p align="center">
    <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License">
    <img src="https://img.shields.io/badge/platform-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-lightgrey?style=flat-square" alt="Platform">
    <img src="https://img.shields.io/badge/language-中文-red?style=flat-square" alt="Language">
  </p>
</p>

一句话说清楚你在小红书刷到的"爆款路线"到底能不能做成产品：让 AI 替你读完几百篇攻略，用证据而不是直觉，产出带避坑提示和来源标注的景点数据表。

社媒提供的是**需求证据和痛点线索**，不是现成答案——路线是策划产物，不是数据搬运。

## ✨ 能做什么

- **证据驱动的主题发现**：从小红书、抖音、B站、大众点评的高赞内容里，按"景点共现频次"聚类出值得做的路线主题
- **可直接落地的路线设计**：每条路线 4–8 个节点，单向动线、片区集中、餐饮落在饭点
- **带溯源的景点数据表**：门票、开放时间、预约规则全部双信源核查（至少一个官方），逐条标注来源和核实日期
- **避坑与传播点**：每个节点配一条可溯源的避坑提示 + 一个高赞钩子（网红机位 / 限定体验）
- **诚实的 backlog**：证据充分但本期不做的主题，写明落选原因和触发条件

## 🚀 快速开始

**方式一：通过 skills CLI 安装**

```bash
npx skills add <你的用户名>/social-route-designer
```

**方式二：手动安装**

把本仓库的 `SKILL.md` 放入你的 Agent skills 目录即可：

```bash
# Claude Code
git clone https://github.com/<你的用户名>/social-route-designer.git ~/.claude/skills/social-route-designer

# 其他 Agent（Codex / Cursor / OpenClaw 等）同理，放入对应 skills 目录
```

无需任何依赖和 API key，开箱即用。

## 💬 使用示例

直接对你的 AI 编程助手说：

```
根据小红书高赞内容，帮我设计 3 条杭州一日游主题路线
```

```
验证一下"寺庙祈福 + 茶园徒步"这条路线值不值得做
```

```
把上周调研的南京路线整理成带避坑提示和来源标注的景点数据表
```

## 🔧 工作原理

6 步工作流，完整规则见 [SKILL.md](SKILL.md)：

1. **定义目标与约束** — 用户画像、时间预算、路线数量、差异化维度
2. **证据采集** — 关键词矩阵搜索，跨 ≥2 类平台，每主题 ≥5 篇独立内容
3. **主题聚类** — 按景点共现频次聚类，输出证据计数和落选原因
4. **路线设计** — 单向动线、4–8 节点、每节点一句"为什么在这里"
5. **数据核查** — 双信源原则，新规优先，价格以官方为准
6. **结构化输出** — 路线总览表 / 景点数据表 / 行程时间轴 / 来源清单 / backlog

## ⚠️ 红线

- 不爬取任何平台数据，只用公开网页搜索 + 人工阅读
- 不搬运帖子图文，产出必须是重新组织的结构化数据
- 每条事实性信息必须两个独立信源，至少一个官方渠道

## 📄 License

MIT © [你的名字]
