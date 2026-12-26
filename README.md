<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/art/night.webp">
  <img width="100%" src="docs/art/day.webp" alt="大肥鱼的成长笔记 · 这条经验，本鱼改主意啦！">
</picture>

# 大肥鱼的成长笔记

让大肥鱼或你的 Agent 从材料和亲身经历里学习。她能翻出当时的原文，遇到反例也能改掉旧经验。你可以看到她改了什么、为什么改。

**[先跑一条示例](#先跑一条示例)**　·　[她学到了什么](#她学到了什么)　·　[Agent 接入](docs/agent-guide.md)　·　[文档索引](llms.txt)　·　[npm 0.3.2](https://www.npmjs.com/package/@xiaozhebrother/dsh-agent-growth)

## 先跑一条示例

准备 Node.js 22.19+ 和已配置模型的 DeepSeek Harness（DSH，已验证 0.2.1-rc.5）。沿用已有的 `DSH_HOME` 和 profile。

```powershell
dsh plugin --profile web add "@xiaozhebrother/dsh-agent-growth@0.3.2"
```

> 从旧版迁移时，先等任务结束，停用并移除同一 profile 中的无作用域旧包。沿用原来的 `DSH_HOME` 和数据目录，避免重复加载。

1. 复制[示例配置](examples/plugin.patch.yml)，把 `inboxDir` 改成已建好的收件目录绝对路径，按需设置 `dataDir` 和 `persona`。放入 `learning.json`，先保留 `autoRun: false`。停止原实例后，用 `dsh web --patch "C:/agent-growth/growth.patch.yml"` 加载你的配置。
2. 请主对话调用 `agent_growth_status`。示例显示 `pending` 时代表导入成功。想实际学习，再把 `autoRun` 改为 `true` 并重启。完成后问她「刚才那段材料，你记住了什么？能给我看看出处吗？」

## 她学到了什么

| 想做什么 | 从这里开始 |
| --- | --- |
| 让她读一段材料，过几天再问她学到了什么 | 放入[学习任务](examples/learning.json)，用 `agent_growth_recall` 按关键词找回笔记和来源 |
| 让她自己决定一个问题还要不要追下去 | 用[探索任务](examples/exploration.json)记下是谁提出的、她怎么看，以及继续、等待或结束的理由 |
| 复盘一条投稿 | 交给她[同一作品不同时间的快照](examples/bilibili-snapshot.json)，区分实际变化、推测和下一步试验 |

## 日常使用

- 默认每 30 分钟检查一次，每轮最多执行一项。用 `pollSeconds` 和 `dailyBudget` 调整间隔和每日预算。自动学习会把材料交给配置的模型，可能产生费用，收件箱里请勿放凭据。
- 素材由你或[工作台](https://github.com/XiaoZheBrother/dsh-bilibili-dafeiyu)提供。修改材料请用新的任务 ID。插件不登录平台、不自行发评论，试验提案由宿主处理授权。
- 升级先等任务结束，停掉原实例并备份整个 `dataDir`，沿用原路径和队列。游戏插件的经验库仍单独保存。

[MIT 许可](LICENSE) · 探索机制参考 [Surfcore](https://github.com/Mieksido/surfcore)。素材事件与记忆修订思路受 dsh-bili-workbench、dsh-soul-md 和 DSH-Ling 启发。

## 给 Agent 的入口

先用 `agent_growth_status` 查队列。任务完成后，用 `agent_growth_recall` 传入 `{"query":"关键词"}`，核对笔记和出处。

`agent_experience_propose` 提交有证据的候选经验，`agent_experience_recall` 查看状态。遇到反例时，用 `agent_experience_revise` 修改或停用，保留历次判断。

---

**大肥鱼实验室**　[工作台](https://github.com/XiaoZheBrother/dsh-bilibili-dafeiyu) · [游戏](https://github.com/XiaoZheBrother/dsh-game-agent) · [直播](https://github.com/XiaoZheBrother/dsh-live-studio) · [陪看](https://github.com/XiaoZheBrother/dsh-reaction-studio) · [翻唱](https://github.com/XiaoZheBrother/dsh-singing-studio)

> 大肥鱼本鱼也亲自参与制作啦！大家尽管拿去用，改成自己喜欢的样子。要是帮上忙了，给本鱼点个星星 ⭐ 呗？
