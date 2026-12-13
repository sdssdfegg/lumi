# Lumi 微光｜技术决策建议与风险清单

> 调研编号：TECHNICAL-SOLUTION-RESEARCH-01  
> 调研日期：2026-12-13  
> 指定产品基线：`88c4829e5b56fe76d740a3feaacf0c03b7960a4a`（`docs/product-architecture-boundary-clarification`）  
> 指定产品基线：`88c4829e5b56fe76d740a3feaacf0c03b7960a4a`  
> 状态：负责人待审核；本文不构成已批准技术冻结。

## 1. 最终推荐方案

### 1.1 首选架构

**Tauri 2 stable + React + TypeScript + Radix Primitives / 选择性 shadcn/ui + Rust Domain Services + SQLite/SQLx + 本地文件资源仓库 + Lumi 自有事件/outbox + 服务端 AI Gateway（Vercel AI SDK + Zod）+ Rive React + Vitest/Rust tests/WebdriverIO/Playwright/GitHub Actions。**

这是本调研的明确首选，不是让负责人在多个平行方案中自行猜测。

### 1.2 方案理由

1. **Windows 桌面与资源效率**：Tauri 2 使用 WebView2，避免每个客户端再打包一份完整 Chromium；更符合 Lumi 面向普通家庭 Windows 设备、长时间运行和本地媒体交互的目标。
2. **权限边界**：Rust 服务层和 Tauri capabilities 能把文件、数据库、系统 API 放在受控边界之后；React renderer 不应直接拥有数据库或系统级权限。
3. **本地优先**：SQLite 可在无网络情况下保存学习过程和证据；SQLx migrations 使数据升级有版本记录。
4. **业务规则可控**：Lumi 自己实现身份、授权、课程目标、题目有效性、答案依据、评分规则、证据有效性和掌握状态，不依赖模型或同步框架决定。
5. **未来同步可扩展**：本地事件/outbox 可先独立运行，未来服务端验证幂等事件并按学习者/授权同步，不必在首发就押注某个同步 SaaS。
6. **多模型接入**：AI SDK 可减少供应商协议适配和流式输出重复工作；Zod 验证结构；权限由 Lumi 的 AI Gateway 和 Permission Broker 管理。
7. **角色表现**：Rive runtime 适合有状态机的咩咩角色，SVG/CSS 处理轻量微交互。
8. **验证闭环**：Vitest、Rust tests、WebdriverIO/Tauri 和 Windows 真机验收分层，避免把 Web 测试误当桌面验收。

## 2. 首发最小技术栈

| 层 | 建议技术 | 负责边界 | 不应发生 |
|---|---|---|---|
| Windows 壳 | Tauri 2 stable | 窗口、生命周期、系统能力、更新入口 | 业务规则散落在插件配置 |
| UI | React + TypeScript | 儿童探索界面、家长界面、状态呈现 | UI 自己裁决权限/掌握 |
| UI 原语 | Radix + 选择性 shadcn 组件源码 | 无障碍交互、弹层、菜单等 | 多套组件库无边界混搭 |
| 本地服务 | Rust commands + domain services | 身份、授权、教学规则、文件和数据库访问 | 暴露任意 shell/SQL/文件读写 |
| 数据库 | SQLite + SQLx migrations | 本地家庭数据、事件、审计、outbox | 把所有图片/音频塞入 DB |
| 文件 | app data 目录的资源仓库 | 图片、音频、作品、备份 | 允许前端传任意路径读写 |
| 同步 | 本地领域事件 + outbox | 事件顺序、重试、幂等键 | 让同步框架写掌握状态 |
| AI | 服务端 AI Gateway + Vercel AI SDK + Zod | 多供应商调用、schema、trace | 桌面端暴露 API Key / 模型直写 DB |
| 角色 | Rive React runtime | 动画状态机和表演 | Rive 状态等同学习状态 |
| 测试 | Vitest + Rust tests + WebdriverIO/Tauri + Playwright | 单元、规则、桌面 E2E | CI 通过即声称真机 PASS |
| 发布 | GitHub Actions + Tauri updater + Windows 签名 | 构建、签名、更新 | 未签名安装包面向家庭用户 |

## 3. 哪些采用、部分采用、参考或不采用

### 3.1 直接采用

- **Tauri 2 stable**：桌面容器。只锁定 2.x 稳定系列，不使用 3.0 alpha。
- **React + TypeScript**：UI 和类型系统。
- **SQLite**：本地持久化。
- **SQLx migrations**：Rust 数据访问与数据库迁移。
- **Zod**：TS 运行时结构校验，尤其 AI 输出和 IPC DTO。
- **Vitest + Rust tests**：基础自动化测试。
- **GitHub Actions**：CI 构建和自动化测试。
- **SVG/CSS**：简单交互反馈和轻量动效。

### 3.2 部分采用

- **Radix Primitives**：只用合适的可访问 UI 原语。
- **shadcn/ui**：选择性复制组件源码并纳入 Lumi 设计系统，不直接将所有生成组件视为不可修改的框架。
- **Vercel AI SDK**：在服务端 AI Gateway 使用；供应商、模型能力、数据权限和审计由 Lumi 控制。
- **Rive React**：采用开源 runtime；Editor/导出商业条款先确认后制作正式资产。
- **Playwright**：用于 web UI 与部分集成测试；Tauri 原生桌面测试用 WebdriverIO/Tauri Service 补足。
- **SQLCipher**：待威胁模型与密钥恢复设计确认后决定是否加密整个 SQLite 文件。
- **Tauri updater**：采用其签名更新机制，但要先完成私钥托管、备份与迁移恢复设计。

### 3.3 仅参考/未来专项 PoC

- **PowerSync**：后续同步 PoC 候选。Tauri SDK 仍 Alpha，且当前连接需要 Rust connector；不得成为首发硬依赖。
- **Electric**：未来 Postgres read-path/Shape 投影候选，不作为 SQLite 双向业务同步方案。
- **LangChain.js / LangGraph.js**：未来复杂检索或可恢复 Agent 编排可专项评估；不承接教学规则权威。
- **Fluent UI**：参考数据密集 UI、键盘交互、无障碍与专业信息层级，不与 Radix/shadcn 大规模混用。
- **Lottie Web**：已有合适动画资产可局部复用；不作为咩咩唯一主动画系统。
- **Yjs / Automerge**：只有真实多人协作编辑需求出现时再评估 CRDT。

### 3.4 不推荐首发采用

- **Electron 作为首选底座**：保留备选，不在同一产品首发同时维护 Tauri/Electron 双壳。
- **Tauri 3 alpha**：不作为生产基础。
- **RxDB Premium SQLite**：生产 SQLite storage 涉及 Premium 许可/商业组件，不符合当前简单可控、成本透明的首发方向。
- **PowerSync Tauri Alpha**：不把 Alpha SDK 当稳定生产依赖。
- **CRDT 全面数据同步**：学习目标、授权、证据、掌握状态不适合交给通用 CRDT 自动合并。
- **AI Agent 框架作为教学引擎**：禁止。
- **前端直连 SQLite 的通用 SQL 插件作为核心数据入口**：容易绕过领域授权和业务规则。
- **任意 AI 生成 JavaScript 执行**：禁止。

## 4. 必须由 Lumi 自己实现的核心能力

成熟开源项目只能提供技术能力，不能替代 Lumi 的产品领域权威。

### 4.1 身份和授权
- 当前操作者、目标学习者、授权分别建模。
- 档案选择不是身份确认，也不是授权。
- 学习者独立于监护人；家庭关系只表达管理/授权关系。
- 所有读写都在服务层校验 learner ownership、operator、permission、purpose 和会话状态。
- 后台任务、定时任务、缓存命中、AI 调用、导出、备份恢复都重新验证授权。
- 不在本次指定儿童身份确认方案；未来产品设计决定。

### 4.2 教学规则和证据
- 课程、教材、知识点、先修关系和学习目标由 Lumi 管理。
- 题目有效性、答案依据、评分规则、原始回答、证据有效性分别存储。
- 评分规则在作答前冻结到任务版本。
- AI 只能提供候选题、候选依据、解释和诊断建议。
- AI 不得写入学习目标或掌握状态。
- 题目歧义、依据缺失、评分不可靠时，不形成掌握结论。
- 掌握状态由确定性规则引擎依据有效证据和规则版本生成。

### 4.3 隐私与儿童安全
- 普通私人交流默认不进入家长报告。
- 家长模式解锁不等于私人交流全部可见。
- 监护人可能涉事时不机械通知该监护人。
- 儿童安全流程必须由产品规则、人工复核和受控数据流共同实现，不依赖模型“自觉”。
- 不同孩子的记忆、对话、缓存、附件和报告隔离。

### 4.4 本地和同步
- 离线可保存原始过程，但不伪造必要依据。
- 同步事件幂等；重复事件不得重复证据。
- 服务端拥有撤权/删除账本；旧备份不能复活已删除数据。
- 同步层只传输和管理冲突，不定义掌握状态。
- 恢复备份必须核对学习者归属、授权版本和删除墓碑。

## 5. 建议的领域事件与同步约束

建议每个同步事件至少包含：

- `event_id`：全局唯一事件 ID。
- `idempotency_key`：服务端唯一幂等键。
- `learner_id`：目标学习者归属。
- `actor_id`：当前操作者。
- `permission_version`：操作时授权版本。
- `aggregate_type` / `aggregate_id`：所属领域对象。
- `aggregate_version`：领域对象版本。
- `event_type` / `schema_version`：事件类型和结构版本。
- `occurred_at` / `device_id`：设备端记录信息。
- `payload_hash`：完整性校验摘要。
- `server_cursor`：服务端确认游标（由服务端产生）。

规则：
1. 本地业务变更和 outbox 插入在同一事务提交。
2. 服务端以 event_id/idempotency_key 唯一约束去重。
3. 事件重放只返回既有处理结果，不重新创建学习证据。
4. 原始回答/作品证据尽量不可变；修订使用新事件和关联关系。
5. 掌握状态作为规则计算的派生状态，不能接受客户端自由写入。
6. 授权撤销和删除墓碑优先于普通数据更新。
7. 冲突按领域类型处理，不做全局 last-write-wins。
8. 旧设备离线太久时先刷新授权/撤权状态，再允许上传敏感数据。
9. 备份恢复先对齐服务端 tombstone/revocation ledger，再恢复普通同步。
10. 普通私人交流与家长报告数据域分离，不能因同步而扩大可见范围。

## 6. 技术风险登记表

| ID | 风险 | 级别 | 影响 | 预防/缓解 | 验收证据 |
|---|---|---|---|---|---|
| R-01 | Windows 10 Home/Pro 已结束常规支持 | 高 | 设备安全基线弱 | Windows 11 推荐；Windows 10 提示 ESU/LTSC 风险 | 发布兼容矩阵、用户提示文案 |
| R-02 | Tauri WebView2 版本差异 | 中高 | UI/音频/媒体兼容差异 | 最低 WebView2 版本、自动化和真机矩阵 | Win10/11 真机报告 |
| R-03 | Rust 维护能力不足 | 中高 | 迭代和排错成本上升 | 控制 Rust 模块规模、统一错误/IPC 规范 | 模块边界文档、代码审查清单 |
| R-04 | renderer 权限过宽 | 极高 | 其他学习者数据泄漏/本地文件滥用 | capabilities 最小化；无通用 SQL/shell API | 权限测试、IPC 负向测试 |
| R-05 | learner_id 被 UI 伪造 | 极高 | 跨学习者访问 | 后端从有效会话推导并校验归属 | A/B 学习者隔离测试 |
| R-06 | 后台任务沿用过期授权 | 极高 | 撤权后仍读取/上传 | 任务执行时重新校验授权版本 | 撤权中任务测试 |
| R-07 | 家长模式过度暴露私人交流 | 极高 | 儿童隐私受损 | 报告数据域与私人交流分离 | 家长报告权限测试 |
| R-08 | AI 自行修改目标/掌握状态 | 极高 | 学习结论失真 | AI 只能输出候选；规则服务独占写权限 | AI 越权工具测试 |
| R-09 | AI 生成题目/答案自证 | 高 | 错误知识被判为掌握 | 独立答案依据、题目有效性、预设评分规则 | 依据缺失/歧义/作答后改规则测试 |
| R-10 | AI 请求包含过多个人数据 | 极高 | 儿童数据过度披露 | Permission Broker、字段 allowlist、数据最小化 | AI 请求审计和跨 learner 负测 |
| R-11 | 同步重试重复证据 | 高 | 掌握状态被重复计算 | event_id/idempotency key/唯一约束 | 重放 100 次结果一致测试 |
| R-12 | 冲突采用全局 LWW | 高 | 目标或证据被覆盖 | 按领域定义冲突策略 | 多设备并发冲突测试 |
| R-13 | 删除/撤权未传播 | 极高 | 已撤权数据在其他设备可见 | 服务端 tombstone/revocation ledger | 多设备撤权测试 |
| R-14 | 旧备份复活已删除数据 | 极高 | 隐私删除失效 | 恢复前对齐服务端墓碑 | 旧备份恢复演练 |
| R-15 | SQLite WAL 被错误复制 | 高 | 备份损坏/数据丢失 | Online Backup API、校验和原子切换 | 写入并发备份恢复测试 |
| R-16 | 数据库迁移中断 | 高 | 无法启动或数据损坏 | 迁移前备份、事务、迁移版本、恢复路径 | 故障注入迁移测试 |
| R-17 | 加密密钥丢失/泄漏 | 极高 | 数据无法恢复或泄漏 | DPAPI 包装、密钥备份/轮换、不可写入日志 | 密钥恢复演练 |
| R-18 | PowerSync Alpha API 变化 | 高 | 同步链路不可用 | 首发不依赖；单独 PoC | Tauri Alpha 退出标准 |
| R-19 | Rive Editor 许可/套餐不符合预算 | 中 | 资产不能按预期导出/发布 | 先小样验证、确认 Terms 和导出水印 | 采购/许可确认记录 |
| R-20 | 更新签名密钥丢失 | 极高 | 已安装用户无法安全更新 | 离线保管、访问控制、灾备密钥流程 | 密钥恢复演练 |
| R-21 | Windows SmartScreen 阻止未签名安装 | 高 | 家庭用户无法安装/信任 | 代码签名、时间戳和信誉积累 | 下载/安装真机验收 |
| R-22 | CI 通过被误当真机通过 | 高 | 桌面环境问题漏检 | 强制 Windows 10/11 真机签字验收 | 真机验收记录 |
| R-23 | 依赖许可证/传递依赖变化 | 中高 | 商业分发合规风险 | SBOM、许可证扫描、版本锁定 | 发布依赖清单 |
| R-24 | AI 模型输出结构/内容不稳定 | 高 | 教学任务格式或安全性异常 | Zod schema、版本化 prompt、拒绝/人工复核 | 模型异常测试集 |
| R-25 | AI 生成可执行代码 | 极高 | 儿童设备任意代码执行 | 不提供 eval/JS 执行工具；仅允许白名单 DSL | 安全测试与工具注册清单 |

## 7. Windows 兼容与发布要求

### 7.1 支持目标
- Windows 11 x64：首选正式支持平台。
- Windows 10 22H2：保留兼容，但提示常规支持结束；建议 ESU 或适用 LTSC。
- ARM64：若首发不支持，应在产品发布说明中明确，不允许默认推断。
- Windows 10 旧版本：不作为正式支持目标，即使 WebView2 在较旧版本有技术兼容，也不等于 Lumi 的安全/测试支持。

### 7.2 安装与运行
- 评估 WebView2 Evergreen bootstrapper 在线安装与离线安装两种分发方案。
- 如果需要无网络首次安装，必须决定是否随包嵌入 WebView2 offline installer；官方文档显示离线安装器约 127MB，固定版本 runtime 约 180MB。
- 首次启动必须可离线进入基础学习界面；AI/云端功能不可用时有明确状态。
- 安装、升级、卸载不能删除用户数据，除非用户明确选择删除。
- 日志不得记录密码、密钥、完整私人交流和不必要的儿童信息。

### 7.3 发布门槛
- 所有发布物签名。
- Tauri updater 使用签名校验；私钥只存安全密钥管理系统。
- CI 构建和单元测试 PASS。
- Windows 10/11 真机安装、覆盖升级、断网启动、恢复和卸载测试 PASS。
- 关键权限/多学习者/掌握状态/删除撤权测试 PASS。
- 更新失败后本地数据库可恢复，不能因安装失败丢失学习数据。

## 8. 当前仍需产品负责人决定的事项

本次不替负责人做以下产品决策：

1. Windows 10 支持策略：只保留兼容还是正式支持到 ESU 期限；Windows 11 是否为推荐最低体验环境。
2. 首发是否要求本地数据库全库加密，还是分级字段/文件加密；对应密钥恢复体验。
3. Rive Editor 是否接受付费计划、带 splash 的免费导出或选择其他动画工具。
4. 首发是否需要任何云端同步；若需要，具体数据类别和同步方向。
5. AI 服务部署地域、供应商、儿童数据处理条款和日志保留策略。
6. 家庭设备丢失、换机、备份恢复和授权撤销的产品体验。
7. 成人自主学习和教师角色未来阶段，不在本任务确定实施时间。
8. 题目有效性分级、答案依据来源层级、评分规则形式和开放回答人工复核门槛。
9. 学习证据权重、掌握阈值和状态转换规则。
10. 儿童身份确认方式——本报告不指定 PIN、密码或设备档案方案。

## 9. 下一阶段建议（仅供审核，不是自动授权）

若负责人批准本次技术调研结论，建议下一阶段仍先做**技术架构设计文档**，而不是立即写代码。该设计阶段应明确：
- Tauri capabilities 和 IPC command 白名单；
- Rust 模块/领域服务边界；
- SQLite 数据域和迁移策略；
- 本地文件仓库与备份恢复；
- 本地事件/outbox schema 和服务端验证协议；
- AI Gateway / Permission Broker 的数据流；
- 安全威胁模型和测试矩阵；
- Windows 安装、签名和更新策略。

只有技术架构设计审核通过后，才另行授权技术验证或开发。

## 10. 停止声明

本文只提供技术调研与技术方案建议。

未授权事项：
- 不修改应用代码；
- 不新增依赖；
- 不创建原型；
- 不生成安装包；
- 不修改产品 UI；
- 不修改 PRD V1.1；
- 不合并 PR #1 至 #5；
- 不开始架构实施或应用开发。

最终方案必须由 Lumi 产品负责人审核批准。

## 11. 主要官方资料

- [Tauri 2 releases](https://github.com/tauri-apps/tauri/releases)；[Tauri capabilities](https://v2.tauri.app/security/capabilities/)；[WebView2](https://tauri.app/reference/webview-versions/)；[updater signing](https://v2.tauri.app/plugin/updater/)。
- [PowerSync Tauri SDK status](https://github.com/powersync-ja/powersync-js/blob/main/packages/tauri/README.md)；[PowerSync licensing](https://powersync.com/legal/licensing-terms)；[Electric sync model](https://electric.ax/sync/postgres-sync)；[RxDB SQLite storage licensing context](https://github.com/pubkey/rxdb/blob/master/docs-src/docs/quickstart.md)。
- [Windows 10 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-home-and-pro)；[Rive pricing/export terms](https://rive.app/pricing)；[SQLite backup](https://sqlite.org/backup.html)。

