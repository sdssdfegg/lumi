# Lumi 微光｜开源技术候选项目矩阵

> 调研编号：TECHNICAL-SOLUTION-RESEARCH-01-R1  
> 调研日期：2026-12-14  
> 产品架构基线：`88c4829e5b56fe76d740a3feaacf0c03b7960a4a`  
> 统计口径：许可证/能力以官方仓库和文档为准；Stars、Forks、Release 和最近提交会动态变化，本版不以无法稳定复核的社区数字作为采用依据。尚未进行 Lumi 实机/PoC 测试的项目均标注“未实测”。

## 1. 首发 Web/PWA 与 UI

| 项目 | 官方仓库/文档 | 许可证 | 维护/发布证据 | 适用范围 | 限制/风险 | Lumi 结论 |
|---|---|---|---|---|---|---|
| React | https://github.com/facebook/react | MIT | 官方主仓库和 Release 持续维护；具体版本以实施时锁定 | Web UI、响应式组件 | 不负责业务权限/数据持久化；需独立状态和设计系统 | **直接采用** |
| TypeScript | https://github.com/microsoft/TypeScript | Apache-2.0 | 官方主仓库维护；版本实施时锁定 | UI、API DTO、领域共享类型 | 静态类型不等于运行时验证 | **直接采用** |
| Radix Primitives | https://github.com/radix-ui/primitives | MIT | 官方仓库持续维护 | 无障碍基础交互、弹层、菜单 | 低层组件需自建视觉系统 | **选择性采用** |
| shadcn/ui | https://github.com/shadcn-ui/ui | MIT | 官方仓库持续维护 | 可复制组件源码 | 复制后由 Lumi 维护，不是完整 UI 运行时框架 | **选择性采用** |
| Workbox | https://github.com/GoogleChrome/workbox | MIT | GoogleChrome 仓库；官方说明由 Chrome Aurora 团队维护 | Service Worker precache/runtime caching | 缓存策略需要 Lumi 自己定义；不负责业务数据同步 | **PWA 资源缓存采用候选** |
| Dexie.js | https://github.com/dexie/Dexie.js | Apache-2.0 | 官方仓库公开维护记录；README/Release 动态更新 | IndexedDB Promise API、索引、事务、版本迁移 | 仍受浏览器存储配额、驱逐、私密模式和用户清理影响 | **首发推荐默认封装，可替换** |
| idb | https://github.com/jakearchibald/idb | ISC | 官方轻量封装；以仓库 changelog/release 为准 | 原生 IndexedDB Promise wrapper | 功能更薄，迁移/查询能力由应用自己组织 | **Dexie 的轻量备选** |
| PWA 标准能力 | MDN：https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/ | Web 标准/浏览器实现 | MDN 持续更新 | manifest、Service Worker、离线资源、安装入口 | 不保证各浏览器安装 UI/后台能力一致 | **渐进增强，不另建客户端** |

## 2. 浏览器本地数据与云端数据库

| 技术/项目 | 官方资料 | 许可证/标准 | 能力 | 生产限制/风险 | Lumi 建议 |
|---|---|---|---|---|---|
| IndexedDB | https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API | W3C Web API 标准，浏览器原生 | 结构化对象、索引、事务、Blob；可在 Worker 使用 | 默认 best-effort；配额/驱逐因浏览器而异；用户清理会删除；不自带同步 | **首发主存储** |
| OPFS | https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system | WHATWG File System API，浏览器原生 | origin 私有文件存储，适合大文件和高频写入 | 仅站点内部可见；配额与驱逐仍适用；需能力检测和恢复设计 | **大媒体渐进增强** |
| Cache API | https://developer.mozilla.org/en-US/docs/Web/API/Cache | Web API | 缓存请求/响应，配合 Service Worker 离线加载 | 不具备业务事务/证据语义；不作为权威业务库 | **仅静态资源/可重取内容** |
| localStorage | https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage | Web API | 少量字符串偏好 | 同步 API、容量有限、不适合结构化/敏感学习记录 | **不存学习数据** |
| SQLite WASM | https://sqlite.org/wasm/doc/trunk/persistence.md | SQLite Public Domain（SQLite 本体） | 浏览器 WASM SQL 引擎，可选 OPFS VFS | Worker/VFS、跨标签并发、COOP/COEP 条件和浏览器差异；Lumi 未实测 | **后续 PoC，不作默认首发** |
| SQLite 原生 | https://github.com/sqlite/sqlite | Public Domain（核心） | 桌面/移动端嵌入式事务数据库 | Web 首发不能直接使用原生 SQLite；加密另行设计 | **未来 Tauri/原生 Adapter 候选** |
| PostgreSQL | https://www.postgresql.org/docs/ | PostgreSQL License | 服务端关系数据库、事务、约束、索引、审计 | 需要托管/运维、备份、地域、密钥、访问控制与成本治理 | **云端权威存储首选候选** |
| SQLCipher | https://github.com/sqlcipher/sqlcipher | BSD-3-Clause（商业支持/产品条款另核） | SQLite 文件加密 | 密钥恢复、浏览器端 WASM 集成与性能需单独评估 | **不纳入首发 Web 方案** |

## 3. 同步和本地优先候选

| 项目 | 官方仓库/文档 | 许可证/状态 | 优势 | 限制/未决 | Lumi 结论 |
|---|---|---|---|---|---|
| Lumi 自有同步 API + IndexedDB outbox | Lumi 自研，非第三方项目 | 需由 Lumi 定义 | 完全控制身份、授权、事件、幂等、删除和冲突语义；可复用所有客户端 | 需要设计协议、服务端接收/游标、重试和运维 | **首发推荐方案** |
| PowerSync JS SDK | https://github.com/powersync-ja/powersync-js | SDK Apache-2.0；服务/高级功能按官方 licensing 分层核查 | Web/移动/桌面 SDK，本地 SQLite 与后端同步；支持离线交互 | Web SDK、OPFS VFS、许可/托管选项、冲突写入 API 和 browser support 必须做专门 PoC；不能让其裁决 Lumi 领域权限 | **未来候选，不作为首发硬依赖** |
| Electric | https://github.com/electric-sql/electric | Apache-2.0 | Postgres Shapes/read-path 实时投影 | 主要是 Postgres 读取同步；写入仍经应用 API；不是 Lumi 的完整离线业务规则层 | **未来只读投影候选** |
| RxDB | https://github.com/pubkey/rxdb | 核心 Apache-2.0；Premium 包单独审查 | 响应式本地数据库和复制插件 | 生产 SQLite storage 涉及 Premium；不同 storage 适配范围需核验 | **不作首发默认存储** |
| Yjs | https://github.com/yjs/yjs | MIT | CRDT 协作编辑和离线合并 | 不适合自动合并授权、学习目标、证据、掌握状态 | **无协作编辑需求不引入** |
| Automerge | https://github.com/automerge/automerge | MIT | CRDT 本地优先数据结构 | 增加冲突/删除/授权边界复杂度 | **仅参考** |

## 4. AI、多模型和结构化数据

| 项目 | 官方仓库/资料 | 许可证 | 适用点 | 限制 | Lumi 结论 |
|---|---|---|---|---|---|
| Vercel AI SDK | https://github.com/vercel/ai / https://ai-sdk.dev/docs | Apache-2.0 | 服务端多供应商适配、流式响应、工具和结构化输出 | 不提供 Lumi 身份授权、教学规则或证据权威；不要将密钥暴露给浏览器 | **服务端 AI Gateway 采用** |
| Zod | https://github.com/colinhacks/zod | MIT | API DTO、AI 结构化输出、工具参数运行时校验 | schema 通过不代表事实正确 | **采用** |
| LangChain.js | https://github.com/langchain-ai/langchainjs | MIT | 后续检索/模型集成专项能力 | 首发引入会增加抽象与依赖；不承接教学规则 | **暂不采用** |
| LangGraph.js | https://github.com/langchain-ai/langgraphjs | MIT | 未来复杂、可恢复 Agent 编排 | 不能作为学习者权限/掌握规则的权威 | **未来专项评估** |

## 5. 咩咩动画与交互

| 项目 | 官方仓库/资料 | 许可证 | 优势 | 风险 | Lumi 结论 |
|---|---|---|---|---|---|
| Rive React | https://github.com/rive-app/rive-react | MIT runtime | React Web/WASM wrapper；Rive 文件面向 Web、移动、桌面等 runtime；状态机适合咩咩 | Editor/export 与 runtime 许可分离；Free export 带 splash，CLI publish/push 每月有额度；资产未实测 | **有条件候选；SVG/CSS 为基础方案** |
| Rive pricing | https://rive.app/pricing | 商业服务条款 | 官方列出不同 seat/export/publish 计划 | 费用和套餐会变，正式资产制作前需确认 | **负责人预算批准前不承诺采购** |
| SVG/CSS | 浏览器原生技术 | 无独立 runtime license | 轻量反馈、布局动画、图标、进度反馈 | 复杂骨骼/状态机需大量手工工作 | **轻量交互直接采用** |
| Lottie Web | https://github.com/airbnb/lottie-web | MIT | 适合已有 JSON 动画资产 | 复杂交互状态机能力不如 Rive；维护节奏需持续观察 | **仅局部复用** |

## 6. 测试和未来封装

| 项目 | 官方仓库/资料 | 许可证 | 用途 | 限制 | Lumi 结论 |
|---|---|---|---|---|---|
| Vitest | https://github.com/vitest-dev/vitest | MIT | TS 单元测试、组件/服务测试 | 不代替真实浏览器 E2E | **采用** |
| Playwright | https://github.com/microsoft/playwright | Apache-2.0 | Chromium、Firefox、WebKit 浏览器自动化 | 自动化浏览器不等于所有实体设备/系统版本 | **Web E2E 首选** |
| GitHub Actions | https://github.com/features/actions | GitHub 服务条款；workflow 源码许可依仓库 | CI、构建、测试、发布 | Runner 环境不等于用户设备 | **采用** |
| Tauri | https://github.com/tauri-apps/tauri | Apache-2.0 / MIT（仓库双许可，依组件核验） | 后续桌面封装、Rust 系统能力 | 增加 Rust、WebView2、签名、更新和桌面测试 | **后续可选** |
| Electron | https://github.com/electron/electron | MIT | 后续桌面封装，Node/Chromium 生态 | 包体/内存和安全 IPC 维护成本 | **桌面备选** |
| Capacitor | https://github.com/ionic-team/capacitor | MIT | 将 Web 应用封装到 iOS/Android 并桥接原生能力 | 插件权限、商店审核、原生生命周期和真机测试仍不可省略 | **未来移动扩展候选** |

## 7. 关键官方证据与许可证核验链接

- IndexedDB、容量/驱逐、持久化 API、OPFS：  
  https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API  
  https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria  
  https://developer.mozilla.org/en-US/docs/Web/API/StorageManager  
  https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system
- PWA、Service Worker、Background Sync：  
  https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable  
  https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation  
  https://developer.mozilla.org/en-US/docs/Web/API/Background_Synchronization_API
- Dexie / Workbox / SQLite WASM：  
  https://github.com/dexie/Dexie.js  
  https://github.com/dexie/Dexie.js/blob/master/LICENSE  
  https://github.com/GoogleChrome/workbox  
  https://sqlite.org/wasm/doc/trunk/persistence.md
- PowerSync / Electric / RxDB：  
  https://github.com/powersync-ja/powersync-js  
  https://github.com/powersync-ja/powersync-js/blob/main/LICENSE  
  https://powersync.com/legal/licensing-terms  
  https://github.com/electric-sql/electric  
  https://github.com/pubkey/rxdb
- AI / 动画：  
  https://github.com/vercel/ai  
  https://github.com/vercel/ai/blob/main/LICENSE  
  https://github.com/colinhacks/zod  
  https://github.com/rive-app/rive-react  
  https://github.com/rive-app/rive-react/blob/main/LICENSE  
  https://rive.app/pricing
- 测试 / 封装：  
  https://github.com/vitest-dev/vitest  
  https://github.com/microsoft/playwright  
  https://github.com/tauri-apps/tauri  
  https://github.com/electron/electron  
  https://github.com/ionic-team/capacitor

## 8. 采用矩阵使用限制

1. 官方仓库/许可证链接是核验入口，不代表本次已完成依赖安装、许可证扫描或安全审计。
2. Release/Stars/Forks 随时间变化；实施时须重新核对稳定版本和维护状态，不可直接复制本报告中的旧版本号。
3. 浏览器 API “Baseline/Widely available”不代表在所有目标设备、隐私模式和低存储场景都可靠；必须测试配额、驱逐、持久化拒绝和数据恢复。
4. PowerSync、Electric、RxDB 都不能代替 Lumi 身份、授权、教学目标、证据和掌握规则。
5. SQLite WASM/OPFS、Rive 正式资产、Capacitor/Tauri/Electron 都未在 Lumi 项目中实测。
6. 任何第三方依赖正式采用前仍需 SBOM、传递依赖许可证、漏洞和维护活跃度审查。


## R2｜免费资源候选矩阵

| 候选 | 免费额度/许可快照 | 风险 | Lumi 定位 |
|---|---|---|---|
| Cloudflare Pages | 500 builds/月；静态请求免费无限 | Functions 另受 Workers 限制 | 静态前端候选 |
| Cloudflare Workers | 100k requests/day、10ms CPU/request | 达限拒绝/付费层 | 轻量 API 候选 |
| Cloudflare R2 | 10GB-month、1M Class A、10M Class B/月；egress 免费 | 超额存储/操作收费 | 媒体候选 |
| Neon PostgreSQL | 100 CU-hours/project、1GB DB、5GB egress | scale-to-zero、免费层限制 | 托管候选，供应商未定 |
| Supabase | 500MB DB、50k MAU、5GB egress、1GB storage | 闲置暂停；Free 不含自动备份/PITR | 仅验证候选 |
| Groq | 模型级 RPM/RPD/TPM/TPD | 429、额度/模型变化 | 免费池候选，不保证永久免费 |
| Hugging Face Inference | 当前 Free 用户无月度推理 credits | 需购买 credits/升级 | 不作为免费默认路由 |
| OpenAI API | 独立按模型/用量计费 | 可产生费用 | 不进入 free-only 默认池 |
| Google STT/TTS/Vision | 官方价格页列有限免费额度 | 超额按分钟/字符/feature 计费 | 可选、可暂缓 |
| Resend | 3k emails/月、100/day | 日限额/送达限制 | 非关键邮件候选 |
| Rive | Free 导出带 splash；每月 50 publish/push；Runtime MIT | 去 splash 需付费计划 | 有条件采用 |
| PostgreSQL | PostgreSQL License 宽松开源许可 | 软件免费不代表托管/备份/运维免费 | 技术推荐，未选供应商 |

- **Dexie**：首发 IndexedDB 推荐默认封装，Apache-2.0；Storage Port 隔离 API，可替换。
- **Rive**：有条件候选；Runtime MIT 不等于 Editor/导出全免费；SVG/CSS 为基础方案。
- **PostgreSQL**：开源数据库技术推荐，不等于已批准托管服务费用。
- 免费额度为动态快照；浏览器、PWA、跨设备、Rive 和真机兼容仍未在 Lumi 实测。


### 9.2 免费运营成本的解释和官方证据入口

用户使用成本必须为零；本矩阵列出的免费额度仅是项目可能使用的临时资源，不代表永久免费或容量保障。额度耗尽不得自动付费或要求用户充值；运营成本由项目侧识别和控制，当前未批准任何供应商或预算。

官方核验入口：
- Pages / Workers / R2: https://developers.cloudflare.com/pages/platform/limits/ ; https://developers.cloudflare.com/workers/platform/limits/ ; https://developers.cloudflare.com/r2/pricing/
- PostgreSQL 托管候选: https://neon.com/docs/introduction/plans ; https://supabase.com/pricing
- 模型 API: https://console.groq.com/docs/rate-limits ; https://huggingface.co/docs/inference-providers/pricing ; https://developers.openai.com/api/docs/pricing
- Google STT/TTS/Vision: https://cloud.google.com/speech-to-text/pricing ; https://cloud.google.com/text-to-speech/pricing ; https://cloud.google.com/vision/pricing
- 邮件: https://resend.com/pricing
- Rive: https://rive.app/pricing ; https://github.com/rive-app/rive-react/blob/main/LICENSE
- PostgreSQL license: https://www.postgresql.org/about/licence/

PostgreSQL 仅是数据库技术推荐，未选定 Neon、Supabase 或其他托管供应商，也未批准付费托管。免费额度和价格均需在部署日重新核验。
