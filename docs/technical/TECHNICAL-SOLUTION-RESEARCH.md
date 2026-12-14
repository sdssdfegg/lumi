# Lumi 微光｜技术方案与成熟开源项目调研报告

> 调研编号：TECHNICAL-SOLUTION-RESEARCH-01-R1  
> 修订日期：2026-12-14  
> 原始修订基线：`82fbeced3c06a196cfa78f4d9efb392d184cf5ae`  
> 产品架构基线：`88c4829e5b56fe76d740a3feaacf0c03b7960a4a`  
> 状态：技术调研建议，待产品负责人审核；不构成技术冻结或开发授权。

## 1. 修订说明与结论

上一版将 Windows 桌面作为首发平台前提，并据此将 Tauri 2 列为首选主底座。该前提与已确认的 Lumi Web-first 产品方向不一致，本次予以纠正。保留上一版中仍然有效的 React、TypeScript、Radix/shadcn 设计系统思路、服务端 AI Gateway、Vercel AI SDK、Zod、Rive、SVG/CSS、分层测试，以及身份/教学权力边界；重做平台、本地数据和同步建议。

**首选架构：Web-first 响应式应用 + PWA 渐进增强 + IndexedDB（Dexie）作为首发结构化本地存储 + OPFS 用于经能力检测后的大文件/SQLite WASM 专项验证 + Lumi 自有同步 API/协议 + 服务端 PostgreSQL + 服务端 AI Gateway。**

建议技术组合：
- UI：React + TypeScript；Radix Primitives + 选择性 shadcn/ui 源码；Lumi 自有设计系统。
- Web/PWA：标准 HTTPS Web 应用、Web App Manifest、Service Worker；Workbox 可选。
- 本地结构化数据：IndexedDB；Dexie（Apache-2.0）作为首发推荐默认封装。业务逻辑经 Storage Port 隔离，不依赖 Dexie 专有 API。
- 本地媒体：小型 Blob 可放 IndexedDB；大文件优先评估 OPFS；用户明确导入/导出时使用标准文件选择器。不能把 OPFS 当作用户可见文件夹。
- 同步：Lumi 自有 API、append-only 事件/命令队列、幂等收件箱、服务端授权和领域规则；首发不把通用同步框架作为业务权威。
- 云端：PostgreSQL 作为服务端持久化候选；具体托管服务、地域、备份、密钥和合规策略待架构设计。
- AI：服务端 AI Gateway + Vercel AI SDK + Zod/JSON Schema；密钥不进入浏览器。
- 咩咩：Rive React 是有条件的角色动画候选；Runtime MIT，但免费编辑/导出存在 splash 和发布额度限制；SVG/CSS 是不依赖付费编辑器的基础动画方案。动画资源与学习状态/授权逻辑分离。
- 测试：Vitest + 领域规则测试 + Playwright Chromium/Firefox/WebKit + PWA 离线/存储/同步测试 + 真机响应式验收。

**明确平台决策建议：**
1. 首发以浏览器 Web 应用覆盖电脑、平板和手机，不要求用户安装桌面程序。
2. PWA 是 Web 的安装/缓存/离线增强层，不是与 Web 并列的独立业务客户端。
3. “本地优先”是数据读写与离线操作原则，不等于浏览器本地副本是唯一权威副本。
4. 服务端负责经授权的跨设备数据持久化和同步；本地负责离线记录、快速读取和待同步队列。
5. Tauri/Electron 仅作为后续桌面封装选项；Android/iOS 可先以浏览器/PWA 交付，只有系统能力或商店分发需求明确后再评估 Capacitor/原生壳。
6. 不在本阶段冻结某个数据库 ORM、云服务商、身份验证方案或儿童身份确认方式。

## 2. 产品约束与权力边界

本报告严格遵循产品架构基线：
- 多学习者具有独立身份；当前操作者、目标学习者、操作授权必须分离。
- 选择学习者档案不等于身份确认或授权；家庭关系不是学习者身份主键。
- 家长权限与孩子权限区分；普通私人交流默认不进入家长报告。
- 学习目标须经授权确认；AI 不得自行改变最终目标。
- 题目有效性、答案依据、评分规则、原始回答、证据有效性和掌握状态独立建模。
- 原始作答和证据不可被覆盖；修订以追加事件表达。
- 掌握状态由 Lumi 规则系统依据有效证据和规则版本计算，AI/同步层不得直接决定。
- 儿童隐私最小化；AI 请求、后台任务、缓存、导出、同步和恢复均重新校验授权。
- 撤权、删除必须传播到相关副本；旧设备/旧备份不能复活已撤权或已删除数据。
- 任意 AI 生成代码不得在儿童设备执行。

| 领域 | Lumi 权威 | 技术框架/AI 允许职责 | 明确禁止 |
|---|---|---|---|
| 学习者身份与家庭关系 | Lumi Identity | 保存经验证的会话和关系引用 | 用 learner_id 参数或档案选择代替身份/授权 |
| 操作授权 | Lumi Authorization | 传递短期、最小权限上下文 | 浏览器缓存或同步 SDK 自行授予权限 |
| 学习目标 | Lumi Goal Domain | 生成建议和备选教学路径 | AI 自动更改已确认目标 |
| 题目/答案依据/评分规则 | Lumi 教学规则与课程资料 | 生成候选题、讲解和分析候选 | 模型输出自证题目有效或作答后更改评分规则 |
| 原始回答/学习证据 | Lumi Evidence Domain | 保存客户端原始事件，提交服务端验证 | 覆盖原始回答、重复事件重复计证 |
| 掌握状态 | Lumi Mastery Rules | 计算候选诊断供规则层审查 | 客户端、模型、数据库同步工具直接写权威掌握状态 |
| 私人交流/家长报告 | Lumi Privacy & Reporting | 按授权生成明确范围的摘要 | 默认上传全部对话或扩大家长可见性 |
| 删除/撤权 | Lumi Governance Service | 传播 tombstone/revocation | 由客户端或第三方同步库裁决删除范围 |

## 3. 调研方法、证据和限制

- 资料核查日期：2026-12-14；优先使用官方标准文档、项目仓库、LICENSE、Release 和供应商许可页。
- 项目 Stars/Forks、Release 和提交活动会变化；本次不把社区数字作为采用的唯一依据。矩阵中对无法可靠确认的数据明确写“未核验/动态变化”。
- 本次为远程文档调研；没有在真实 Chrome、Edge、Firefox、Safari、iOS、Android 设备上运行 Lumi PoC。所有浏览器兼容性结论均是官方资料层面的初筛，不等于 Lumi 真机 PASS。
- 浏览器存储的持久性、配额和 API 支持依浏览器、设备、隐私模式、剩余磁盘空间和用户设置而变；关键数据必须通过云端同步/备份保护，不能承诺“永不丢失”。
- 对未来封装方案只做架构可复用性判断，未创建原型、未安装依赖、未进行性能基准。

## 4. A｜首发平台路线比较

| 路线 | 首发交付/安装 | 设备适配 | 离线/本地能力 | 文件/系统能力 | 同步 | 后续扩展与维护 | Lumi 结论 |
|---|---|---|---|---|---|---|---|
| 响应式 Web | HTTPS URL，用户打开浏览器即可用；服务端发布即更新 | 一套响应式 UI 覆盖电脑/平板/手机；需真实断点和触控测试 | 默认联网；可结合 IndexedDB/Cache API 实现离线数据和资源缓存 | 浏览器沙箱；文件通过 picker、下载、分享等标准能力 | 通过 Lumi API | 最少平台分支；浏览器差异需测试 | **首发基础，必须采用** |
| PWA | 同一 Web 应用加 manifest、Service Worker，可安装到主屏/桌面 | 支持程度因浏览器/OS 而异；iOS 与 Android 安装路径不同 | Service Worker 缓存静态资源；本地数据仍需 IndexedDB/OPFS；后台同步不可依赖 | 仍在浏览器沙箱；部分系统集成能力受限 | 与 Web 同一 API | 增强体验，不另建业务栈 | **渐进增强，推荐** |
| 本地优先 Web | Web 应用先写本地数据库，再异步同步云端 | 跨设备逻辑一致，但每台设备拥有独立本地副本 | 强离线；需处理配额、持久化拒绝、浏览器清理、损坏和冲突 | 仍受浏览器权限约束 | 需要自有事件协议/同步服务 | 业务逻辑可复用；同步复杂度高 | **首发数据交互模式，分阶段落地** |
| Tauri 桌面封装 | 下载签名安装包；独立更新通道 | 仅桌面端；Web UI 可复用 | 原生文件/SQLite 能力强，离线较可靠 | 通过 Rust commands/capabilities 访问系统 | 可复用同一 Lumi API/事件协议 | 增加 Rust、签名、更新、桌面 E2E 维护面 | **后续可选，不是首发底座** |
| Electron 桌面封装 | 下载安装包；应用内更新 | 仅桌面端；Web UI 可复用 | Node/文件系统/SQLite 能力强 | 主进程/IPC 权限必须严格收敛 | 可复用同一 API/事件协议 | Chromium/Node 随包；资源和安全维护成本较高 | **后续备选，不是首发** |
| Android/iOS | 先用浏览器/PWA；未来按需求做 Capacitor 或原生应用 | 手机触控、键盘/读屏、后台限制、文件和推送需专项验收 | Web 存储受系统回收与浏览器限制；原生壳可增加本地能力 | 原生插件/系统权限需逐项审查 | 同一服务端 API 和领域事件 | 共享 TS 领域逻辑；需平台桥接和商店发布 | **先 Web/PWA，后按明确需求扩展** |

### 4.1 为什么不是先做桌面壳

Lumi 已确认优先覆盖电脑、平板和手机浏览器。先以 Tauri/Electron 作为主底座会把首发验收中心锁在桌面端，并引入桌面打包、系统权限、自动更新和特定 WebView/Chromium 测试成本，无法自然解决手机端体验。Web-first 能先验证跨设备核心交互和身份/同步模型，再把相同的 UI/领域 API 封装到桌面或移动端。

### 4.2 PWA 的准确定位

PWA 不是“自动获得完整原生能力”。Manifest 提供安装外观/启动方式；Service Worker 可缓存应用壳和资源、拦截请求；后台运行由浏览器调度，可能被暂停。Background Sync API 并非所有主流浏览器都支持，因此 Lumi 必须在应用打开、网络恢复、定时可用机会和用户主动刷新时执行同步，不能把关键数据上传寄托于后台 Sync API。

iOS、Android 和桌面浏览器的安装入口与能力并不一致。首发必须保证普通 HTTPS 浏览器访问完整可用；PWA 安装只作为增强体验，不能成为访问学习数据的必要条件。

## 5. B｜本地数据架构

### 5.1 候选方案比较

| 技术 | 能力 | 可靠性/限制 | Lumi 判断 |
|---|---|---|---|
| IndexedDB | 浏览器原生事务型结构化存储，可保存对象、Blob、索引；异步，可在 Worker 使用 | 默认 best-effort；配额与驱逐策略由浏览器决定；用户清理站点数据/隐私模式/损坏均可能丢失；不自带服务器同步 | **首发主存储** |
| Dexie.js | IndexedDB 的成熟 Promise API、schema/version、查询封装 | Apache-2.0；不是独立数据库，也不能改变浏览器配额/驱逐规则 | **建议采用作为可替换封装** |
| OPFS | Origin 私有文件系统，适合大文件/高频写入；可在 Worker 使用 | 不直接显示给用户；浏览器支持/配额与存储驱逐仍适用；文件系统句柄、恢复和多标签并发需测试 | **大文件候选，能力检测后使用** |
| SQLite WASM + OPFS | 复用 SQL/关系模型；SQLite 官方 WASM 提供 OPFS VFS | Worker 运行；VFS 有并发/隔离头配置等差异；OPFS 文件锁和多标签访问策略复杂；不能假定所有浏览器同等表现 | **不作首发默认，后续 PoC** |
| localStorage/sessionStorage | 简单字符串 key/value | 同步阻塞、容量小、无事务关系查询；sessionStorage 生命周期有限 | **只放非敏感轻量 UI 偏好，不放学习记录** |
| Cache API / Service Worker | 缓存 HTML/CSS/JS/图片/只读内容 | 缓存不是业务数据库；需版本清理和缓存失效策略 | **只缓存应用壳和明确可缓存资源** |
| Tauri 原生 SQLite | 桌面封装后可用原生 SQLite/SQLx/Rust | 仅桌面壳可用；不能作为 Web 首发数据层；需要适配层 | **后续可选 Adapter** |
| 服务端 PostgreSQL | 跨设备持久化、事务、约束、审计和服务端查询 | 需要服务端运维、备份、访问控制、数据地域/合规和成本治理 | **云端权威数据存储推荐** |

### 5.2 首发建议存储分层

1. **IndexedDB（Dexie 封装）**：学习会话、任务快照、离线可用课程内容索引、原始答题事件、客户端 outbox、同步游标、设备配置和有限缓存元数据。
2. **OPFS（渐进使用）**：大体积离线课程包、用户创作的媒体临时文件、录音/图片缓存等；必须检测支持和可用配额，失败时回退到 IndexedDB Blob 或明确提示。
3. **Cache API**：版本化应用壳、静态资源、经许可且适合离线的公开课程资产；不可作为学习数据唯一存储。
4. **服务端 PostgreSQL**：经授权同步的学习者核心资料、学习目标版本、学习事件/证据元数据、经授权的记忆/资料、同步账本、撤权/删除墓碑、设备/会话和审计信息。
5. **媒体对象存储**：服务端保存经授权上传的媒体对象，数据库只保存 asset metadata、hash、size、MIME、learner scope、consent/purpose、retention 和 object key。采用短时签名 URL 或服务端代理，不能把永久公开 URL 发给客户端。

业务层使用 repository/port 接口，不把 Dexie、IndexedDB、OPFS、SQLite WASM 或 SQLx 类型泄漏到教学领域模型。未来 Tauri/Android/iOS 可新增存储 Adapter；共享领域规则和事件 schema，不要求共享同一种数据库实现。

### 5.3 关闭、刷新、更新、清理和损坏

- IndexedDB 事务提交后，刷新/关闭通常不会主动删除数据；但浏览器默认 best-effort，可能因存储压力、用户清理、隐私模式、配置或损坏而被移除。
- HTTPS 上启动时调用 `navigator.storage.persisted()` 检查状态，并在适当时请求 `navigator.storage.persist()`；请求返回 false 必须如实展示为非持久状态，不得假称已锁定空间。
- 用 `navigator.storage.estimate()` 监测使用量/配额；达到阈值前提醒清理可再下载缓存、完成同步和导出。
- 关键原始记录必须在本地事务中同时写入学习事件和 outbox；不得仅存 React state、内存或 Service Worker Cache。
- 每条本地记录有 schema_version、event_id、payload_hash、created_at、device_id；启动时执行 schema migration 和完整性检查。
- 站点更新不得直接清理业务数据库；Service Worker cache 使用独立版本命名，清理只针对旧静态缓存。
- 提供用户可理解的导出/恢复路径；设备丢失或浏览器数据清除后，从云端已确认同步的数据恢复。尚未同步的数据无法保证从丢失设备恢复，必须明确提示并降低未同步数据滞留时间。
- 浏览器本地存储不等于加密保险箱。敏感字段应尽量不落地；必要的本地加密密钥不能硬编码在前端包内。浏览器端无法仅靠客户端加密抵御已控制设备/已解锁会话的攻击。
- 备份恢复必须先获取服务器撤权/删除版本和 tombstone，再导入普通数据，避免旧备份复活已删除内容。

### 5.4 SQLite WASM 适用边界

SQLite WASM/OPFS 的价值在于 SQL 查询、事务和未来与原生 SQLite 的模型接近；但它增加 WASM worker、OPFS VFS、COOP/COEP/SharedArrayBuffer（特定 VFS 可能要求）、多标签文件锁和浏览器兼容测试。SQLite 官方文档明确指出 OPFS 只能在 Worker 上使用，并按并发/性能/响应头条件提供不同 VFS。Lumi 首发的数据模型和离线队列规模尚未证明必须使用 SQLite，因此不应为追求“本地统一 SQL”先引入该复杂度。只有当真实查询、数据规模或复用需求证明 IndexedDB 不足时，再做 Chromium/Firefox/Safari 真机 PoC。

## 6. C｜首发云端同步设计

### 6.1 本地与云端数据范围

| 数据类别 | 本地保存 | 云端保存/同步 | 默认规则 |
|---|---|---|---|
| 身份/家庭关系/授权版本 | 最小会话缓存、授权版本和离线能力票据 | 权威身份、关系、授权和撤销账本 | 每次在线操作/同步刷新；离线只允许未过期授权票据明确许可的有限操作 |
| 学习目标/课程计划 | 当前已授权版本快照 | 权威目标、确认者、版本、变更历史 | AI 只能建议；目标变更需授权流程 |
| 任务/题目快照/评分规则 | 离线任务包和固定规则版本 | 已发布课程/题库版本、有效性依据 | 离线按快照记录；缺失依据不判掌握 |
| 原始作答/过程事件 | 本地 append-only 事件和 outbox | 经授权上传后保存事件原文/校验摘要和服务端接收状态 | 原始回答不可覆盖；同步去重 |
| 掌握状态 | 缓存服务端确认的派生快照 | Lumi 服务端规则计算结果和证据引用 | 客户端不上传掌握状态作为权威写入 |
| 咩咩记忆/偏好 | 仅保存明确允许离线使用的最小记忆 | 仅同步获准的结构化记忆条目/来源/用途 | 普通私人交流不默认上传 |
| 私人对话 | 当前设备本地短期会话（具体策略待批准） | 默认不跨设备同步、不进入家长报告；若未来同步须单独目的/授权/保留规则 | 数据最小化 |
| 图片/音频/作品 | 本地 Blob/OPFS 和元数据 | 仅经授权、符合容量/保留政策的对象 | 大媒体分块上传、hash 校验、可续传 |
| 日志/遥测 | 最小化本地诊断 | 不上传内容正文；仅上传必要技术指标且有明确隐私政策 | 默认脱敏、限期保留 |

### 6.2 最小可行同步协议

- 客户端每次离线业务操作先在 IndexedDB 单一事务中写入领域事件和 outbox；outbox 状态包括 pending、in_flight、accepted、rejected、needs_review。
- 事件建议字段：`event_id`（UUID）、`idempotency_key`、`learner_id`、`actor_session_ref`、`permission_version`、`device_id`、`aggregate_type/id/version`、`event_type`、`schema_version`、`occurred_at`、`payload_hash`、`payload`。客户端时间仅作审计线索，服务端记录 received_at/accepted_at。
- 网络恢复或应用重新进入前台时，客户端刷新会话/授权版本，再按批次上传 outbox；服务端先验证身份、授权、learner scope、purpose、schema、大小和速率，再处理领域事件。
- 服务端对 event_id 和 idempotency_key 建唯一约束；同一事件重复上传返回第一次的处理结果，不重复创建证据、不重复触发掌握规则。
- 服务端返回逐条 accepted/rejected/needs_review 和 server_cursor；客户端只有收到确认后才标记 accepted，不因 HTTP 请求已发出就删除本地记录。
- 下载端按 learner-scoped cursor 拉取允许设备访问的变化；服务端每次返回前重新检查授权，不以客户端传来的 learner_id 作为访问凭据。
- 传输使用 HTTPS/TLS；批量上传有大小限制、退避重试、断点续传和失败隔离；敏感内容不写入同步日志。
- Background Sync 仅作加速器。核心重试必须由应用启动/前台恢复/网络事件和显式“立即同步”触发，不能假设 iOS/Safari/所有浏览器支持后台同步。

### 6.3 权限撤销、删除和设备丢失

1. 撤权由服务端先递增 permission_version/revocation_epoch，并写入不可逆撤销账本。
2. 所有同步 API、AI Gateway、后台任务、媒体下载 URL 和缓存命中均重新校验当前权限版本；短时离线票据只能在其声明范围和过期时间内工作。
3. 旧设备恢复联网时先拉取撤权/删除账本，再处理普通 outbox；过期权限下的敏感事件转 needs_review/rejected，不自动上传。
4. 删除以 tombstone 表达并向所有已授权设备传播；客户端删除本地缓存/媒体并回执。对象存储、备份副本和日志按已定义保留期执行清理；法律/安全保留例外需单独记录。
5. 设备丢失时，监护人/账户持有人通过独立的账户安全流程撤销该 device/session；服务端立即拒绝后续请求，其他设备同步撤销状态。不能依赖丢失设备主动接收命令。
6. 设备离线期间无法远程擦除本地浏览器数据；因此离线授权必须有限期、敏感数据最小化、设备本身屏幕锁/账户安全由操作系统负责。产品不得承诺离线设备即时擦除。

### 6.4 冲突处理

禁止全局 last-write-wins：
- append-only 作答/证据事件：保留所有原始事件；重复 ID 去重，冲突 payload hash 不一致则隔离审查。
- 学习目标：服务端版本化；变更必须经过授权确认。旧版本客户端提交不得覆盖新目标。
- 掌握状态：只由 Lumi 服务端规则根据有效证据重算；客户端不能写入。
- 课程/题库：按发布版本和有效期处理；离线使用旧版本的证据保留其版本上下文，必要时 needs_review。
- 偏好设置：仅对明确可合并的字段采用字段级版本/时间策略；不是所有数据都 LWW。
- 私人交流：默认不跨设备同步；授权与保留规则未批准前不进入通用复制流。
- 删除/撤权：tombstone/revocation 优先级高于普通更新，旧数据不能复活。

## 7. D｜AI 架构与服务边界

### 7.1 推荐结构

浏览器/PWA → Lumi API/BFF → Permission & Learner Context Resolver → AI Gateway → Provider Adapters → 模型供应商。

- 浏览器只持有 Lumi 的短期会话凭据，不保存模型供应商 API Key；供应商密钥只在服务端 Secret Manager。
- 每次模型调用（包括重试、流式续传、工具调用、后台任务和摘要）都重新校验当前操作者、目标学习者、目的、授权版本和允许字段。
- Gateway 只接收字段 allowlist 后的最小上下文；不同孩子使用独立 scope/cache key/vector namespace；不得用共享缓存绕过 learner scope。
- Vercel AI SDK 用于供应商协议适配、流式输出、工具/结构化输出；Zod/JSON Schema 做运行时验证。Schema 合法不等于内容事实正确。
- 所有模型输出先进入候选区，经过来源/版本/题目有效性/安全/教学规则验证；不得直接写入权威学习目标、原始作答、证据有效性或掌握状态。
- 工具执行由服务端 allowlist 决定，参数再次验证权限；禁止 eval、任意 JS、shell、任意 URL fetch 或模型生成代码执行。
- Prompt、模型、供应商、schema、工具版本、授权版本和必要的最小审计元数据应可追踪；不记录完整私人对话或 API 密钥。

### 7.2 教学技能体系

AI 技能可控制故事背景、角色语气、讲解风格、练习呈现方式、候选题生成和探险节奏；不得改变用户确认的学习目标、课程标准、题目依据、评分规则和掌握阈值。教学目标和规则由 Lumi 管理；技能只能在授权的规则范围内选择表达与路径。

## 8. E｜咩咩动画和交互

- **Rive React：适合 Web-first。** Rive React 是 JS/WASM runtime 的 React 包装，Rive 文件面向 Web、移动、桌面等多个运行时，适合咩咩状态机、情绪表演和交互反馈；MIT runtime 许可证，不收 runtime royalties/fees。
- **Editor 与 Runtime 分开审查。** MIT 只覆盖 runtime 代码，不自动覆盖编辑器服务、素材、字体、第三方角色资产或导出套餐。Rive 当前官方 pricing 说明 Free 导出会显示 Rive splash，去除 splash 需要付费计划；制作正式角色资产前需确认计划、导出限制和团队席位。
- **SVG/CSS：** 按钮反馈、星星闪烁、进度、简单呼吸/位移优先用原生 SVG/CSS，包体和运行时更轻。
- **Lottie：** 只用于已有合适资产或一次性非交互动画；不作为咩咩主状态机首选。
- **彻底分离资产与业务逻辑：** 咩咩动画只接收有限枚举状态/参数（如 idle、listening、thinking、celebrating、comforting），状态由 Lumi UI/业务层映射；动画不能决定学习状态、授权、安全等级或掌握结果。
- 通过 React 组件/资产适配层隔离 Rive API；未来若原生端需要不同 runtime，可复用 .riv 资产和状态协议，但仍须分别验收各平台性能、字体、输入、无障碍和许可。

## 9. F｜Web-first 测试与发布体系

| 层级 | 工具/测试内容 | 必须覆盖 |
|---|---|---|
| 单元测试 | Vitest、TypeScript 类型检查 | repository adapter、状态转换、schema、同步队列、错误恢复 |
| 教学规则 | 独立规则测试集 | 题目有效性、依据版本、评分规则冻结、证据重复/无效、掌握状态转换 |
| API/服务端 | 集成测试、数据库事务测试 | 身份/授权、跨 learner 访问拒绝、AI Gateway、事件幂等、删除/撤权 |
| 浏览器 E2E | Playwright Chromium/Firefox/WebKit | 登录/切换学习者授权、响应式布局、键盘/触控、离线重新打开 |
| PWA | Service Worker 测试、Workbox 可选 | 首次安装、离线启动、资源版本更新、旧缓存清理、后台任务不可用回退 |
| 本地存储 | IndexedDB/OPFS 浏览器测试 | 刷新/关闭/重开、事务中断、配额耗尽、persist false、浏览器清理、schema migration、损坏恢复 |
| 同步 | 网络故障注入/多客户端并发 | 重试、乱序、重复事件、冲突、断点续传、游标恢复、撤权优先、删除传播 |
| 儿童数据隔离 | 多 learner 负向测试 | ID 猜测、切换档案、缓存/搜索/媒体 URL/后台任务/AI 上下文隔离 |
| 多设备 | 实体设备与浏览器矩阵 | Windows/macOS/Linux 桌面浏览器；iOS Safari；Android Chrome；平板横竖屏；低内存/弱网 |
| 后续封装 | Tauri/Android/iOS 真机专项 | 系统权限、文件、推送、后台生命周期、签名/商店安装、升级与恢复 |

发布原则：
- CI/Playwright PASS 不等于所有设备 PASS。
- 浏览器模拟器 PASS 不等于 iOS/Android 真机 PASS。
- 关键学习数据恢复必须做真实浏览器 profile 清理/设备丢失模拟演练。
- 首发支持矩阵需明确最低浏览器版本、系统版本、存储配额失败时降级体验和不支持的功能。
- 生产发布必须有服务端备份/恢复演练、依赖 SBOM/许可证审查、密钥轮换和隐私数据保留策略。

## 10. 保留、调整与不采用的上一轮结论

| 上一轮技术结论 | R1 处理 |
|---|---|
| React + TypeScript | 保留，成为 Web-first 主 UI |
| Radix + 选择性 shadcn/ui | 保留，作为设计系统基础 |
| Tauri 2 首选 | 改为后续可选桌面封装 |
| Electron 备选桌面壳 | 保留为未来桌面备选 |
| SQLite + SQLx 本地权威 | 改为浏览器 IndexedDB 首发；SQLite 作为未来封装/专项 PoC 候选 |
| 本地事件/outbox | 保留，改用 IndexedDB 事务和 Lumi 自有同步 API |
| PowerSync Tauri Alpha | 不作为首发；另需重新核实 PowerSync Web SDK 的成熟度、授权、浏览器 VFS 和服务端能力后再做 PoC |
| Electric | 保留为未来 Postgres read-path 投影候选，不代替 Lumi 写入授权/规则 |
| Vercel AI SDK + Zod | 保留在服务端 AI Gateway |
| Rive React + SVG/CSS | 保留，明确资产/状态逻辑分离 |
| Vitest/Playwright/WebdriverIO | Web-first 首发采用 Vitest + Playwright；WebdriverIO 留给未来原生壳专项 |

## 11. 待负责人批准/待后续架构设计确认

本次不擅自决定：
1. 身份认证、儿童身份确认、家长/孩子会话切换和离线授权票据的产品机制。
2. 哪些学习者资料/记忆/作品允许跨设备同步，以及同步的具体同意/撤回交互。
3. 私人交流保留期限、是否允许跨设备同步及其加密策略。
4. 云端服务部署地域、供应商、数据处理协议、儿童数据合规评估和备份保留期限。
5. IndexedDB/Dexie 作为正式首发存储前的多浏览器 PoC 验收门槛。
6. OPFS 是否首发启用，哪些文件类型/大小使用 OPFS。
7. 本地敏感数据加密和密钥恢复产品体验。
8. 题目有效性分级、答案依据层级、评分规则和人工复核门槛。
9. 学习证据权重、掌握阈值和状态转换规则。
10. Rive Editor 计划/付费预算与正式角色资产授权。
11. 首发最低浏览器版本和是否将安装 PWA 作为推荐但非必需体验。
12. 未来桌面/移动端封装的触发条件和优先级。

## 12. 官方资料索引

### Web / PWA / 浏览器存储
- MDN IndexedDB：https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API
- MDN storage quotas/eviction：https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
- MDN StorageManager persist/estimate：https://developer.mozilla.org/en-US/docs/Web/API/StorageManager
- MDN OPFS：https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system
- MDN PWA installability：https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable
- MDN PWA offline/background：https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation
- MDN Background Sync compatibility：https://developer.mozilla.org/en-US/docs/Web/API/Background_Synchronization_API
- Workbox：https://github.com/GoogleChrome/workbox
- Dexie：https://github.com/dexie/Dexie.js
- SQLite WASM persistence/VFS：https://sqlite.org/wasm/doc/trunk/persistence.md

### 桌面/移动扩展
- Tauri：https://github.com/tauri-apps/tauri
- Tauri capabilities：https://v2.tauri.app/security/capabilities/
- Electron：https://github.com/electron/electron
- Capacitor：https://github.com/ionic-team/capacitor

### 服务端/同步/AI
- PostgreSQL：https://www.postgresql.org/docs/
- PowerSync JS SDK：https://github.com/powersync-ja/powersync-js
- PowerSync licensing：https://powersync.com/legal/licensing-terms
- Electric：https://github.com/electric-sql/electric
- Vercel AI SDK：https://github.com/vercel/ai
- AI SDK Apache-2.0：https://github.com/vercel/ai/blob/main/LICENSE
- Zod：https://github.com/colinhacks/zod

### 动画/测试
- Rive React：https://github.com/rive-app/rive-react
- Rive React MIT license：https://github.com/rive-app/rive-react/blob/main/LICENSE
- Rive pricing/export terms：https://rive.app/pricing
- Lottie Web：https://github.com/airbnb/lottie-web
- Vitest：https://github.com/vitest-dev/vitest
- Playwright：https://github.com/microsoft/playwright

## 13. 停止声明

本文件仅为 Web-first 技术调研修订。没有修改应用代码、数据库、依赖或 UI；没有安装依赖、创建原型或进行真机实测；没有批准 PRD V1.1；没有合并任何 PR。技术方案须由 Lumi 项目负责人独立审核批准后，才可另行授权下一阶段。


## R2｜完全免费用户定位：运营成本与资源保障（官方资料快照 2026-12-14）

### 用户零付费与项目运营成本
用户侧成本必须为零：不收会员费、订阅费、AI 使用费，不设付费解锁/充值，不要求用户绑定付费 API Key，不把超额费用转嫁给用户。项目侧仍可能承担主机、数据库、存储、推理、邮件、备份、安全和监控成本。当前没有批准任何长期付费服务、供应商或预算。Free tier 是供应商动态额度，不是永久免费承诺或 SLA。

### 主要成本项目

| 项目 | 免费路线/官方限制快照 | 耗尽风险/可能费用 | 开源替代/是否可暂缓 |
|---|---|---|---|
| Web 部署/CDN | Cloudflare Pages Free 每月 500 builds；静态资产请求免费且无限 | Functions 走 Workers 配额；构建数/并发有限 | Nginx/Caddy 静态托管仍需主机/流量；可先静态部署 |
| API/边缘计算 | Cloudflare Workers Free 100,000 requests/day、CPU 10ms/request | 达限请求被拒绝；更高能力可能收费 | 自托管 Node/Rust API 仍需 VPS、带宽、安全维护；仅轻量 API 可用 |
| PostgreSQL | Neon Free 100 CU-hours/project/月、1GB DB、5GB egress，空闲 5 分钟 scale-to-zero；Supabase Free 500MB DB、50k MAU、5GB egress，闲置项目可能暂停 | 冷启动/暂停、备份/PITR、日志、连接数限制；超额可能计费；Supabase Pro 当前起价 $25/月 | PostgreSQL 自托管仍有磁盘、备份、运维成本；Free 仅验证，真实儿童数据前须恢复/地域审查 |
| 对象存储 | Cloudflare R2 Standard Free 10GB-month、1M Class A、10M Class B/月，互联网 egress 免费 | 超容量/操作收费；Infrequent Access 不适用 | MinIO 自托管仍需磁盘/异地副本；大视频可暂缓 |
| AI Gateway | 自建轻量 Gateway 可用开源 SDK；托管 Gateway 额度逐家核验 | Gateway 不免除模型推理费用，日志/缓存也可能收费 | 自托管仍有主机/安全成本；Gateway 权限边界不可省 |
| 文本模型 API | Groq Free 有模型级 RPM/RPD/TPM/TPD 限制；Hugging Face 当前 Free 用户无月度 Inference credits；OpenAI API 独立按量计费 | 429、额度耗尽、模型下架、资格限制；付费 API 按 token 计费 | 其他审核通过的免费 provider；自托管开源模型仍有 GPU/能耗/维护成本 |
| 语音识别 | Google Cloud STT Standard（含 data logging 价格档）每月前 60 分钟免费 | 超额按分钟计费；数据记录条件需审查 | 浏览器语音/自托管模型；可暂缓，默认不上传儿童语音 |
| 语音合成 | Google Cloud TTS Standard 每月前 4M 字符、WaveNet 前 1M 字符免费；部分 Gemini TTS 无免费额度 | 超额按字符/token 计费 | Web SpeechSynthesis/预录音；可暂缓 |
| 图片理解 | Google Cloud Vision 多项 feature 前 1,000 units/月免费 | 多 feature 分别计量，叠加可能收费 | 开源视觉模型自托管需算力；可暂缓 |
| 生图/视频/实时多模态 | 不将试用额度视为免费生产资源 | 按图像、分辨率、音视频秒数/token 计费 | 自托管仍有 GPU/许可/运维成本；可完全暂缓 |
| 备份/恢复 | PostgreSQL 原生备份、pgBackRest/WAL-G 等开源工具 | 介质、快照、跨区流量和恢复演练仍可能收费；部分 Free DB 不含自动备份/PITR | 独立加密备份/异地副本；不可暂缓设计和演练 |
| 日志/监控/安全 | Sentry 有免费计划但额度/保留会变；OpenTelemetry、Prometheus、Grafana/Loki 可自托管 | 事件/trace/日志超额或保留受限；自托管需磁盘/主机 | 自托管可选；最小安全监控不可省 |
| 邮件/通知 | Resend Free 3,000 emails/月、100/day；Pro 页面当前 $20/月 | 日限额和送达限制 | 应用内通知/自建邮件（仍有运维成本）；非关键邮件可暂缓 |
| 身份验证/短信 | Supabase Free 当前列 50k MAU | SMS 通常按条收费；免费 Auth 不等于短信免费 | Keycloak/Ory 自托管仍需服务器和维护；短信可暂缓，身份安全不可暂缓 |

额度和价格以部署时官方页面及账户控制台为准；须审查地区、商业用途和儿童数据处理条款。免费层不等于生产 SLA。

### 免费额度耗尽后的强制行为
1. 默认 free-only。没有负责人另行批准的项目预算和付费服务端密钥时，任何按量计费 provider/model 和付费 fallback 均不可调用。
2. 不要求用户充值、订阅、购买 credits 或绑定个人 API Key。
3. 只可切换到已审核隐私/条款/地区且当前确有免费额度的供应商；切换时重新授权和过滤字段。
4. 全部免费资源不可用时明确提示 AI 暂不可用/稍后重试，遵守 retry-after，有限退避，不无限重试、不伪装成功。
5. 已下载课程、资料、笔记、复习队列、原始答题记录、作品和进度仍可读写；AI 失败不得回滚/删除学习数据。
6. 语音、生图、视频、实时语音可关闭；核心离线学习不依赖在线 AI。
7. 无 AI 不代表未掌握；缺少题目依据/评分规则时不得产生掌握结论。

### 运营费用保护
- 默认关闭自动升级/自动充值；供应商支持账户级 hard spending cap 时必须开启。无真实账单硬上限的服务不得承载不可控生产流量；应用层限流不等于账单硬上限。
- 供应商账单闸门 + Lumi 自有预算账本；按 provider/model/purpose 记录请求、token、图像/音频单位、估算费用和账单对账，不记录儿童正文。
- 50%/75%/90% 告警；达到负责人未来批准的硬上限即关闭可计费路由。金额待批准，不虚构。
- 服务端按操作者、设备、学习者、供应商、模型设置 RPM、并发、日/月请求和 token 上限。
- 限制输入/输出 token、图片数量/分辨率、音频时长、视频秒数、上传大小和重试次数；429/5xx 退避熔断。
- 路由先按用途、隐私等级、模型能力、地区、条款和免费额度余量筛选；不盲目升级模型。
- 防滥用包括会话校验、CSRF/CORS、请求体限制、幂等键、异常峰值检测、账户/设备/IP 限流和风险挑战；IP 不是唯一身份。
- 媒体校验文件签名/大小/分辨率/时长，分块续传、hash 去重、临时对象过期和用户删除。
- 数据库分页、索引、连接池、增量游标和归档，避免全量同步。
- 备份必须加密、独立凭据、独立故障域副本和定期恢复演练；不得为降本取消关键备份。
- 费用耗尽先停生图/视频/实时语音和非关键 AI；保留身份授权、学习写入、同步、导出、删除、读取和恢复。

### 多供应商免费模型池
Lumi 定义供应商无关的 ModelCapability、ProviderAdapter、ProviderPolicy、QuotaSnapshot、RoutingDecision。配额按 provider/model 独立记录官方来源、账户实测额度、重置周期、核验时间、剩余量和可信度；无法确认剩余量即视为不可确认免费并拒绝调用。只允许通过儿童隐私、数据地区、用途审查的白名单。每次调用、重试和切换均重新校验身份/授权和字段过滤。教学引擎不依赖供应商模型 ID；长期记忆、进度、目标、证据和规则由 Lumi 自有数据模型保存。自托管开源模型也有算力、能耗、存储、网络、许可和运维成本。

### R1 技术建议统一
- **Dexie**：首发 IndexedDB 推荐默认封装（Apache-2.0），不是领域层依赖或可靠性保障；Repository/Storage Port 隔离 API，未来可替换。
- **Rive**：有条件角色动画方案。Runtime MIT；Free 导出带 splash，CLI 每月 publish/push 有额度，去 splash 需付费计划。不能接受 splash/额度时，SVG/CSS 是不依赖付费编辑器的基础方案。
- **PostgreSQL**：推荐开源数据库技术，不代表已选 Neon、Supabase 或其他托管商，也不代表批准付费；自托管仍有成本。
- 所有浏览器、PWA、IndexedDB/OPFS、SQLite WASM、同步、Rive 和真实设备兼容性仍未在 Lumi 实测。
- Free tier 是动态快照，不是永久免费、无限额度或 SLA。

### 负责人待决事项
项目是否承担运营成本、预算硬上限、免费模型白名单、数据地区/条款、Rive splash 接受度、生产数据库/对象存储/备份供应商及额度耗尽公告策略均待负责人批准。本轮不授权采购。

### 官方价格、额度、许可来源
- Cloudflare Pages: https://developers.cloudflare.com/pages/platform/limits/
- Cloudflare Pages Functions: https://developers.cloudflare.com/pages/functions/pricing/
- Cloudflare Workers: https://developers.cloudflare.com/workers/platform/limits/
- Cloudflare R2: https://developers.cloudflare.com/r2/pricing/
- Neon: https://neon.com/docs/introduction/plans
- Supabase: https://supabase.com/pricing ; https://supabase.com/docs/guides/platform/billing-on-supabase ; https://supabase.com/kb/faqs/platform/egress-cost
- PostgreSQL license: https://www.postgresql.org/about/licence/
- Hugging Face: https://huggingface.co/docs/inference-providers/pricing
- Groq: https://console.groq.com/docs/rate-limits
- OpenAI API: https://developers.openai.com/api/docs/pricing
- Google STT/TTS/Vision: https://cloud.google.com/speech-to-text/pricing ; https://cloud.google.com/text-to-speech/pricing ; https://cloud.google.com/vision/pricing
- Resend: https://resend.com/pricing
- Rive: https://rive.app/pricing ; https://github.com/rive-app/rive-react/blob/main/LICENSE
- OpenTelemetry/Prometheus/Grafana Loki: https://opentelemetry.io/ ; https://prometheus.io/ ; https://grafana.com/oss/loki/
