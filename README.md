<div align="center">

# Murphy Shen

**把混乱的信息世界，压成一台每周自动出刊的知识机器。**

数据科学 → Agent 系统与产品架构

</div>

## 📖 先看效果：一台自动运转的个人信息系统

我不只是搭建 Agent 管道——它在真实运转。每周二 19:00，100X 管道把一周信息蒸馏成一份「知识杂志」并自动发布上线，截图随每周发布同步更新：

[![知识杂志](https://raw.githubusercontent.com/bor799/100x-research-engine/main/%E9%A1%B9%E7%9B%AE%E6%95%88%E6%9E%9C%E5%B1%95%E7%A4%BA/screenshots/index.png)](https://bor799.github.io/100x-research-engine/)

| 栏目 | 频率 | 在线阅读 |
| --- | --- | --- |
| 每日短讯 | 每个工作日 | [四条线快讯雷达 →](https://bor799.github.io/100x-research-engine/%E6%AF%8F%E6%97%A5%E7%9F%AD%E8%AE%AF/) |
| 知识萃取周刊 | 每周二 | [一周高增量内容深度蒸馏 →](https://bor799.github.io/100x-research-engine/%E7%9F%A5%E8%AF%86%E8%90%83%E5%8F%96/) |
| 深读特刊 | 不定期 | [单主题深读 →](https://bor799.github.io/100x-research-engine/%E6%B7%B1%E8%AF%BB/) |

**[→ 打开杂志首页](https://bor799.github.io/100x-research-engine/)**（47 期存档，持续增加）· ![last commit](https://img.shields.io/github/last-commit/bor799/100x-research-engine)

### 它是怎么运转的

```text
70+ 信息源 → 获取去重 → LLM 评分萃取 → Durable Queue → 自动成刊 → 每周发布
```

- **[100x-research-engine](https://github.com/bor799/100x-research-engine)** — 引擎层：多源获取、增量评分、萃取、队列与可追踪交付（在线杂志即其 demo）
- **[reclaim-feed](https://github.com/bor799/reclaim-feed)** — 阅读层：萃取结果的阅读、批注与再生产工作台
- **[agentic-investment-harness](https://github.com/bor799/agentic-investment-harness)** — 同套方法在投资研究上的延伸：人类权威优先的投资 Agent 框架

*其余实验（耐力运动分析、徒步推荐等）见仓库列表。*

## 网球训练复盘

[网球训练复盘 Skill](https://github.com/bor799/tennis-practice-skill) · 用原片分析正手和双反，交付离线 HTML 与原声高光。
