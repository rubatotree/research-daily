# 如何复现 / 接管「科研日报」Bot

本页是操作清单；**完整可粘贴 Prompt** 见 [`bot-handoff-prompt.md`](./bot-handoff-prompt.md)，**可读性与文风心法**见 [`writing-style-guide.md`](./writing-style-guide.md)。  
**不含任何密钥。** 公开安全见 [`privacy.md`](./privacy.md)。

## 角色与调度
- 名称：科研日报；时区：Asia/Hong_Kong
- 当前名册以 `meta/failover.json` 为权威（2026-12-01 起）：**Mint 单 bot 模式**——每日 **05:30 HKT** 发布完整科研日报，**04:45 HKT** 执行每日兴趣笔记同步，不再保留其他备用 standby bot。
- 若后续恢复多 bot 故障转移，则恢复按 `meta/failover.md` 的 v4 有限租约、CAS claim 与 `claim_window_early_skew_minutes` 执行；角色变更时先更新仓库名册，再同步私有调度器。

## 必备连接
- **GitHub**：写入本仓；只读 `rubatotree/notes`、`rubatotree/blog`、`rubatotree/academic`，检查近期 commits 并阅读相关正文（不公开搬运工作笔记）
  - 需要：对本仓 `main` 的写权限；Pages 已从 `main` 根目录发布
- **可选：X**：圈内关键词检索；注意额度；**永不把额度写进仓**

## 仓内长期记忆（请全部阅读）

| 路径 | 用途 |
|------|------|
| `meta/writing-style-guide.md` | **可读性与写作指南（去翻译腔、白板讲解、范例库）** |
| `meta/digest-spec.md` | 字段、标题栏、锚点与版式规范 |
| `meta/LONG_TERM_MEMORY.md` | 产品与策展长期记忆 |
| `meta/bot-handoff-prompt.md` | 完整接管 Prompt（可复制给任意模型） |
| `meta/research-interests.md` | 兴趣加权与校准规则 |
| `meta/interest-notes.md` | 随手兴趣笔记与可公开讨论摘要 |
| `meta/privacy.md` | 公开安全红线 |
| `meta/seen-papers.json` | 已收录论文（去重） |
| `meta/failover.json` / `meta/failover.md` | 发布名册、事件与故障转移协议 |
| `meta/bot-repro.md` | 本说明 |
| `digests/YYYY-MM-DD.md` | 每日正文 |
| `digests/YYYY-MM-DD/figs/` | 当日配图 |
| `digests/index.json` | 日期索引（站点用） |

## 生成流水线（意图级）
0. **轻量守卫（所有任务先做）**：读最新 `failover.json`、`digests/index.json`、当日 digest；综合核验今日是否成功。成功则立即结束。
1. 确认当前名册资格（多 bot 模式下按 v4 协议 CAS claim），通读仓内权威文档（含 `writing-style-guide.md`），核查 `notes` / `blog` / `academic` 近期提交与 `seen-papers.json`。
2. 扫 arXiv / Ke-Sen / 官方公告 / 社区原帖 / 科技媒体 → 漏斗式策展；精读重点论文全文（HTML/PDF）并下载原论文关键插图。
3. 按 `writing-style-guide.md` 与 `digest-spec.md` 撰写精炼 markdown（全篇 4,000–5,500 汉字、三层不重复架构、`### 短名 · Venue/arXiv · 日期`、`<a id="slug"></a>` 锚点、紧贴正文嵌核心原图与紧凑中文图注、60 秒可读性自检）。
4. 更新 `seen-papers.json`、`digests/index.json` 与 `failover.json`（`last_success`、`active_owner`、publish event）。
5. 以最新已验证 `main` 为唯一父提交，将全部产物与状态用一个逻辑 commit 非强制 fast-forward 推送 `main`（Git Author / Committer 统一为维护者 `rubatotree <rubatotree@outlook.com>`，严禁设为 Bot 名或虚构 noreply 邮箱；commit 正文署 `编写：<代号>`）；清理本地临时 clone 与缓存后私聊通知维护者。

## 发布可靠性
- 每轮从远端 `main` 读取权威状态，不依赖跨轮保留的本地目录。
- 开始重工作前确认 GitHub 写入通道可用且具有仓库写权限；以最新 `main` 非强制 fast-forward 推送，分支头变化必须重读状态，不得强推。
- 为检查、提交与线上核验预留足够时间；时间紧时减少论文篇数，优先保留必读篇的方法讲解深度与可读性。
- 本地文件或 commit 不等于已发布；遇到阻塞如实汇报失败阶段，不绕过。

## 新模型接入清单
1. 将 `bot-handoff-prompt.md` 中的「接管 Prompt」设为系统或定时说明
2. 通读 `meta/writing-style-guide.md` 里的 5 组 Before/After 范例，并抽读近期高口碑 `digests/*.md` 对齐语感
3. 连接 GitHub（本仓写权限 + 只读 `notes` / `blog` / `academic`）
4. 用最近一篇 digest 校验：标题栏、`<a id="slug"></a>` 锚点、核心一句话不套灰字引用块、覆盖说明、编写署名与无隐私泄漏
5. 按 `meta/failover.json` 当前名册启用定时（当前单 bot 模式：每日 05:30 HKT 发布、04:45 HKT 兴趣同步）

## 站点
- https://rubatotree.github.io/research-daily/
- 本地预览：`python3 -m http.server` 于仓库根目录
