# Lumi 微光｜开源技术候选项目矩阵

> 调研日期：2026-12-13  
> 指定产品基线：`88c4829e5b56fe76d740a3feaacf0c03b7960a4a`（`docs/product-architecture-boundary-clarification`）  
> 统计说明：Stars/Forks 为本次调研时 GitHub 页面/API 快照，动态变化；最近推送和 Release 日期以仓库可见信息为准。没有独立 Release 或许可证未被 GitHub 识别时明确标注。适配度是 Lumi 场景判断，不是项目质量排名。

## 1. 桌面应用与前端

| 项目 | GitHub / 主要用途 | 许可证 | 社区/维护证据（2026-12-13） | Windows 适配 | 优势 | 限制与风险 | Lumi 适配度 | 建议 |
|---|---|---|---|---|---|---|---|---|
| Tauri | https://github.com/tauri-apps/tauri；桌面应用壳、Rust IPC、权限能力 | Apache-2.0 | 约 113.6k Stars / 4.3k Forks；主分支 dev；推送 2026-12-13；稳定 v2.13.0（11-28）；v3.0.0-alpha.7（12-13，预发布路线） | 官方支持 Windows，使用 WebView2 | 体积/资源效率较好；Rust 本地服务；capabilities 可最小化授权 | Rust 开发门槛；WebView2 版本受系统影响；插件需审查 | 很高 | **直接采用 Tauri 2 stable；不采用 v3 alpha** |
| Electron | https://github.com/electron/electron；Chromium + Node 桌面运行时 | MIT | 约 124.3k Stars / 18.0k Forks；main；推送 12-13；v45.7.0 稳定版 12-09 | 官方支持 Windows 10+ x64/arm64 | 生态成熟、Node API、调试/测试工具丰富 | Chromium 随包分发，安装包和内存通常较大；主/渲染进程安全配置复杂 | 高（备选） | **备选，不作首选** |
| React | https://github.com/react/react；UI 组件模型 | MIT | 约 252.6k Stars / 51.9k Forks；main；推送 12-12；v19.3.1（10-14） | WebView2 中运行 | 生态成熟、复杂交互能力强、人才/工具丰富 | 不是完整桌面系统；需要设计系统和状态架构 | 很高 | **直接采用** |
| TypeScript | https://github.com/microsoft/TypeScript；静态类型系统 | Apache-2.0 | 约 112k Stars / 14.4k Forks；main；推送 12-12；仓库可见 v7.1-rc（12-04），稳定版本需按发布渠道核验 | 跨平台 | 减少 IPC、API、AI 输出结构错配 | 类型不等于运行时校验；仍需 Zod/Serde | 很高 | **直接采用** |
| Radix Primitives | https://github.com/radix-ui/primitives；可访问性 UI 原语 | MIT | 约 19.8k Stars / 1.4k Forks；main；推送 12-13；官方文档持续更新 | React/WebView2 | 无障碍、键盘和焦点行为、可定制 | 低层原语，需要自己做视觉层 | 很高 | **部分采用** |
| shadcn/ui | https://github.com/shadcn-ui/ui；可复制/可改造的组件源代码 | MIT | 约 130.5k Stars / 11.4k Forks；main；推送 12-10；shadcn@4.24.1（12-04） | React/WebView2 | 组件代码归项目掌控，便于统一品牌 | 不等同于一个独立运行时库；复制后需维护本地分支 | 很高 | **选择性采用组件源码** |
| Fluent UI | https://github.com/microsoft/fluentui；微软 React 组件和设计系统 | MIT（仓库资产/字体图标需额外许可检查） | 约 20.5k Stars / 3.0k Forks；master；推送 12-13；React v9 为稳定主线；仓库含 v8/v9 多包 | React/WebView2 | 专业桌面 UI、无障碍、数据密集控件 | 与 Radix/shadcn 同时大规模使用会产生两套样式/主题体系 | 中高（参考价值高） | **参考设计，不整套并用** |

## 2. 本地数据库、迁移与加密

| 项目 | GitHub / 主要用途 | 许可证 | 社区/维护证据 | Windows 适配 | 优势 | 限制与风险 | Lumi 适配度 | 建议 |
|---|---|---|---|---|---|---|---|---|
| SQLite | https://github.com/sqlite/sqlite；嵌入式关系数据库 | SQLite 核心 Public Domain；仓库构建脚本含少量 BSD 文件 | 约 11.4k Stars / 1.8k Forks；master；推送 12-13；官方以 Fossil 为主、GitHub 为镜像 | 原生 Windows | 单文件、事务、成熟、无服务进程、离线可用 | 默认不加密；写入并发有限；备份必须正确处理 WAL | 很高 | **直接采用** |
| SQLx | https://github.com/transact-rs/sqlx；Rust async SQL 工具包 | MIT OR Apache-2.0（双许可） | 约 17.9k Stars / 1.8k Forks；main；推送 12-13；无可确认的 GitHub Release | Windows Rust 支持 | SQLite/Postgres 等驱动、async、连接池、迁移、可选编译期查询检查 | 需要理解 async/migrations；SQLite 查询仍需合理控制写事务 | 高 | **首选 SQLite 访问层** |
| rusqlite | https://github.com/rusqlite/rusqlite；Rust SQLite 绑定 | MIT；bundled SQLite/SQLCipher 需检查各自许可 | 约 4.7k Stars / 543 Forks；master；推送 12-13；v0.44.0（12-10） | Windows 支持 | 直接、简单、可控 | 同步 API；需防止阻塞 Tauri async runtime | 高 | **SQLx 的备选** |
| Tauri SQL plugin | https://github.com/tauri-apps/plugins-workspace/tree/v2/plugins/sql；前端 SQL API / migrations | Apache-2.0 / MIT（依具体文件） | plugins-workspace 约 1.9k Stars / 663 Forks；v2 分支；SQL v2.7.0（11-30） | 官方文档列出 Windows ✓；SQLite feature | 快速接 SQLite、迁移能力成熟 | UI 获得直接 SQL 权限可能绕过领域授权；插件更新节奏需锁定 | 中 | **不用于核心业务 DB 的通用访问入口** |
| SQLCipher | https://github.com/sqlcipher/sqlcipher；SQLite 文件加密 | BSD-3-Clause（商业支持/产品选项另行核验） | 约 7.4k Stars / 1.4k Forks；master；推送 12-01 | Windows 可构建/集成 | AES-256 数据库文件加密 | 编译集成、密钥生命周期、备份/恢复和性能需要实测 | 中高（安全需求确定后） | **部分采用候选，先做威胁模型** |

## 3. 本地优先、同步与冲突处理

| 项目 | GitHub / 主要用途 | 许可证 | 社区/维护证据 | Windows 适配 | 优势 | 限制与风险 | Lumi 适配度 | 建议 |
|---|---|---|---|---|---|---|---|---|
| PowerSync JS / Tauri | https://github.com/powersync-ja/powersync-js；SQLite 本地数据库与后端同步 SDK | Apache-2.0（SDK）；Open Edition Service Apache-2.0；Cloud/Enterprise 高级能力商业条款 | 约 745 Stars / 109 Forks；main；推送 12-11；Tauri plugin 0.3.1（12-09） | Tauri v2 插件；Windows 可用路线，但 Tauri SDK 官方仍标 Alpha | SQLite、本地写队列、Sync Streams、自托管 Open Edition、多后端类型 | Tauri/Rust SDK Alpha；当前 connect 需 Rust connector；服务端数据源有明确支持列表；高级能力许可分层 | 中（未来潜力高） | **未来 PoC，不作首发依赖** |
| Electric | https://github.com/electric-sql/electric；Postgres read-path sync / Shapes | Apache-2.0 | 约 10.4k Stars / 401 Forks（GitHub 页面）；release 页面可见 client 1.5.28（09-09）等包；GitHub API 元数据重定向，推送时间未确认 | 客户端可以是 Web/桌面，但需自行持久化存储 | Postgres logical replication、按 Shape 部分复制、HTTP 协议、自托管 | Postgres only；主要是读路径同步，写入仍走应用 API；不是 SQLite 本地 DB 的完整替代 | 中 | **只作为未来实时投影/只读同步候选** |
| RxDB | https://github.com/pubkey/rxdb；本地优先数据库、复制插件 | Apache-2.0（核心；具体 Premium 包另行审查） | 约 23.5k Stars / 1.2k Forks；master；推送 12-13；v17.6.0（10-05） | 文档支持 Electron/Node 等混合环境；Tauri 需验证 | 响应式查询、复制插件、冲突处理概念丰富 | 生产级 SQLite Storage 属 Premium；不同 storage/adapter 的桌面支持需核验 | 中低 | **不采用为首发存储层；参考复制设计** |
| Yjs | https://github.com/yjs/yjs；CRDT 协作编辑数据类型 | MIT | 社区活跃；具体最新 release/Stars 本次未作为决策依据 | JS/WebView2 | 适合协作文本、画布等并发编辑 | 不替代业务权限、撤权、掌握规则；引入额外协议和 tombstone 管理 | 低（首发） | **不采用，除非出现真正协作编辑需求** |
| Automerge | https://github.com/automerge/automerge；CRDT 本地优先数据结构 | MIT | 项目持续维护；本次未核实最新 Release/Stars 数值 | Rust/JS 可用路线 | 离线并发合并能力 | 学习记录/目标/权限并非都适合自动合并；删除与权限仍需业务规则 | 低（首发） | **仅参考，不引入 CRDT** |

## 4. AI 模型、结构化输出与 Agent 编排

| 项目 | GitHub / 主要用途 | 许可证 | 社区/维护证据 | Windows 适配 | 优势 | 限制与风险 | Lumi 适配度 | 建议 |
|---|---|---|---|---|---|---|---|---|
| Vercel AI SDK | https://github.com/vercel/ai；TS 模型供应商适配、流式、工具、结构化输出 | Apache-2.0 | 约 28.5k Stars / 5.9k Forks；main；推送 12-12；ai@7.1.5（12-12） | 服务端 Node/TS；不建议桌面 renderer 持密钥直连 | 多供应商 provider、streaming、tool calling、Zod/JSON Schema 输出 | 不提供 Lumi 的身份/教学规则；API/供应商适配仍需版本锁定 | 很高 | **部分采用，放在服务端 AI Gateway** |
| Zod | https://github.com/colinhacks/zod；TypeScript 运行时 schema 校验 | MIT | 约 44.6k Stars / 2.4k Forks；main；推送 12-12；v4.6.7（10-12） | JS/TS | 校验 AI 输出、IPC DTO、API 请求 | 只校验结构，不证明事实正确/依据有效 | 很高 | **直接采用** |
| LangChain.js | https://github.com/langchain-ai/langchainjs；模型/检索/工具抽象 | MIT | 约 18.4k Stars / 3.5k Forks；main；推送 12-11；12-10 有供应商包 release | Node/TS | 工具和检索集成丰富 | 抽象层和依赖较多；不应承接教学权威规则 | 中 | **首发不采用，专项场景再评估** |
| LangGraph.js | https://github.com/langchain-ai/langgraphjs；可恢复有状态 Agent 图编排 | MIT | 活跃主线；本次未确认独立 latest release | Node/TS | 长任务、检查点、人机协作 | Agent 状态/控制面不能替代产品领域状态；增加运维与测试面 | 中 | **仅未来复杂 Agent 编排参考** |

## 5. 咩咩动画与角色运行时

| 项目 | GitHub / 主要用途 | 许可证 | 社区/维护证据 | Windows 适配 | 优势 | 限制与风险 | Lumi 适配度 | 建议 |
|---|---|---|---|---|---|---|---|---|
| Rive React | https://github.com/rive-app/rive-react；React Rive runtime | MIT（runtime） | 约 1.2k Stars / 63 Forks；main；推送 12-10；v4.43.0（12-10） | Web runtime 在 WebView2 中运行；官方另有 Windows/C++ runtime | State Machines、监听器、数据绑定、交互动画；runtime 无 royalty | Editor/export 是独立商业产品；Free 导出带 splash，去除 splash 需付费计划；资产制作有持续成本 | 很高 | **咩咩主角色首选，先确认 Editor 条款** |
| Lottie Web | https://github.com/airbnb/lottie-web；After Effects JSON 动画播放器 | MIT | 约 32.9k Stars / 3.0k Forks；master；最近可见推送 2025-09-01；无可确认近期 Release | WebView2 | 静态/循环动画资产多，生态广 | 本次调研最近推送超过一年；状态机/角色交互不如 Rive 直接 | 中 | **仅局部复用已有资产** |
| SVG/CSS | 浏览器原生技术，无单一仓库 | 无额外第三方运行时许可证；素材/字体仍需审查 | Web 标准持续维护 | WebView2 原生支持 | 轻量、易调样式，适合微交互 | 复杂角色动画手工维护成本高 | 高（辅助） | **直接用于简单 UI 动效** |

## 6. 测试、自动化与发布

| 项目 | GitHub / 主要用途 | 许可证 | 社区/维护证据 | Windows 适配 | 优势 | 限制与风险 | Lumi 适配度 | 建议 |
|---|---|---|---|---|---|---|---|---|
| Vitest | https://github.com/vitest-dev/vitest；TS/Vite 单元测试 | MIT | 约 17.7k Stars / 2.3k Forks；main；推送 12-12；v5.1.2 稳定（11-25），v5.2 beta（12-10） | Windows runner | 与 Vite/TS 生态结合紧密，运行快 | 不是桌面原生 E2E 测试 | 很高 | **直接采用稳定版** |
| Playwright | https://github.com/microsoft/playwright；Web E2E 自动化 | Apache-2.0 | 约 102.4k Stars / 7.2k Forks；main；推送 12-12；v1.66.0（12-10） | Windows | 浏览器自动化、截图、跨浏览器 | Tauri 原生 IPC/桌面窗口需配合 WebDriverIO；Electron 支持在官方文档中标为 experimental | 很高 | **采用 Web 层测试；桌面与 Tauri 配合使用** |
| WebdriverIO Tauri Service | https://github.com/webdriverio/tauri-service；Tauri 桌面 E2E | MIT（需按当前仓库 LICENSE 复核） | WebdriverIO 维护的官方推荐集成；版本随 WDIO 生态更新 | Windows/macOS/Linux；Windows 可用 tauri-driver/Edge WebDriver | 可驱动真实 Tauri 应用，访问 Tauri API、日志和 IPC mock | 环境搭建比纯浏览器测试复杂 | 很高 | **Tauri 真机自动化首选** |
| Tauri Action | https://github.com/tauri-apps/tauri-action；GitHub Actions 构建发布 Tauri | MIT | 约 1.6k Stars / 230 Forks；dev；推送 12-13 | GitHub Windows runner | 自动打包、Release 发布 | 不能替代真机测试；签名密钥管理需单独配置 | 高 | **采用 CI 构建/发布** |
| Tauri Updater | https://github.com/tauri-apps/plugins-workspace/tree/v2/plugins/updater；签名更新 | Apache-2.0 / MIT（按文件） | updater v2.14.1（10-28）；plugins-workspace 活跃 | Windows | 更新签名校验、平台更新能力 | 私钥丢失/泄漏风险；数据迁移失败需应用层恢复 | 高 | **采用前完成密钥托管和恢复设计** |
| GitHub Actions | https://github.com/features/actions；CI/CD 托管工作流 | GitHub 服务条款；workflow 源码按仓库许可 | Windows hosted runners 可用于构建/测试 | Windows runner | 自动 lint、测试、构建、签名发布 | 托管 runner 不是用户真实 PC；配额/供应链/Secrets 需治理 | 很高 | **直接采用** |

## 7. 重点项目证据链接

### 桌面与 UI
- Tauri 稳定版 Release：https://github.com/tauri-apps/tauri/releases （v2.13.0，2026-11-28）；Tauri 3 alpha 同页可见，需区分预发布。
- Tauri WebView2 说明：https://tauri.app/reference/webview-versions/
- Tauri capabilities：https://v2.tauri.app/security/capabilities/
- Tauri Windows prerequisites：https://v2.tauri.app/start/prerequisites/
- Electron Releases：https://github.com/electron/electron/releases （v45.7.0，2026-12-09）
- Electron Windows 支持：https://github.com/electron/electron#platform-support
- React Releases：https://github.com/react/react/releases （v19.3.1，2026-10-14）
- Radix：https://github.com/radix-ui/primitives
- shadcn/ui：https://github.com/shadcn-ui/ui
- Fluent UI：https://github.com/microsoft/fluentui

### 数据与同步
- SQLite License：https://github.com/sqlite/sqlite/blob/master/LICENSE.md
- SQLite Backup API：https://sqlite.org/backup.html
- SQLx：https://github.com/transact-rs/sqlx
- rusqlite：https://github.com/rusqlite/rusqlite
- Tauri SQL plugin v2 docs：https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/sql/README.md
- PowerSync Tauri README：https://github.com/powersync-ja/powersync-js/blob/main/packages/tauri/README.md
- PowerSync Tauri Alpha announcement：https://releases.powersync.com/announcements/introducing-the-powersync-tauri-sdk-alpha
- PowerSync licensing：https://powersync.com/legal/licensing-terms
- Electric README：https://github.com/electric-sql/electric
- Electric Postgres sync docs：https://electric.ax/sync/postgres-sync
- RxDB SQLite storage docs：https://github.com/pubkey/rxdb/blob/master/docs-src/docs/quickstart.md
- SQLCipher：https://github.com/sqlcipher/sqlcipher

### AI、动画、测试与发布
- Vercel AI SDK：https://github.com/vercel/ai
- AI SDK License：https://github.com/vercel/ai/blob/main/LICENSE
- LangChain.js：https://github.com/langchain-ai/langchainjs
- LangGraph.js：https://github.com/langchain-ai/langgraphjs
- Zod：https://github.com/colinhacks/zod
- Rive React：https://github.com/rive-app/rive-react
- Rive runtime license：https://github.com/rive-app/help-center/blob/master/runtimes/overview.md
- Rive pricing/export terms：https://rive.app/pricing
- Lottie Web：https://github.com/airbnb/lottie-web
- Vitest：https://github.com/vitest-dev/vitest
- Playwright：https://github.com/microsoft/playwright
- Electron automated testing：https://www.electronjs.org/docs/latest/tutorial/automated-testing
- Tauri WebDriver testing：https://tauri.app/develop/tests/webdriver/
- Tauri updater：https://v2.tauri.app/plugin/updater/
- Tauri Windows signing：https://tauri.app/distribute/sign/windows/

## 8. 使用矩阵的注意事项

1. Stars/Forks 仅表示社区关注度，不能替代安全、维护和适配验证。
2. 许可证需要针对实际安装版本和完整依赖树再次扫描；不能只看主仓库 LICENSE。
3. Tauri 2 stable 与 Tauri 3 alpha 不可混为一谈。
4. PowerSync Tauri SDK 虽有近期版本，但 README 仍标 Alpha；版本发布不等于生产成熟度承诺。
5. RxDB 的核心 Apache-2.0 不代表其生产 SQLite Storage 也完全免费开源。
6. Rive runtime MIT 不代表 Rive Editor/导出套餐免费无条件。
7. 本矩阵没有把所有候选项目全部安装运行；兼容性描述是官方文档/仓库证据加产品适配判断，需在实施前进行 PoC。

## 9. 停止点

本矩阵属于技术调研文档，未经产品负责人审核不构成技术批准。未授权应用代码修改、依赖安装、原型、安装包或开发；不得合并 PR #1 至 #5。
