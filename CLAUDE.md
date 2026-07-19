# Mindmap 项目 Claude Code 配置

## 自动新闻更新 Routine

本项目使用定时 Routine 为 aiScore ≥ 86 的公司更新最近 24 小时的重大动态。

### ⚠️ 关键规则

**新闻数据文件是 `app/data/news.json`，不是 `companies.json`。**
- `companies.json`：完整公司资料（体积 1.4MB），**不要修改、不要 git push**
- `news.json`：自动更新的新闻快照（< 50 KB），**每次 Routine 只操作此文件**
- `companies.ts`：服务端启动时自动将两者合并，无需手动处理

**推送方式：MCP 工具，不要 git push。**
CCR 环境的 GitHub token 是只读的，`git push` 会 403。
必须通过 `mcp__github__push_files` 将 `news.json` 推送到 main 分支。

---

### 执行步骤

#### 第一步：获取当前 news.json

使用 `mcp__github__get_file_contents` 获取远程最新内容：
- owner: `ZennyXai`
- repo: `Mindmap`
- path: `app/data/news.json`
- ref: `refs/heads/main`

返回的 `content` 是 base64 编码，解码后得到 JSON；记录返回的 `sha`（更新文件时需要）。

#### 第二步：搜索新闻

为每家 aiScore ≥ 86 的公司（见 `app/data/companies.json` 中 `aiScore` 字段）搜索过去 24 小时内的重大新闻事件，过滤标准：
- 财报（earnings）
- 融资 / 估值变动
- 收购 / IPO
- 重大产品发布
- 大额合同 / 政府采购

每家公司最多选取 **1-2 条**最重要事件，避免信息冗余。

#### 第三步：更新 news.json

在内存中对解码后的 JSON 对象进行修改：

```js
// 伪代码示意
for (const { companyId, entry } of newEntries) {
  const existing = newsJson[companyId] ?? [];
  // 去重：标题去空格后完全匹配
  const isDup = existing.some(n => n.title.replace(/\s+/g,'') === entry.title.replace(/\s+/g,''));
  if (isDup) continue;
  newsJson[companyId] = [entry, ...existing]
    .sort((a, b) => (b.date ?? '').localeCompare(a.date ?? ''))
    .slice(0, 4); // 每家公司最多保留 4 条
}
```

字段格式要求：
- `title`：≤ 45 个字符（含标点），超出必须精简
- `date`：`YYYY-MM-DD` 格式（无时间部分）
- `category`：从 `财报` / `产品` / `重大` / `业务` / `合同` / `进展` 中选一
- `summary`：40–90 个字符，简洁陈述核心事实
- `url`：原文链接（可选）

#### 第四步：通过 MCP 推送

使用 `mcp__github__push_files` 将更新后的 `news.json` 推送到 main：

```
owner: ZennyXai
repo: Mindmap
branch: main
files: [{ path: "app/data/news.json", content: <JSON字符串> }]
commit_message: "chore(news): 自动更新公司动态 <YYYY-MM-DD>"
```

**news.json 大小限制**：每家公司最多 4 条、字段精简，文件长期维持在 30-60 KB 以内，适合 MCP 推送。

推送成功后，Vercel 会自动触发构建部署（约 2-3 分钟），新闻即对外可见。

#### 第五步：发送通知

推送成功后，使用 `PushNotification` 工具通知用户：
- 成功：列出本次新增条目数和涉及公司
- 无新闻：不发送通知（静默通过）
- 失败：发送错误摘要

---

### 注意事项

1. **不要操作 companies.json**：无论是读后写、追加还是 git add，都不要碰它。
2. **不要 git push**：CCR token 只读，会 403，必须用 MCP 工具。
3. **不要创建分支**：直接推 main，一次性提交。
4. **repo 名称用 `Mindmap`**（首字母大写，与 GitHub URL 一致）。
