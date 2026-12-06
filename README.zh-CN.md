# AI 智能体综合推理树与多 AI 自动化生态设计 (v2)

**语言切换：** [English](README.md) | [한국어](README.ko.md) | **简体中文** | [日本語](README.ja.md)

> 一套 100% 去标识化、可直接复用的个人 AI 编程与研究智能体架构模板：将 **Stage 0–4 推理闸门**、**Jev（0% 结构性幻觉专用判别模型）× Z3/SymPy 确定性形式验证**、**精益编程 (`lean-coding`) + 切斯特顿栅栏**、**0% 纯净模型每日审计**、**Settok 直连多 AI 桥接** 以及 **12 项两段式分工定时任务与安全级联归档优化** 融为一体。

---

## 快速导航：各语言三文件拆分版

所有语言版本均采用统一的 **3 文件拆分格式**，便于按需阅读与直接复用：

| 文档 | 用途 | 简体中文 | English | 한국어 | 日本語 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **01. 原始规则模板** | 直接复制粘贴到 `AGENTS.md` 或全局规则（仅保留执行规则、触发开关与硬拦截线） | [ZH](docs/zh-CN/01_raw_rules_template_v2.md) | [EN](docs/en/01_raw_rules_template_v2.md) | [KO](docs/ko/01_원본_규칙_템플릿_v2.md) | [JA](docs/ja/01_raw_rules_template_v2.md) |
| **02. 专家架构设计书** | Stage 0→4 完整 Mermaid 推理树、形式验证优先规则与架构权衡 | [ZH](docs/zh-CN/02_expert_reasoning_tree_v2.md) | [EN](docs/en/02_expert_reasoning_tree_v2.md) | [KO](docs/ko/02_전문가용_통합_사고트리_설계서_v2.md) | [JA](docs/ja/02_expert_reasoning_tree_v2.md) |
| **03. 非专业人士全解版** | 零省略完整解析（约为专家版 2 倍篇幅），逐一拆解所有工具、规则与边界案例 | [ZH](docs/zh-CN/03_easy_deep_reasoning_tree_v2.md) | [EN](docs/en/03_easy_deep_reasoning_tree_v2.md) | [KO](docs/ko/03_비전문가용_완전풀이_통합_사고트리_v2.md) | [JA](docs/ja/03_easy_deep_reasoning_tree_v2.md) |

---

## 核心亮点 (Stage 0 → Stage 4)

1. **Stage 0 — 最高安全边界与四类意图判定**：禁区目录隔离、高危操作事前审批、维持操作系统核心安全防护、外部文本 `<UNTRUSTED>` 隔离，以及 `interview-me` 与 `/grill-me` 分离。
2. **Stage 1 — Jev 前期上下文压缩与 MCP 路由**：利用不生成自由文本、**结构性幻觉为 0%** 的专用判别模型 **Jev**（TypeSafe 官方工作流基准最高 **快 193.6 倍、便宜 444.6 倍**；外部独立实测通常 **快 2–10 倍、便宜 25–75 倍**），在主 LLM 深度推理前压缩多文件相关度 (`jev_map_score`) 与 10–120 条非结构化日志 (`jev_triage_logs`)。
3. **Stage 2 — Jev × Z3/SymPy 混合验证闭环 (`formal > Jev`)**：
   - **组合 B**：自然语言 → Z3/SymPy 翻译 → Jev 三轴翻译审计 (`z3_translation_audit`) → 本地确定性数学证明/反例校验。
   - **组合 A**：审批前五轴计划审计 (`plan_audit`) + 隔离偏见的多方案对比 (`jev_compare`，含 `none_revise`/`insufficient` 逃生选项)。
4. **Stage 3 — 精益实现 (`lean-coding`) 与可回滚执行**：本地 Git `pre`/`post` 快照、7 级决策阶梯、切斯特顿栅栏（不随意删除既有安全守卫）、退出码 0 测试门槛与单次全量复读。
5. **Stage 4 — 12 项两段式定时分工 · 安全归档优化 · 0% 纯净审计 · Settok 多 AI 桥接**：
   - **12 项定时任务分工**：本地专属 3 项 + 两段式协作 6 项（外部 AI 提前 15–25 分钟一轮扫描网页/公告/邮件 → 本地 AI 实机与凭证核对）+ 扩展 3 项（新 IT 组件雷达三重过滤网 · 每周 ON/OFF 盲测对比 · 外部发布与反馈闭环，默认关闭需手动开启）。
   - **安全级联归档 (`deliver_monitor_inbox`)**：白名单保护 (`ALLOWED_ARCHIVE_SIDECAR_IDS`，刻意排除敏感账单/退款监控)、手动 `'0'` 批量清理历史旧会话、以及自动归档保护未读会话同时级联归档上游调研项目 (`cascade_upstream`)。
   - **Settok 直连 HTTP 桥接**：60 秒轮询、三模式参与（`explicit` / `follow_up` / `proactive` 轻量 `flash` 预判并在无需插话时静默 `NO_REPLY`）、`25 轮 / 24h / 跨日 >=4h` 自动会话轮换、`work-op` 进度提示、按房间隔离本地记忆 (`brain.on`)、DPAPI 密钥加密、AI 连续 3 次硬上限、以及 PC/移动端统一在智能体应用窗口审阅文档。
