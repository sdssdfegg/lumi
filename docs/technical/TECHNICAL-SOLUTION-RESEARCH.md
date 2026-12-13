# Lumi 微光｜技术方案与成熟开源项目调研报告

> 调研编号：TECHNICAL-SOLUTION-RESEARCH-01  
> 调研日期：2026-12-13  
> 产品基线：`88c4829e5b56fe76d740a3feaacf0c03b7960a4a`  
> 产品架构来源：PR #5（本任务指定基线），其 Base 为 PR #4 的产品架构分支  
> 文档性质：技术调研与建议，未经产品负责人批准不构成技术冻结或开发授权。

## 1. 调研目的与结论摘要

本报告为 Lumi 首发 Windows 桌面应用选择一套可维护、低资源、可本地优先运行、未来可扩展在线 AI 和多设备同步的技术方案。核心原则是复用成熟底座，但不把产品权力交给第三方框架。

**首选建议：Tauri 2（稳定版）+ React + TypeScript + Radix Primitives / 选择性 shadcn/ui + Rust 领域服务 + SQLite（SQLx）+ 本地文件资源仓库 + Lumi 自有事件/outbox 同步边界 + 服务端 AI Gateway（Vercel AI SDK 可选）+ Zod + Rive React + Vitest / Playwright / WebdriverIO。**

不建议首发采用 Electron 作为首选（作为备选保留）、Tauri 3 alpha、RxDB Premium SQLite、PowerSync Tauri Alpha、ElectricSQL 作为完整双向业务同步层、LangChain/LangGraph 作为教学规则引擎，也不建议一开始引入 CRDT。

**最关键的架构判断：**
1. Tauri 2 负责桌面壳、WebView2 和受控 IPC；React 负责界面；Rust 负责身份上下文、授权、教学领域规则和本地数据访问。
2. SQLite 是本地权威存储；学习者归属、权限、教学证据和掌握状态由 Lumi 领域层控制。
3. AI SDK 只负责模型调用、流式响应和结构化输出；AI 只能返回候选结果，不能直接写学习目标、授权、证据有效性或掌握状态。
4. 首发先实现本地事务 + 版本化领域事件 + outbox 队列；云端同步服务以后按领域语义实现，不让同步库裁决业务冲突。
5. PowerSync 具有吸引力，但其 Tauri SDK 官方仍标注 Alpha，且当前连接需要在 Rust 层实现；应作为未来验证候选，不应成为首发硬依赖。
6. Windows 10 Home/Pro 已于 2025-10-14 结束常规支持。应用技术上可以运行，但 2026 年安全部署必须把 ESU/受支持 LTSC 或升级 Windows 11 作为用户环境风险提示，不能将“能运行”描述成“操作系统仍受安全支持”。

## 2. 产品技术约束

以下来自本任务指定产品架构基线，属于本次技术方案必须满足的约束，而非待技术框架重新定义的事项：

- AI 可以调整教学表达和教学路径建议，但不能自行改变孩子最终学习目标。
- AI 不得自行认定知识已经掌握；掌握状态由 Lumi 规则系统根据有效证据产生。
- 题目、答案依据、评分规则、原始回答、证据有效性和掌握结论分别建模。
- 题目有效性和答案依据必须独立于出题模型；评分规则必须在孩子作答前固定。
- 当前操作者、目标学习者、操作授权是三个不同概念；选择孩子档案不等于身份确认或授权。
- 学习者身份独立于监护人；家庭关系是授权关系，不是学习者身份主键。
- 多学习者对话、记忆、目标、证据、作品和报告必须隔离。
- 家长模式解锁不代表可以读取全部私人交流；普通私人交流默认不进入家长报告。
- 监护人可能涉事时，安全流程不能机械地自动通知该监护人。
- 离线和在线权限规则一致；离线可以记录过程，但依据缺失时不能伪造掌握结论。
- AI 不得任意生成并在儿童设备执行 JavaScript 或其他任意代码。
- 后台任务、模型调用、缓存、文件、备份、同步都必须校验学习者归属与当前授权。

### 2.1 由产品层保留的权力

| 权力/状态 | 权威来源 | AI/第三方框架可做什么 | 不可做什么 |
|---|---|---|---|
| 学习者身份 | Lumi 身份域 | 提供候选识别信息 | 自行选择其他孩子档案 |
| 操作授权 | Lumi 权限服务 | 携带经签发的最小权限上下文 | 仅凭档案 ID 推断授权 |
| 学习目标 | Lumi 目标域/授权监护人或学习者 | 提出建议 | 直接修改最终目标 |
| 题目有效性 | Lumi 题目质量规则和独立依据 | 生成候选题、解释 | 自证题目有效 |
| 答案依据 | 课程资料/可靠来源及版本记录 | 检索候选依据 | 将模型即时生成内容自动升格为权威依据 |
| 评分规则 | Lumi 预先固定的规则版本 | 辅助开放回答分析 | 作答后改评分标准 |
| 掌握状态 | Lumi 教学规则引擎 | 提交诊断候选 | 直接写入掌握状态 |
| 私人交流报告可见性 | Lumi 隐私/报告规则 | 生成可选摘要候选 | 默认将全部聊天送入家长报告 |
| 删除/撤权 | Lumi 权限与数据治理服务 | 执行受控清理任务 | 由同步库或模型自行决定删除范围 |

## 3. 调研方法与证据口径

- 调研日期：2026-12-13。
- 优先核对 GitHub 官方仓库、README、LICENSE、Releases、最近提交/推送记录和官方文档。
- Stars/Forks 为调研时 GitHub 仓库页面/API 可见的近似快照，不是质量评分，也会持续变化。
- “最近推送”用于观察仓库活动；多包 monorepo 的 release tag 可能属于某个子包，不应误认为核心产品版本。
- 稳定版、预发布版、Alpha/Beta 分开记录。GitHub 将某些带 alpha 的标签标记为非 prerelease，不代表可用于生产。
- 对没有独立 GitHub Release 的项目，明确记录“无可确认的 GitHub Release”，不推测 npm/crates.io 版本。
- 许可证只依据仓库 LICENSE / GitHub 识别结果；商业使用前仍应做依赖树 SBOM 和资产许可审查。
- 本次是远程资料调研，不包含 Windows 真机性能基准、安装包实测、离线恢复实测或渗透测试。

## 4. A｜Windows 桌面应用底座

### 4.1 候选比较

| 维度 | Tauri 2 | Electron |
|---|---|---|
| 渲染 | 系统 WebView2（Windows） | 随应用打包 Chromium |
| Windows 支持 | Windows 10 1803+ 的 WebView2 环境；Win11 预装 WebView2 | 官方支持 Windows 10+ x64/arm64 |
| 安装体积 | 桌面壳本身较轻；可使用系统 Evergreen WebView2；离线嵌入 WebView2 会显著增加体积 | 必须分发 Chromium/Node 运行时，基础包通常明显更大 |
| 内存 | 复用系统 WebView2，通常较省；仍需实测 React 页面、动画、图片缓存 | 自带 Chromium/Node，进程和内存开销通常更高；性能稳定可预测 |
| 本地能力 | Rust commands/plugins + capabilities 权限模型 | Node 主进程/预加载脚本 + IPC |
| SQLite | Rust crates / 官方 SQL 插件 / 自建 Repository | Node SQLite 驱动或 native module |
| 安全模型 | capability allowlist 可细分窗口/命令权限；错误配置仍可能扩大权限 | 主进程/渲染进程隔离、sandbox、contextIsolation、CSP 等；需要严格防止 Node 暴露 |
| 更新 | 官方 updater 插件，更新包必须签名 | 可用 electron-updater 等生态方案，需自行配置签名/发布源 |
| 崩溃恢复 | Rust panic/进程退出需要应用级日志、状态恢复和数据事务设计 | Chromium/Node 多进程和 crashReporter 生态成熟；仍需应用级恢复 |
| 后台任务 | Rust Tokio/线程与系统集成，需处理应用退出/睡眠 | Node worker/utility process/系统托盘生态成熟 |
| 离线 | 完全支持；WebView2 Evergreen 与本地资源部署需单独考虑 | 完全支持，运行时随应用 |
| 开发成本 | 需同时维护 React/TS 和 Rust；native 插件较多时需要 Rust 能力 | 前端团队更容易上手，Node 生态完整 |
| 维护风险 | WebView2 版本随系统更新，需兼容性测试；Rust 插件质量需逐项审查 | Chromium 更新需跟随 Electron 安全版本；包体/资源占用成本 |

### 4.2 Tauri 2 推荐理由

Tauri 2 更符合 Lumi 的 Windows 桌面、本地 SQLite、低资源和受控权限需求。其 Windows 渲染使用 Microsoft Edge WebView2；Windows 11 预装，Windows 10 1803 及以上可安装/更新。Tauri 安装器默认可以下载 WebView2 bootstrapper；也可嵌入约 127MB 的离线安装器，或约 180MB 的固定版本运行时。由此可见，“Tauri 包小”不是无条件成立：若首发必须在无网络的干净 Windows 10 机器上安装，就必须选择离线安装策略并接受额外体积。

Tauri 官方 capabilities 允许按窗口/WebView 细化前端可调用的权限。Lumi 应采取默认拒绝、按需授权、最小命令面的方式，不允许渲染层拥有通用文件系统、任意 SQL、任意 shell 或任意网络代理能力。

推荐使用 Tauri **2.x 稳定系列**。调研时 v2.13.0 于 2026-11-28 发布；Tauri 3.0.0-alpha.7 于 2026-12-13 发布，属于预发布路线，不应因为标签显示非 prerelease 就用于首发生产版本。

### 4.3 Electron 作为备选而非首选

Electron 的优势是成熟度、Node 生态、调试和自动化测试工具链，以及更少的 Rust 学习成本。官方支持 Windows 10+ x64/arm64，2026-12-09 发布 v45.7.0 稳定版。若未来发现 Tauri 的 Windows 原生集成、WebView2 兼容性或团队维护成本无法接受，Electron 是合理备选。

但 Lumi 需要长时间运行、图片/动画、离线数据库和低配置设备体验。Electron 把 Chromium/Node 一并打包，通常意味着更大的安装包、常驻内存和多进程资源成本。它并非不安全，但必须严格配置 sandbox、contextIsolation、禁用 renderer Node integration、CSP、窄 IPC，并把业务权限放在主进程/后端。Electron 不能因为开发方便而让 AI 或前端直接访问本地全部数据。

### 4.4 Windows 10 特别风险

截至调研日，Windows 10 Home/Pro 22H2 已于 2025-10-14 结束常规支持。Windows 10 仍可运行 Tauri/Electron 应用，但未加入 ESU 的个人设备不再获得常规安全更新。消费者 ESU 对符合条件的 Windows 10 22H2 设备提供安全更新至 2027-10-12；不同企业 LTSC 版本有自己的生命周期。

**建议产品策略：**
- 技术兼容目标保留 Windows 10 22H2 与 Windows 11。
- Windows 11 作为推荐运行环境。
- Windows 10 用户明确提示系统生命周期风险；建议加入 ESU 或升级受支持系统。
- 不承诺应用可以弥补操作系统停止安全更新的风险。
- 不能把 Windows 10 1803 当成产品最低安全支持版本；那只是 WebView2 技术前提。首发应以实际可维护的系统版本设定支持矩阵。

### 4.5 桌面底座结论

- **直接采用：Tauri 2 稳定版。**
- **备选：Electron。**
- **不采用：Tauri 3 alpha 作为首发生产底座。**
- 不做性能宣传数据承诺；必须用真实低配 Windows 10/11 设备测启动时间、冷启动内存、长时间运行、图片解码、动画帧率和休眠恢复。

## 5. B｜前端框架与界面组件

### 5.1 推荐组合

- React：页面、组件和复杂交互主框架。
- TypeScript：业务类型、IPC 参数、AI 输出结构和数据传输对象。
- Radix Primitives：对话框、菜单、弹层、选择器、工具提示等可访问基础行为。
- shadcn/ui：作为可复制、可修改的组件起点，不把它视为运行时大型 UI 框架。
- Lumi 自建统一设计系统：设计 tokens、主题、字号、间距、动效、组件变体、儿童端/家长端布局规范。

### 5.2 儿童端与家长端

儿童冒险体验需要独特插画、空间布局、角色动作、反馈动效和大面积定制视觉。Radix 提供无障碍交互底层，shadcn 的代码可直接复制后改造；真正的视觉风格由 Lumi 自己的 tokens 和组件决定。

家长端需要信息密度、报告、证据追溯、学习趋势和权限设置。应使用同一设计系统，但使用更克制的色彩、明确层级、表格/时间线/图表和可访问性标准，不要引入第二套完全不同组件体系。

### 5.3 是否引入 Fluent UI

Fluent UI React v9 是稳定、MIT 的企业级组件系统，适合桌面生产力界面和专业数据展示。但它有自己的样式/设计语言、主题机制和组件生态。若与 Radix/shadcn 大量混用，会产生样式、焦点管理、主题 token 和升级成本。

**建议：**
- 首发不同时引入完整 Fluent UI。
- 可参考 Fluent UI 的可访问性、键盘交互、表格密度和设计 token。
- 若后续家长端确实需要大量成熟企业控件，可先用单独页面做概念验证，再决定是否局部引入 Fluent UI，不与 Radix 组件无边界混搭。

### 5.4 前端安全边界

React 页面不是安全边界。所有会读写本地数据的动作必须通过受控 Tauri command。前端不能提交任意 learner_id 就获得数据；后端必须从已验证会话推导操作者和授权，并对目标学习者再次校验。IPC 参数用 Zod/Serde 双端验证。任何富文本/Markdown 内容都必须防 XSS；AI 输出作为不可信数据处理。

## 6. C｜本地数据库与数据管理

### 6.1 SQLite 适合首发

SQLite 是嵌入式、单文件、事务型数据库，不需要独立数据库服务。适合单机多学习者、离线使用、复杂查询和结构化证据记录。其源代码属于 Public Domain。

建议一个家庭设备一个本地数据库，学习者记录以稳定 learner_id 归属，家庭成员/监护关系放在独立关系表；不要将“当前头像/选中档案”作为数据库授权依据。

### 6.2 数据访问层选择

**首选 SQLx（Rust）**：
- 支持 SQLite、异步 API、连接池和 SQL migrations。
- 可使用 SQLx migrations 管理 schema version。
- 适合与 Tauri async command、Tokio 生态协作。
- 代价是需要 Rust async、SQLx 查询与迁移能力；SQLite 编译期查询检查需要额外离线元数据/构建配置。

**备选 rusqlite**：
- Rust SQLite 绑定，MIT；简单、成熟、控制直接。
- 适合单连接/单写入者、同步事务。
- 在异步命令中要把阻塞 DB 工作放入专用线程或 blocking pool，避免阻塞 UI/runtime。

**不建议首发通过前端直接使用 tauri-plugin-sql 访问核心业务库**：
- 官方插件支持 Windows/SQLite，SQLx 驱动和迁移能力成熟。
- 但若 UI 直接持有通用 SQL 权限，容易绕过学习者归属、授权、目标、证据和删除规则。
- 可用于非敏感工具数据或测试；核心业务数据应由 Rust Repository/Domain Service 统一访问。

### 6.3 数据库结构建议

分离以下逻辑域（具体表结构留给后续架构设计）：

1. identity：操作者、学习者、家庭关系、会话、授权记录。
2. learning_profile：学习者偏好、兴趣、语言和学习环境。
3. curriculum：地区、课程、教材、知识点、先修关系、目标版本。
4. exploration：探险任务、活动状态、过程记录。
5. assessment：题目版本、题目有效性、答案依据及来源版本、评分规则版本、原始回答、证据判定。
6. mastery：规则版本、掌握状态、状态变更原因、证据引用。
7. companion：咩咩对话、经许可的记忆条目、摘要与来源。
8. privacy：私人交流分类、报告授权和安全事件隔离。
9. media：图片、音频、角色资源、学习作品的元数据。
10. sync：本地变更序号、outbox、服务端游标、删除墓碑、撤权版本。
11. audit：关键权限变更、导出、删除、备份恢复、管理员操作记录。

每个学习者私有表都必须具有 learner_id 或可证明的归属关系；外键、唯一键和查询层共同确保隔离。不能只在 UI 过滤。

### 6.4 事务、迁移、性能

- 开启 foreign_keys；根据并发和恢复策略启用 WAL、设置 busy_timeout。
- 采用单写入者或受控写事务，避免多任务争抢写锁。
- 每次迁移有唯一递增版本、可重复执行保护、迁移前备份、迁移后校验。
- 数据库版本与应用版本分离管理；不允许失败后静默继续使用半迁移数据库。
- 使用索引覆盖 learner_id、时间、目标 ID、证据状态和同步状态。
- 大型作品/图片/音频不要直接塞进 SQLite BLOB；数据库保存 asset_id、相对路径、哈希、大小、MIME、归属和引用计数，文件放在 app data 目录的受控资源仓库。
- 文件写入使用临时文件 + fsync/rename + 数据库事务补偿；防止 DB 引用不存在文件或文件已删但 DB 仍引用。
- 关键事件写入与 outbox 记录在同一数据库事务内。
- 大数据查询按学习者和时间分区分页，避免一次性加载完整对话/媒体记录。

### 6.5 加密、备份与恢复

SQLite 默认不加密数据库文件。若要静态加密，需 SQLCipher 等加密构建或应用层字段/文件加密。SQLCipher 社区版源代码 BSD-3-Clause；不同发行/商业支持选项需按官方许可核查。

建议先把威胁模型和数据分类做清楚，再决定全库 SQLCipher 还是文件/字段级加密；不要只把密钥硬编码进应用。Windows DPAPI/Credential Manager 可用于保护本机密钥材料，但跨设备恢复需要单独设计密钥迁移/重新授权流程。儿童身份验证机制仍由产品负责人决定，本报告不替其指定 PIN 或密码方式。

备份建议：
- 使用 SQLite Online Backup API 或经过验证的 SQLite backup 机制，不在 WAL 活跃时简单复制单一 .db 文件。
- 备份包含数据库、媒体资源清单和媒体文件，记录版本、哈希、加密状态。
- 恢复到临时目录，校验 schema、哈希、学习者归属和引用完整性后再原子切换。
- 旧备份恢复必须与服务端删除/撤权墓碑和授权版本核对，禁止被撤权或删除数据“复活”。
- 导出/删除操作必须有清单、可审计和失败恢复机制。

## 7. D｜本地优先与云端同步

### 7.1 关键结论

首发不要引入一个同步框架来决定 Lumi 的业务规则。先做可控的本地事务、领域事件和 outbox。将来可在验证后采用 PowerSync 做部分数据复制，但身份、权限、目标、教学证据有效性、掌握状态仍由 Lumi 自己的服务端规则裁决。

### 7.2 候选比较

| 方案 | SQLite/桌面 | 后端要求 | 写入/冲突模型 | 主要风险 | Lumi 结论 |
|---|---|---|---|---|---|
| Lumi 本地 SQLite + outbox | 原生适合 | 未来自建 API/服务端 | 每个领域自定义事件幂等与冲突规则 | 需要自研同步协议和运维 | 首发采用 |
| PowerSync | 本地 SQLite；Tauri 插件已发布但官方标 Alpha | 支持 Postgres、MongoDB、MySQL、SQL Server 等；Open Edition 可自托管 | 客户端本地写入队列 + 服务端 API 处理写入；服务端数据按 Sync Streams 下发 | Tauri/Rust SDK Alpha；当前 JS 不能直接 connect，连接器要写 Rust；核心功能/高级功能许可分层 | 后续 PoC 候选，不首发硬依赖 |
| Electric | 以 Postgres 为源，HTTP Shapes 同步到任意客户端/存储 | 必须 Postgres logical replication；可自托管 | read-path sync；写入走应用 API/业务逻辑 | 不是本地 SQLite 双向业务数据库；客户端存储需自己选 | 未来只读/实时投影可研究 |
| RxDB | Web/Node/混合端；SQLite 存储生产级能力属 Premium | 依插件/同步端点 | replication plugins / conflict handler | Premium SQLite 存储与额外复杂度；不是简单免费 SQLite 替代品 | 不采用为首发数据库 |
| CRDT（Yjs/Automerge 等） | 适合协作编辑/多端实时状态 | 需要 relay/存储/权限层 | 合并并发操作 | 无法替代目标/掌握/撤权等领域规则；删除与隐私撤权复杂 | 不为一般学习数据引入 |

### 7.3 为什么首发采用本地 outbox

本地写操作按以下顺序执行：
1. Rust 服务校验当前操作者、目标学习者和本次授权。
2. 执行领域规则，校验输入和目标版本。
3. 在单一 SQLite 事务内保存业务记录、审计记录和待同步事件。
4. 事件包含 event_id、aggregate_id、learner_id、schema_version、aggregate_version、occurred_at、device_id、idempotency_key、payload_hash。
5. 同步 worker 在有网络时获取最小必要授权，提交 outbox。
6. 服务端验证签名/会话、授权状态、learner ownership、事件类型、版本和幂等键。
7. 服务端返回 accepted/rejected/conflict 与服务端游标；客户端只在确认后推进同步状态。
8. 拒绝/冲突不丢原始记录，进入可诊断队列并按领域规则处理。

### 7.4 幂等、冲突、删除和撤权

- **幂等**：每个事件使用全局唯一 event_id 和幂等键；服务端建立唯一约束。重复投递返回首次结果，不重复创建证据。
- **证据不重复**：学习回答/证据采用不可变记录 ID；重试不得生成第二条有效证据。掌握状态由证据集合 + 规则版本重算/校验，不能把同步重放当新答题。
- **多设备冲突**：不要全局 last-write-wins。原始回答/学习证据追加不可变；兴趣偏好可按时间/版本合并；目标修改必须记录授权者和版本，冲突进入审核；掌握状态是派生值，不作为客户端自由写字段。
- **撤权**：服务端维护授权版本/撤权时间；每次同步、后台任务、AI 请求都重新检查。撤权消息优先于普通数据同步。
- **删除**：使用 tombstone/删除事件与服务端删除账本，记录范围、版本和执行状态；所有设备清理本地副本/缓存/文件。不能把物理删除和逻辑删除混为一谈。
- **旧备份防复活**：恢复的备份必须先与服务端当前授权版本、删除账本、墓碑游标对齐；本地旧数据不能覆盖更新的撤权事实。
- **权限一致**：离线只能依据设备本地仍有效的授权快照执行有限操作；授权快照超期或身份上下文不明确时，阻止敏感读取/导出/模型调用，允许保存最小必要的离线学习过程记录。
- **隐私**：同步层按学习者与数据类别分流；普通私人交流不进入家长报告的数据流，也不能因同步到云端而自动成为家长可见。

### 7.5 PowerSync 的未来验证门槛

PowerSync Tauri SDK 提供 Rust crate 与 JS wrapper，使用文件系统 SQLite，能避免 Tauri WebView 的 IndexedDB/OPFS 在更新后持久化不可靠问题。它支持自托管 Open Edition（Apache 2.0），客户端 SDK 也 Apache 2.0。但 Tauri SDK README 仍标注 Alpha；当前 JavaScript 侧调用 connect 会报错，需在 Rust 层实现连接器。其服务端支持数据库类型并不等于可接任意自定义数据源。

若未来评估，必须先做独立 PoC，覆盖：Windows 10/11、断网写入、更新后持久化、重试幂等、撤权传播、删除墓碑、旧备份恢复、多学习者隔离、服务端拒绝事件、同步中断恢复。PoC 未 PASS 前不得纳入生产架构。

## 8. E｜AI 模型与教学技能体系

### 8.1 推荐分层

- Provider Adapter：供应商/模型 API 统一接口，区分文本、视觉、图像生成、语音、嵌入等能力。
- AI Gateway：服务端代理模型请求，持有 API 密钥、速率限制、账单和供应商配置；桌面端不内置供应商密钥。
- Skill Catalog：版本化技能定义（目标、输入 schema、可用工具、输出 schema、允许的数据类别、风险等级）。
- Prompt/Template Registry：版本化系统提示、教学话术、课程模板。
- Permission Broker：为每次模型调用签发最小数据范围、学习者 ID、用途、有效期和可审计 trace ID。
- Teaching Rules Engine：Lumi 自己实现的确定性规则，不依赖 Agent 框架。
- Candidate Validator：用 Zod/JSON Schema 校验 AI 输出，并检查 learner_id、课程版本、任务版本、内容安全和来源依据。
- Domain Command Handler：只有经验证的业务命令可以改变业务状态。

### 8.2 Vercel AI SDK

AI SDK 提供 TypeScript 模型接口、供应商适配、流式响应、工具调用和结构化输出，支持通过 provider packages 对接多家模型。其代码采用 Apache-2.0。它适合服务端 AI Gateway，减少每家供应商单独实现流式和工具调用的重复工作。

**建议部分采用：**
- 使用 AI SDK 做文本/视觉/语音等供应商调用适配和流式处理。
- 使用 Zod schema 校验模型输出。
- 自己管理供应商、模型、能力、成本、区域、数据处理条款和用户授权策略。
- 不允许 AI SDK tool 直接暴露数据库写入或全量文件访问。
- 不让桌面 renderer 直连模型供应商或持有密钥。

### 8.3 LangChain / LangGraph

LangChain.js 和 LangGraph.js 均为 MIT 生态且持续活跃。它们可以帮助复杂 agent 工作流、工具编排、状态恢复和人工审批，但会带来额外抽象、状态和依赖。

Lumi 的教学过程是产品领域规则，不应被自由 agent graph 接管。首发使用 Lumi 自己的有限状态机/工作流服务即可；若后续确实需要长任务、可恢复的多步 Agent，再对 LangGraph 做独立 PoC，只作为编排层，不作为教学权威。

### 8.4 模型调用权限与记录

每次 AI 调用应记录：
- trace_id、model/provider、capability、prompt_version、skill_version、schema_version；
- 当前操作者、目标学习者、用途、允许数据类别和字段范围；
- 数据最小化/脱敏记录；
- 输入内容摘要或受控引用（不是无条件复制私人聊天）；
- 输出版本、结构校验结果、内容安全结果；
- 工具调用、错误、token/费用、延迟和重试信息；
- 是否被用户采纳、拒绝或人工修订。

对儿童隐私数据，默认不把不必要的私人对话、家庭信息和其他孩子数据发送给模型。每次模型调用都在后端或本地受信任服务重新校验授权，不接受 renderer 自报 learner_id 作为授权证明。

### 8.5 教学技能的控制方式

“讲解、故事、趣味出题、错误解释、兴趣适配、开放回答分析”等可定义为有 schema 的 Skill。每个 Skill 只接收完成任务所需的数据，并输出候选对象。模型可以推荐“换一种讲法”或“生成一个候选练习”，但不得调用 changeLearningGoal、grantPermission、markMastered 等权威命令。

## 9. F｜咩咩角色动画与互动表现

### 9.1 Rive

Rive React runtime 为 MIT；官方运行时无 royalties、revenue share 或 runtime fee，支持 React、Web、移动和桌面等环境。Rive 文件可包含状态机、动画混合、监听器和数据绑定，适合咩咩待机、开心、思考、讲解、困惑、发现、鼓励、休息等状态。

**重要许可区分：**
- Runtime 代码：MIT，可商用。
- Rive Editor/导出：不是同一份开源许可。官方定价页显示 Free 计划导出的 .riv 会带 Rive splash screen；Cadet 计划起可去除 splash（页面显示 $9/seat/月，计划/额度以签约时官方页面为准）。
- 官方页面还列出按公司年收入门槛适用 Enterprise 计划的条件；商业上线前必须由负责人/法务复核 Rive Terms，而不能仅凭 MIT runtime 推断所有制作工具免费。
- Rive CLI 本地构建/预览免费，但 publish/push 有套餐额度限制。

建议：咩咩主角色使用 Rive，一个主状态机控制状态、参数和事件；业务状态由 Lumi 传入，Rive 只表现，不自行判断学习状态。制作工作量主要在角色设计、骨骼/绑定、动作曲线、状态机、不同屏幕布局和持续资产维护，不是引入 runtime 就自动获得角色动画。

### 9.2 Lottie / SVG-CSS

- Lottie Web：MIT，After Effects 导出 JSON，适合一次性/循环的装饰性动画、奖励粒子、简单过场。调研时仓库 32.9k Stars，但最近可见推送时间为 2025-09-01，超过一年未见仓库推送；不建议把它作为唯一长期角色系统。
- SVG/CSS：无需额外大型动画引擎，适合按钮反馈、简单图标、微交互和低复杂度表情。
- 不建议所有角色状态都靠大量 CSS keyframes 手工实现；资产数量和时间轴复杂后维护成本高。

**建议组合：Rive 主角色 + SVG/CSS 微交互；Lottie 仅在已有合适资产时局部使用。**

## 10. G｜测试、发布与更新

### 10.1 测试栈

- Vitest：前端/TypeScript 单元测试、schema 测试、纯领域逻辑测试。
- Rust tests：Repository、权限服务、事务、迁移、规则引擎和文件存储测试。
- Playwright：Web UI 组件与浏览器层 E2E；Electron 有官方实验性 Electron 支持。
- Tauri：官方推荐 WebdriverIO + @wdio/tauri-service；Windows 可用 tauri-driver + Edge WebDriver 驱动真实桌面应用。
- GitHub Actions：执行 Linux/Windows CI、lint、类型检查、单元测试、构建、依赖审计和安装包产物校验。

### 10.2 必须建立的测试矩阵

| 测试域 | 核心用例 | 自动化 | Windows 真机 |
|---|---|---|---|
| 身份与档案 | 操作者/学习者/授权分离；切换档案清空旧上下文 | 必须 | 必须 |
| 多学习者隔离 | A 不能读 B 的对话、记忆、作品、证据、报告和缓存 | 必须 | 必须 |
| 家长隐私 | 家长模式解锁不自动显示普通私人交流 | 必须 | 必须 |
| 安全流程 | 监护人可能涉事时不机械通知；权限边界隔离 | 规则测试 | 需安全流程演练 |
| 教学规则 | AI 不能写目标/掌握；依据缺失、题目歧义不能判掌握 | 必须 | 关键路径抽测 |
| 评分规则 | 作答后不能更改评分版本；重放事件不重复证据 | 必须 | 必须 |
| 离线 | 断网记录、重启恢复、无依据不伪造掌握 | 必须 | 必须 |
| 同步 | 幂等、冲突、撤权、删除墓碑、旧备份防复活 | 必须 | 必须 |
| 数据库 | 新装、升级迁移、中断迁移、WAL 恢复、备份恢复 | 必须 | 必须 |
| 媒体资源 | DB/文件一致性、断电写入、重复资源引用、孤儿文件回收 | 必须 | 必须 |
| 桌面安全 | capability 最小化、CSP、IPC 参数校验、密钥不落日志 | 必须 | 必须 |
| 更新 | 签名校验、更新中断、旧版本数据兼容、失败恢复 | 自动化 + 签名验证 | 必须 |
| 性能 | 冷启动、常驻内存、长列表、图像/动画帧率 | 基准测试 | 必须 |

### 10.3 CI 不是 Windows 真机 PASS

GitHub Actions Windows runner 可验证构建和部分自动化，但不能替代真实家庭电脑的安装、权限、WebView2、休眠恢复、输入法、音频设备、显卡、文件路径和系统安全提示验收。

每个发布候选至少要有：
- Windows 11 x64 真机；
- Windows 10 22H2（ESU 或对应 LTSC 环境）真机；
- 不同 DPI/缩放和常见低配硬件；
- 新安装、覆盖升级、断网启动、异常退出恢复；
- 安装签名和 SmartScreen 行为；
- 数据库升级和恢复测试。

### 10.4 更新与签名

Tauri updater 要求更新签名；私钥绝不能放入仓库、客户端或普通 CI 日志。私钥丢失会影响已安装客户端后续更新，需安全保管和恢复方案。Windows 代码签名对浏览器下载应用的 SmartScreen 信任非常重要；Windows 11 开启 Smart App Control 时，未知未签名应用可能被阻止。发布前需明确 OV 证书、签名服务/Key Vault、时间戳、证书轮换和发布回滚策略。

数据库迁移与应用升级必须兼容：更新失败不能导致数据不可读。建议采用“先备份、校验版本、执行迁移、验证、切换启动；失败时保留原始数据库和恢复日志”的流程。不要依赖应用降级来回滚已经破坏性迁移的数据库。

## 11. 建议的最终技术架构

```text
┌─────────────────────────────────────────────────────────────┐
│ Lumi Windows Desktop                                        │
│                                                             │
│  React + TypeScript UI                                      │
│  ├─ Child Exploration UI                                    │
│  ├─ Parent & Family UI                                      │
│  ├─ Mehmeh (Rive runtime)                                   │
│  └─ Design System (Radix primitives + Lumi tokens)           │
│                │ narrow typed IPC                           │
│                ▼                                            │
│  Tauri 2 stable shell + capabilities / CSP                  │
│                │                                            │
│                ▼                                            │
│  Rust Application / Domain Services                         │
│  ├─ Identity & Permission Broker                            │
│  ├─ Curriculum / Goal Service                               │
│  ├─ Teaching Rules & Evidence Validator                     │
│  ├─ AI Request Policy Gate                                  │
│  ├─ Media / Backup / Restore                                │
│  ├─ Sync Outbox Worker                                      │
│  └─ Repository Layer (SQLx)                                 │
│                │                                            │
│                ▼                                            │
│  SQLite + versioned migrations + file asset store           │
└─────────────────────────────────────────────────────────────┘
                 │ authorized minimal requests
                 ▼
┌─────────────────────────────────────────────────────────────┐
│ Future Lumi Backend                                         │
│ Auth / Learner ownership / Revocation ledger                │
│ Domain API + idempotent event ingestion                     │
│ Curriculum & rule versions / audit / backup metadata        │
│ AI Gateway (Vercel AI SDK + provider adapters + Zod)         │
│ Optional sync engine after PoC (PowerSync or custom)        │
│ PostgreSQL / object storage / queue                          │
└─────────────────────────────────────────────────────────────┘
```

### 11.1 首发最小技术栈

| 层 | 首发建议 | 不急着引入 |
|---|---|---|
| Desktop | Tauri 2 stable | Tauri 3 alpha、Electron 双底座 |
| UI | React + TypeScript | 同时维护多套前端框架 |
| Components | Radix + 选择性 shadcn 源码 + Lumi tokens | 完整 Fluent UI 与 Radix 混搭 |
| Backend | Rust Tauri commands + domain services | 微服务拆分 |
| DB | SQLite + SQLx migrations | RxDB Premium、多个 ORM |
| Files | 本地受控资源仓库 + manifest/hash | 把大文件全部存 BLOB |
| Sync | 版本化领域事件 + outbox | CRDT、PowerSync Tauri Alpha 首发依赖 |
| AI | 服务端 AI Gateway + Vercel AI SDK + Zod | 首发 LangChain/LangGraph agent 平台 |
| Mascot | Rive React runtime | 自建完整动画引擎 |
| Testing | Vitest + Rust tests + WebdriverIO/Tauri + Playwright | 只用云 CI 宣称桌面 PASS |
| Release | GitHub Actions + 签名 updater + Windows 真机验收 | 未签名自动更新 |

## 12. 主要风险与缓解措施

| 风险 | 影响 | 缓解 |
|---|---|---|
| Tauri Rust 维护门槛 | 开发速度受 Rust 熟练度影响 | 固定少量 Rust 模块边界、统一命令/错误规范、避免插件泛滥 |
| WebView2 版本差异 | 不同设备渲染/兼容差异 | 最低版本约束、自动化矩阵、Win10/11 真机 |
| Windows 10 生命周期 | 设备可能缺少系统安全更新 | Win11 推荐、ESU/LTSC 风险提示 |
| PowerSync Tauri Alpha | API/协议变更、生产风险 | 首发自建 outbox；未来独立 PoC |
| 同步权限和撤权 | 私人数据泄漏或复活 | 服务端权限账本、事件幂等、墓碑和恢复校验 |
| AI 供应商差异 | 输出格式、成本、模型行为不同 | 能力注册表、schema 校验、供应商适配层、任务级路由 |
| AI 越权 | 破坏目标/掌握/隐私边界 | AI 无 DB 写权限；只有白名单候选命令 |
| Rive 编辑器成本 | 动画生产持续订阅/许可成本 | 先做小型角色 PoC，确认导出许可/套餐后再制作大资产 |
| SQLite 加密方案 | 密钥丢失或实现错误 | 威胁模型、DPAPI 密钥包装、恢复演练、依赖许可审查 |
| 数据库迁移 | 更新失败/数据损坏 | 迁移前备份、原子切换、恢复演练 |
| 依赖供应链 | 漏洞/许可传染 | 锁文件、SBOM、许可证扫描、依赖更新节奏 |

## 13. 当前未能确认/不应假定的事项

1. 本次没有在目标 Windows 设备上实测 Tauri 与 Electron 的安装包、内存和性能，因此性能比较为架构层定性判断。
2. PowerSync Tauri SDK 官方 README 仍为 Alpha；具体生产支持 SLA、功能差异和未来稳定时间未确认。
3. Electric 的完整商业服务条款、云服务价格和部署拓扑需在未来真正采用前复核；本报告只确认开源 Postgres read-path sync 能力。
4. SQLCipher 的商业支持/发行选项与具体依赖组合需法务/工程复核。
5. Rive Editor 的套餐、导出 splash、发布额度和企业收入门槛可能调整；上线时需重新核验官方 Terms。
6. 具体儿童身份确认方式、成人/教师授权、学习证据权重、掌握阈值均不在本次技术调研授权范围。
7. 服务端最终部署地域、数据驻留、儿童数据合规、供应商数据处理条款尚需负责人单独决策。
8. 备份跨设备迁移密钥、家长授权撤销和设备丢失后的恢复流程需要后续产品/安全设计。

## 14. 最终建议

**建议负责人批准“ Tauri 2 stable + React/TypeScript + Rust + SQLite/SQLx + Lumi 自有权限/教学规则/事件 outbox + 服务端 AI Gateway ”作为进入下一轮技术架构设计的候选首选方向。**

理由：
- 满足 Windows 10/11 桌面交付，同时在资源占用和安装包体积上具有更好基础；
- Rust 本地服务能把数据访问、身份和权限边界放在 UI 之外；
- SQLite 本地优先，适合断网学习和本地家庭数据；
- 领域事件/outbox 让云端同步未来可控扩展，不强迫现在选定某个同步 SaaS；
- Vercel AI SDK + Zod 能减少多模型供应商适配成本，但不会替代 Lumi 的教学规则；
- Rive 可复用成熟角色动画 runtime，减少手写动画系统成本；
- Vitest、Rust tests、WebdriverIO、Playwright 和 Windows 真机验收形成分层测试闭环。

Electron 保留为备选。PowerSync 保留为未来同步 PoC 候选。Electric 适合未来 Postgres 数据投影/实时只读同步的专项评估。RxDB 不建议作为首发 SQLite 方案。CRDT 不作为默认同步机制。

**本报告仅提供技术决策建议，不代表技术方案已获批准。** 完成产品负责人审核之前，不得据此开始技术架构实施、技术依赖安装、原型或应用开发。

## 15. 主要一手资料索引

- [Tauri WebView2 versions](https://tauri.app/reference/webview-versions/)；[Windows prerequisites](https://v2.tauri.app/start/prerequisites/)；[capabilities security model](https://v2.tauri.app/security/capabilities/)；[Windows installer/WebView2 deployment](https://tauri.app/distribute/windows-installer/)；[updater signatures](https://v2.tauri.app/plugin/updater/)；[Windows code signing](https://tauri.app/distribute/sign/windows/)。
- [Tauri 2.13.0 release](https://github.com/tauri-apps/tauri/releases/tag/tauri-v2.13.0)；[Electron releases](https://github.com/electron/electron/releases)；[Electron Windows support](https://github.com/electron/electron#platform-support)。
- [Windows 10 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-home-and-pro)；[Windows 10 ESU](https://www.microsoft.com/en-us/windows/extended-security-updates)。
- [SQLite license](https://github.com/sqlite/sqlite/blob/master/LICENSE.md)；[SQLite Online Backup API](https://sqlite.org/backup.html)；[SQLx](https://github.com/transact-rs/sqlx)；[rusqlite](https://github.com/rusqlite/rusqlite)；[SQLCipher](https://github.com/sqlcipher/sqlcipher)。
- [PowerSync Tauri SDK README](https://github.com/powersync-ja/powersync-js/blob/main/packages/tauri/README.md)；[PowerSync licensing](https://powersync.com/legal/licensing-terms)；[Electric Postgres sync](https://electric.ax/sync/postgres-sync)；[RxDB SQLite storage](https://github.com/pubkey/rxdb/blob/master/docs-src/docs/quickstart.md)。
- [Vercel AI SDK](https://github.com/vercel/ai)；[AI SDK Apache-2.0 license](https://github.com/vercel/ai/blob/main/LICENSE)；[LangChain.js](https://github.com/langchain-ai/langchainjs)；[LangGraph.js](https://github.com/langchain-ai/langgraphjs)；[Zod](https://github.com/colinhacks/zod)。
- [Rive React runtime](https://github.com/rive-app/rive-react)；[Rive runtime MIT license](https://github.com/rive-app/help-center/blob/master/runtimes/overview.md)；[Rive Editor pricing/export terms](https://rive.app/pricing)；[Lottie Web](https://github.com/airbnb/lottie-web)。
- [Vitest](https://github.com/vitest-dev/vitest)；[Playwright](https://github.com/microsoft/playwright)；[Tauri WebDriver testing](https://tauri.app/develop/tests/webdriver/)；[Electron automated testing](https://www.electronjs.org/docs/latest/tutorial/automated-testing)；[Tauri Action](https://github.com/tauri-apps/tauri-action)。
