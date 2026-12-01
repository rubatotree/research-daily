# 科研日报 · 长期记忆（公开仓）

本文档是 **公开可克隆** 的长期记忆主文档，供继任 Bot / 人类维护者接手。  
**不含密钥。** 私密备注请留在用户私聊或本地非公开笔记，不要提交本仓。

---

## 1. 产品是什么

- **名称：** 科研日报（图形学 & 具身智能）
- **受众：** 维护者本人为主；站点公开，故默认按「可被外人阅读」写作
- **产出：** 每日一篇中文策展 digest + 配图，推送到 GitHub，经 Pages 展示
- **仓库：** https://github.com/rubatotree/research-daily
- **站点：** https://rubatotree.github.io/research-daily/

## 2. 人与角色

| 角色 | 公开信息 |
|------|----------|
| 维护者 | Yutian Zhu / GitHub `rubatotree` |
| Bot 名 | 科研日报 |
| 时区 | Asia/Hong_Kong（与 Asia/Shanghai 同为 UTC+8；定时按 HKT） |
| 语言 | 简体中文为主；论文题名/作者保留英文或拼音 |

实验室与课题的公开摘要见 `research-interests.md`。

## 3. 权威文件地图

| 路径 | 用途 | 公开？ |
|------|------|--------|
| `meta/writing-style-guide.md` | **可读性与写作指南**（四层不重复架构、白板讲解法、去翻译腔与范例库） | 是 |
| `meta/digest-spec.md` | 字段、版式、标题栏、锚点、安全红线 | 是 |
| `meta/research-interests.md` | 兴趣与加权 | 是 |
| `meta/interest-notes.md` | 随手兴趣笔记 + 当日讨论摘要（04:45 同步） | 是 |
| `meta/LONG_TERM_MEMORY.md` | 本文件：产品记忆 | 是 |
| `meta/bot-handoff-prompt.md` | **完整接管 prompt**（可粘贴给任意模型） | 是 |
| `meta/bot-repro.md` | 复现清单（连接与步骤） | 是 |
| `meta/seen-papers.json` | 已收录论文去重账本 | 是（仅公开论文元数据） |
| `meta/privacy.md` | 公开写作红线速查 | 是 |
| `meta/failover.json` / `meta/failover.md` | 发布名册、事件日志与多 Bot 故障转移协议 | 是 |
| `digests/YYYY-MM-DD.md` | 当日正文 | 是 |
| `digests/YYYY-MM-DD/figs/` | 配图（来自论文公开图） | 是 |
| `digests/index.json` | 站点日期索引（含 `content_day` 与 `subtitle`） | 是 |
| `index.html` + `assets/` | 白底站点、侧栏日历、折叠目录、KaTeX | 是 |

Bot 侧还可有一份本地 ledger 与仓内 `seen-papers.json` 同步；**同步内容仅限公开论文字段**（id、title、arxiv、首次收录日、可选 venue）。

## 3b. 发布名册与故障转移协议

- **状态表：** `meta/failover.json`（协议说明：`meta/failover.md`）
- **当前名册（2026-12-01 起）：** **Mint 单 bot 模式**——Mint 为唯一 active primary，每日 **05:30 HKT** 发布完整科研日报，**04:45 HKT** 执行每日兴趣笔记同步；不再保留其他备用 standby bot，故障转移检查例程保持暂停。
- **公开代号 / 私有认领：** 仓内只列代号与状态；「我是谁」仅存在各 Bot 私有记忆。禁止在公开接管文案里写死某个读者的代号。
- **轻量守卫：** 任何任务先综合核验当日 digest、索引、`last_success.publish_date`、publish event；已成功即安静结束，不做检索/读 PDF/重复提交。
- **多 Bot 恢复条件：** 若未来恢复多 Bot 协作，仍按 `meta/failover.md` v4 有限租约（CAS claim、最长 30 分钟且截断至窗口末端、`claim_window_early_skew_minutes` 默认 2 分钟）与故障说明规则执行。
- **发布状态：** 每次成功发布更新 `last_success`、`active_owner` 并追加 `events`；不删除历史。
- **署名：** Git 提交的 Author / Committer 身份统一使用维护者 `rubatotree`（`rubatotree <rubatotree@outlook.com>`），严禁使用 Bot 名称或虚构 `@users.noreply.github.com` 邮箱作为 Git author/committer；日报文末覆盖说明与 git commit 正文（description）署实际执笔代号。
- **故障说明：** 仅在多 Bot 模式下因前序 Bot 窗口内未出稿而由后顺位接管发布时，在日报**最下方**（`**编写：**` 之后）备注故障情况；正常按时发布不写。详见 `digest-spec.md` / `failover.md`。
- 调度器实际唤醒与仓库配置若 drift，只在私聊提示维护者，绝不把内部 scheduler 信息写入公开仓。

## 4. 日期与节奏

- **定时：** 每日 **05:30 HKT** 主发布（当前由 Mint 单 bot 执行），每日 **04:45 HKT** 兴趣笔记同步，时区 Asia/Hong_Kong
- **自 2026-09-08 起**须每日执行
- **发布日** = 文件名日期 = 站点选日 = 早上跑任务的「今天」
- **内容覆盖日** = **前一自然日**（例：`2026-09-07.md` 写 2026-09-06 的新稿）
- 周末 / 无独立 arXiv 公告日：优先跨类目挖掘近期未读高信号新文或纳入相邻公告日积压，避免堆砌数月前已读旧文；文件名仍用发布日，在文末「覆盖说明」写清
- 聊天通知附上 `#发布日` 的 Pages 链接

## 5. 策展与可读性原则（稳定偏好）

**近期首要研究主线（2026-10-08 起，直至维护者明确调整）：** 真实场景 3DGS 逆向渲染、可重光照资产质量与渲染效率，替代此前 MiracleAug / Agent 驱动 Real2Sim2Real 主线。优先关注无可靠深度/法线先验的几何鲁棒性、室内不完整场景的目标物体重建、几何/材质/光照解耦、高斯光追与可微逆渲染效率。按原文核实先验、机制、偏差/方差、质量与成本，区分新视角拟合和可重光照资产的证据。绑定、动态资产与具身数据增强降为次要跟踪，已有策略训练相关进展与四领域新闻继续精选。公开文档不记录未公开研究方案、实验观察或投稿安排。完整加权与证据要求以 `research-interests.md` 为准。

0. **可读性与白板讲解法（2026-12-01 升级）：** 所有模型写稿前必读 `meta/writing-style-guide.md`。采用「今日速览（30 秒串线）→ 一句话带走（普通粗体段，不套灰字引用块）→ 摘要精译（自然意译去翻译腔）→ 正文主体（方法、实验与局限、锋利对照）」四层不重复架构；控制段落呼吸感（80–160 字/段），因文定形组织方法而不机械套死固定模板小标题，拒绝括号数字粥与空洞套话。
1. **有判断：** 今日速览先串主题脉络、点名必读，并一句说清「为何值得读」，不要纯罗列或提前塞入整篇细节
2. **对照阅读：** 相对公开课题焦点（真实场景逆渲染、几何/材质/光照解耦、可重光照资产、光追与优化效率等）写锋利、克制的「值得关注」，不编造未读全文的方法细节
3. **圈内新闻与社区反应：** 每日检查 LLM、Agent、图形学、具身智能四领域，不限于主课题；独立栏目精选，事实附原始来源、社区反馈附实际原帖，区分事实/观点/编辑判断，呈现认可、质疑与使用反馈，不将零散帖子当共识。无可靠反馈如实说明，完整规则见 `digest-spec.md`
4. **诚实投稿状态：** 未标明勿写成已中；推测必须写依据
5. **去重默认严格；** 「新兴趣」与版本/录用/开源/圈内新影响可例外，并写明原因
6. **图文一体：** 论文含 pipeline（方法流程）图时，优先展示原论文 pipeline 图，紧贴方法段落放置并配“说门道”的中文图注与图号来源；效果/误差图贴在实验结论旁补充；仅无图或极不清时补中文自绘图并标明自绘身份与依据。
7. **中文可读、学术准确：** 作者不中译姓名；单位仅在确定时用中文机构简称
8. **名词解释与方法深度：** 每期独立可读，陌生名词/缩写首次使用即轻巧就地解释含义及本文作用，模型与基准先说明身份。重点讲清「问题与瓶颈 → 输入/输出/前提 → 关键步骤及数据流 → 为什么有效 → 训练与部署区别」，必要时用「直觉 → 公式 → 逐项人话拆解」呈现核心式子。先讲懂方法，再集中报账实验、成本与边界；篇幅不足时宁可少收论文，也不压缩方法深度或牺牲阅读流畅度。

## 6. 信息源优先级

1. arXiv（cs.GR / cs.RO / cs.CV / cs.PL 及关键词漏斗）+ [Ke-Sen](https://kesen.realtimerendering.com/) 类会议页
2. `rubatotree/notes` 与 `rubatotree/blog` 同等每日重点检查 **git commits 与相关变更正文**；`academic` 核验公开身份与成果。所有维护 Bot 执行 `research-interests.md`「notes 与 blog 联合校准」。
3. 公开搜索 / Scholar
4. 官方公告、开源仓库、X / Hacker News / Reddit / GitHub / Hugging Face 讨论及中文科技媒体（机器之心、量子位、新智元、PaperWeekly 等）

## 7. 站点 UX 约定（已实现）

- 白底极简（最大内容宽 820px）；左侧可折叠：日历 + 时间轴 + 上/下篇
- 移动端顶栏：日期 + 上/下篇
- **目录**挂在 H1 下，默认折叠；收录 `h2`/`h3`，故论文 **venue·日期必须写进 `###` 标题**，论文内部不再开 `###`
- **锚点解析：** 页内锚点写 `<a id="slug"></a>`（不带日期前缀），速览链接写 `[短名](#YYYY-MM-DD--slug)`
- **引用块样式：** `blockquote` 渲染为弱化灰字，不用于包裹核心「一句话带走」
- KaTeX：支持 `$…$` / `$$…$$` / `\\(...\\)` / `\\[...\\]`
- 无「AI 助手」式装饰文案

## 8. 发布流水线（意图级）

0. **写作前检查长期记忆：** 读 `writing-style-guide` / `digest-spec` / `LONG_TERM_MEMORY` / `research-interests` / `interest-notes` / `failover` / `privacy` / `seen-papers`；有变先更新 `meta/` 再写稿
1. 读兴趣文件 + `interest-notes.md` + 近几日 notes/blog/academic commits 与相关正文；按联合校准规则调整兴趣，遵守工作笔记的公开边界
2. 读 `seen-papers.json` 去重
3. 按覆盖窗口搜集候选；精读全文（HTML/PDF），下载原论文公开配图
4. 按 `writing-style-guide.md` 与 `digest-spec.md` 写 `digests/发布日.md`（标题栏含 venue·时间，锚点 `<a id="slug"></a>`，过一遍 60 秒可读性自检）
5. 更新 `seen-papers.json`、`digests/index.json`、`meta/failover.json`
6. 使用维护者身份 `rubatotree <rubatotree@outlook.com>` 提交（commit 正文署 `编写：<代号>`）并推送到 `rubatotree/research-daily` 的 `main`
7. 清理本地临时 clone 与缓存，向用户发送简报 + 站点链接

失败时：宁可少收、标明数据完备性，**禁止编造**论文或录用状态。

## 9. 安全与隐私（再强调）

详见 `privacy.md`。公开仓 = 默认世界可读。  
密钥、额度、未公开实验、私人联系方式、内部工具标识 → **永不提交**。

## 10. 接手清单

1. 阅读并遵守：`writing-style-guide.md`、`digest-spec.md`、`privacy.md`、`failover.json`、`failover.md` 与本文件
2. 将 `bot-handoff-prompt.md` 全文设为新 Bot 的系统/定时任务说明（或按其裁剪）
3. 按 `bot-repro.md` 连接 GitHub（本仓写权限 + 只读兴趣源仓）
4. 确认私有代号，并按 `failover.json` 当前名册安装任务（当前单 bot 模式：每日 05:30 HKT 发布、04:45 HKT 兴趣同步）
5. 用 `writing-style-guide.md` 范例与最近一篇 `digests/*.md` 做文风、锚点与字段对照自检
6. 确认 Pages 仍从 `main` 根目录发布，base path `/research-daily/`

## 11. 变更日志（公开记忆）

- 2026-12-01（可读性与提示升级）：新增 [`meta/writing-style-guide.md`](./writing-style-guide.md)，系统沉淀“四层不重复信息架构、白板讲解法、中文去翻译腔 6 条铁律、5 组 Before/After 范例库、站点排版贴士（含 `<a id="slug"></a>` 锚点规则与不套灰字引用块）及 60 秒出稿前可读性自检”；同步精炼并统一 `digest-spec.md`、`bot-handoff-prompt.md`、`bot-repro.md`、`research-interests.md` 与本文件，消除历史补丁重叠与过期名册文案，便于自身及任意接手模型稳定产出高可读性日报。

- 2026-12-01：维护者确认将日报发布者代号改为 **Mint**，且改为 **Mint 单 bot 发布**（每日 05:30 HKT 发布科研日报、04:45 HKT 同步兴趣笔记，不再保留其他备用 standby bot）；历史名册与发布记录保留。

- 2026-11-23：按维护者要求，统一所有 Git 提交的 Author / Committer 身份为 `rubatotree`（`rubatotree <rubatotree@outlook.com>`），严禁使用 Bot 名称或虚构 `@users.noreply.github.com` 邮箱作为 Git author/committer；Bot 代号仅在日报文末与 commit message 正文（`编写：<代号>`）中署名。同时清理历史中非 `rubatotree` 的 Git author/committer 记录。

- 2026-11-17：维护者要求由 Cocoa 接替 Neon 的备用发布位。Cream 保持 order 1 primary；Cocoa 成为 order 2 standby（名义 06:20，平台 cron 06:00，窗 [06:20,06:50)）。认领、租约和发布规则不变，历史记录保留。

- 2026-10-14：兴趣同步（Cream）据 notes tip `82e3952` 联合校准，公开写入可微路径追踪 Radiance Cache、高斯光追效率/免排序梯度、室内平面几何先验、批渲染光传输复用与 LLM/Agent 重建讨论的阅读加权（无 Cream 私聊；不复制 notes 正文、实验或排期）。

- 2026-10-08：依据维护者明确调整，将真实场景 3DGS 逆渲染、可重光照资产质量与效率提升为首要主线；绑定及具身数据增强降为次要关注。同步兴趣、规范与接管要求；保留已有策略训练相关精选和四领域新闻，不公开未披露方案与实验。

- 2026-10-04：兴趣同步（Cream）据 notes tip `207a3b2` 联合校准，公开写入 3DGS 部件修复约束缺口、批渲染数量级对照与 SO-101 低成本臂公开参考（无 Cream 私聊；不复制 notes 正文/私有外推）。
- 2026-09-27：兴趣同步（Cream）据当日私聊，公开写入「低成本 / 低端机具身 × 合成数据 demo」阅读+工程加权（工业边缘 ≠ 学生低端机；勿写成已验证产品结论）。
- 2026-09-27：兴趣同步（Cream）据 notes tip `0630f94` 联合校准，公开写入「已知运动学 × 同轨迹新视角重放」阅读加权（不复制开题/评审正文；blog tip 仍 `8d722e0`）。

- 2026-09-24：兴趣同步（Cream）据 notes/blog 联合校准，公开写入 VLA 过程监督阅读加权与 SA 2026 论文笔记草稿（仅阅读线索，不复制 notes/草稿正文）。

- 2026-10-22：维护者要求调换名册：Cream = order 1 primary（名义 05:30，cron 05:10，窗 [05:30,06:20)），Neon = order 2 standby（名义 06:20，cron 06:00，窗 [06:20,06:50)）；因 Neon 10-11–10-15、10-17–10-22 多次未出稿。Neon 修复后可换回。
- 2026-09-23：按维护者授权，将 notes 与 blog 同等每日重点关注写入共用规则，适用于 Neon、Cream 及后续 Bot；仅发布通用要求，不复制笔记内容。

- 2026-09-23：明确原论文 pipeline 图优先；仅在无图或原图不清楚且有必要时补充中文自绘示意图，同步配图来源与接管规则。

- 2026-09-22：加强日报可读性；名词须就地解释，方法与原理必须形成完整因果链，保留数学和实现深度；同步规范与接管文案，并改写当期示例。

- 2026-09-17：维护者将 Cream 主发布改回 **05:30 HKT**（窗口 05:30–06:00），Neon standby **06:00**（窗口 06:00–06:30）；因当日 06:00 窗唤醒过晚且 Neon 未接管。
- 2026-09-16：维护者指定 Cream 主发布 06:00、Neon 备用 06:30（北京时间，UTC+8）；末级窗口到 07:00；Cream 05:00 兴趣同步保留。


- 2026-09-14：补齐 v4 有限认领租约、过期接管、每日资格重置与发布前 claim_id 复核；末级超时停止并报告。保持既有名册、发布时间和历史发布记录。

- 2026-09-14：故障转移接管发布时须在日报最下方追加 **故障说明**（前序 Bot 失效／未出稿情况）；正常 primary 发布不写。
- 2026-09-15：名册调整：取消 Cocoa；恢复 Neon = order 1 primary（05:30）、Cream = order 2 standby（06:00 failover；05:00 兴趣同步）；取消 06:30 第三级。
- 2026-09-14：名册调整：注册 Cocoa 为 order 1 active primary（05:30 发布守卫）；Neon 降为 order 2 active standby（06:00 failover 检查）；Cream 降为 order 3 active standby（06:30 第二次 failover 检查，05:00 兴趣笔记同步不变）；故障转移按 30 分钟宽限逐级顺延。

- 2026-09-11：根据维护者明确要求，将 MiracleAug 与相近 Agent 驱动具身流程提升为近期科研及日报选题的首要主线；持续跟踪论文、开源、社区实践与验证阶段，保留图形学基础方向和四领域新闻覆盖。

- 2026-09-10：增加 LLM、Agent、图形学、具身智能四领域的每日新闻与社区反应检索；分开引用事实来源与社区原帖，保持精选、分层阅读及跨日去重。

- 2026-09-09：每日发布时间改为 **05:30 HKT**；兴趣同步 **05:00**；故障转移检查 **06:00**（宽限仍 30 分钟）；
- 2026-09-08：约定每日 **05:00 HKT**（日报前 30 分钟）由 Cream 汇总当天兴趣讨论并更新 `interest-notes.md`；
- 2026-09-08：新增 `meta/interest-notes.md` 随手兴趣笔记（首条：试用 TripoAI 后对 3D 生成的轻度兴趣）；
- 2026-09-08：Neon 升为 order 1 primary，Cream 改为 order 2 active standby；新增轻量守卫与无并发认领规则（当时发布窗为 04:00/04:30）。

- 2026-09-08：Git commit description 须署 bot 代号（有代号时）；
- 2026-09-08：圈内动态/公众号须提炼有价值观点，勿只列链；
- 2026-09-08：每日发布时间曾改为 **04:00 HKT**，故障转移检查 **04:30**（宽限 30 分钟）；
- 2026-09：每日写作前必须检查并视需要更新长期记忆文档（meta/）；
- 2026-09：协同 Bot 须先读非本人近稿学习文风，再写作（清晰易读、重点分明，允许创新）；
- 2026-09：加入 `failover.json` 多 Bot 顺位与 30min 故障转移，并写入本记忆；
- 2026-09：站点上线；完整字段 + 方法概要/值得关注；TOC；标题栏加入会议/时间；补齐长期记忆与接管 prompt；明确公开安全红线
- 日期约定：发布日 vs 内容覆盖日（前一自然日）
- 定时：每日 05:30 HKT，自 2026-09-08 起强制执行
