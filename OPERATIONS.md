# 运营执行手册

> 维护者自用。这份清单能不能活下来，取决于能不能按节奏更新，而不是首发时收了多少条。

---

## 1. 定位

一句话：**我学 Gemini CLI 的过程笔记，沉淀成一份对别人也有用的精选清单。**

范围是 Gemini CLI，不是整个 Gemini API，也不是 Antigravity 全家桶。官方文档写明：2026-06-18 起，非付费和 Google One 用户的 Gemini CLI 被 Antigravity CLI 取代，而且 Gemini CLI 没有为 Gemini 4 Neon 做优化。这个事实要留在 README 里，并链到说出这句话的文档。不要把 Antigravity 的功能写成 Gemini CLI 的功能。

### 竞争现状（2026-12-13 拉的 GitHub API）

| 仓库 | Star | 最后推送 | 许可 |
|---|---|---|---|
| Piebald-AI/awesome-gemini-cli | 763 | 2026-12-12 | CC0-1.0 |
| Piebald-AI/awesome-gemini-cli-extensions | 173 | 2026-12-12 | CC0-1.0 |
| dtunai/awesome-gemini-cli | 35 | 2025-06-26 | CC0-1.0 |

这三个仓库都没有 `README.zh-CN.md`、`README_zh.md`、`README-zh.md`（API 返回 404）。没有检查其他中文文件名。

Piebald 的两份清单昨天还在更新。不能写「这个赛道没人维护」。

### 因此差异化只有这三条，其余都是噪音

1. **亲手用过的一句话。** Piebald 覆盖面更广。这份清单不跟它比条数，只收用过的。
2. **中文 README。** 上面三个仓库没有同名中文 README。双语是固定成本，也是目前能核对到的入口差异。
3. **失效链接趋近于 0。** dtunai 的清单自 2025-06-26 起没有推送。持续删掉死链接，比再堆 50 条有用。

**不追求条目数量。** 首发只有核过的官方文档、两份开放规范和三份竞品清单。社区工具等有使用记录再收。

---

## 2. 周更节奏

固定发布日：**每周日 21:00 前完成并 push。**

| 时段 | 动作 | 耗时 |
|---|---|---|
| 周一~周六 | 学到/用到东西随手记进 `INBOX.md`（本地文件，不入库） | 每次 1~2 分钟 |
| 周日上半场 | 清 INBOX，筛出 3~7 条真值得收的 | 20 分钟 |
| 周日下半场 | 写进 README + README.zh-CN + CHANGELOG | 40 分钟（双语是代价） |
| 周日收尾 | 跑链接校验、commit、push | 15 分钟 |

单周目标：**3~7 条新收录 + 1 条 changelog**。低于 3 条说明这周没学，是预警。官方文档改版可以占掉这一周，但不要用文档改版代替自己的使用记录。

**双语维护是这个方案的固定成本。** 如果某周只来得及更一种语言，更英文版，中文版下周补齐，但不要让差距超过两周。

---

## 3. 信息源

固定巡逻，避免「不知道写什么」：

- **官方一手**：[Release notes](https://geminicli.com/docs/changelogs)（每周必看）、[gemini-cli releases](https://github.com/google-gemini/gemini-cli/releases)、[Discussions](https://github.com/google-gemini/gemini-cli/discussions)、[扩展目录](https://geminicli.com/extensions/browse/)。
- **产品分叉**：打开文档页顶的 Antigravity 提示。非付费用户的路径变了，清单要跟着写清楚，而不是假装 Gemini CLI 仍覆盖所有人。
- **GitHub**：搜 `gemini-cli`，不要搜裸的 `gemini`。后者会把 API、模型和无关项目卷进来。
- **自己的实践**：本周写过的 `GEMINI.md`、配过的 hook、装过的 extension、踩过的坑。
- **横向清单**：上面三个竞品，当补漏用，不照搬。

扫新仓库的一行命令：

```bash
curl -s "https://api.github.com/search/repositories?q=gemini-cli+in:name,description,topics&sort=updated&order=desc&per_page=30" \
  | python3 -c "import sys,json;[print(r['stargazers_count'], r['full_name'], (r.get('description') or '')[:80]) for r in json.load(sys.stdin)['items']]"
```

---

## 4. 周日 SOP

```
1. 打开 INBOX.md（本地暂存，已 gitignore，换机器需自己带）逐条过：这条我真用过吗？对读者有用吗？
   → 是：下一步；否：删掉，不犹豫。
2. 对照 CONTRIBUTING.md 的四条标准过一遍。
3. 归类到 README 对应分区，同步写 README.zh-CN。
4. 格式：- [Name](URL) — 一句话描述。`(标记)`
5. CHANGELOG.md 顶部加本周记录。
6. ./scripts/check-links.sh —— 有 404 当场处理，不留到下周。
7. git commit && push。
8. 可选：本周亮点发一条 X / 即刻。
```

Commit 信息：`chore(weekly): 2026-WXX — 新增 N 条（分区/分区）`

---

## 5. 度量

每月看一次，只盯这四个：

- **连续更新周数**（最重要）。先做到连续 12 周。
- **失效链接占比**。应趋近 0。
- Star 增长斜率（不看绝对值）。
- 外部 PR / Issue 数：有没有人开始共建。

---

## 6. 推广

重心是持续和质量，推广是副产品。

1. **提交到 [sindresorhus/awesome](https://github.com/sindresorhus/awesome) 主索引** —— 需先通过 awesome-lint。Piebald 的清单可能已经占了 Gemini CLI 这个位置。先确认再花时间。
2. **每周亮点社媒化** —— 周更后发一条「本周 Gemini CLI 有什么新东西」。
3. **google-gemini/gemini-cli Discussions** —— 首发时发一次，之后不刷屏。

---

## 7. 退出条件

写下来是为了避免沉没成本谬误。出现以下任一情况，考虑停更或归档：

- 连续 3 周没更 —— 停更就停更，别在 README 里挂着假装活着，直接标注 archived。
- Gemini CLI 被官方目录或 Antigravity 完全接走，这份清单不再帮人做选择。
- 三个月内 star 增长 < 20 且无外部 PR —— 说明双语和「用过才收」没有被需要，重新想定位或者放手。

---

*每季度回顾一次本文档。*
