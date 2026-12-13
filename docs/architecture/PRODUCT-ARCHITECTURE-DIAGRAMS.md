# Lumi 微光｜产品架构图与模块关系图

- 任务编号：PRODUCT-ARCHITECTURE-BOUNDARY-DESIGN
- 参考产品需求基线：09f47392fe3600a15a058ca3b854a2b0277f3a84
- 本文件性质：产品领域关系图；不代表技术部署图或进程/服务拆分
- 关联主文档：docs/architecture/PRODUCT-ARCHITECTURE-BOUNDARIES.md
- 状态：设计稿，待产品负责人审核

## 1. Lumi 整体产品架构图

~~~mermaid
flowchart TB
    subgraph USER["用户与交互入口"]
        P["家长端 / 家长模式"]
        C["孩子端 / 孩子模式"]
        M["咩咩伙伴交互"]
    end
    subgraph ID["A｜家庭身份与授权"]
        IAM["家庭 / 监护人 / 学习者身份"]
        AUTH["关系、权限、密码与会话授权"]
    end
    subgraph LEARN["B + C｜目标课程与教学权威"]
        GOAL["学习目标 / 课程 / 教材版本"]
        RULE["教学规则 / 先修约束 / 任务规则"]
        EVID["原始学习证据 / 有效性检查"]
        MASTERY["规则计算的掌握状态与历史"]
    end
    subgraph EXPERIENCE["D｜探险与创作体验"]
        EXP["探险地图与五环节"]
        CONTENT["故事 / 挑战 / 受控互动 / 成果收藏"]
    end
    subgraph AI["E + H｜伙伴与 AI 能力"]
        PARTNER["咩咩人格 / 对话 / 状态 / 获准记忆"]
        SKILLS["沟通 / 讲解 / 出题 / 故事 / 兴趣适配等技能"]
        MODEL["模型调用与候选内容"]
        CHECK["按风险分层的内容检查"]
    end
    subgraph CARE["F｜生活关注与安全"]
        OBS["生活事件 / 关注候选 / 来源与推断标记"]
        SAFE["独立安全流程 / 可信成年人求助"]
    end
    subgraph PARENT["G｜家长查看与报告"]
        REPORT["学习报告 / 成长关注"]
        PLANET["知识星球（只读掌握状态投影）"]
        PRIVACY["分享授权 / 更正 / 导出 / 删除入口"]
    end
    subgraph DATA["I｜数据连续性"]
        LOCAL["本地记录 / 文件与作品"]
        OFFLINE["离线任务 / 同步队列 / 冲突处理"]
        BACKUP["备份 / 恢复 / 删除传播"]
    end
    P --> IAM
    C --> IAM
    M --> IAM
    IAM --> AUTH
    AUTH --> GOAL
    AUTH --> OBS
    AUTH --> LOCAL
    GOAL --> RULE
    RULE --> EXP
    RULE --> SKILLS
    SKILLS --> MODEL
    MODEL --> CHECK
    CHECK --> CONTENT
    CONTENT --> EXP
    EXP --> EVID
    RULE --> EVID
    EVID --> MASTERY
    PARTNER <--> SKILLS
    PARTNER <--> M
    EXP <--> C
    EVID --> LOCAL
    MASTERY --> PLANET
    MASTERY --> REPORT
    OBS --> REPORT
    SAFE --> OBS
    OBS --> SAFE
    PRIVACY --> AUTH
    PRIVACY --> LOCAL
    LOCAL <--> OFFLINE
    OFFLINE <--> BACKUP
    LOCAL --> REPORT
    LOCAL --> EXP
~~~

读图说明：
- 所有入口都受身份与授权约束。
- 目标/课程与教学规则约束探险任务和 AI 生成。
- AI 输出先作为候选内容，经过必要检查后才能进入体验。
- 原始证据进入教学规则系统；掌握状态由规则系统形成。
- 知识星球和报告是只读/授权展示投影，不是掌握状态来源。
- 生活观察与安全处理分开，安全路径不等同于普通家长报告。
- 数据连续性保证本地、离线、同步和备份中的归属与历史。

## 2. 核心权威关系图

~~~mermaid
flowchart LR
    AUTH["身份与授权"]
    GOAL["有权限用户确认的目标"]
    CURR["课程 / 先修约束"]
    RULE["教学规则系统"]
    AI["AI / 咩咩候选生成"]
    EXP["探险体验"]
    RAW["原始作答与作品证据"]
    VALID["证据有效性检查"]
    STATE["掌握状态"]
    VIEW["知识星球 / 家长报告"]
    AUTH --> GOAL
    AUTH --> CURR
    GOAL --> RULE
    CURR --> RULE
    RULE --> AI
    AI --> EXP
    RULE --> EXP
    EXP --> RAW
    RULE --> VALID
    RAW --> VALID
    VALID --> STATE
    STATE --> VIEW
    AI -. "不能直接写入" .-> STATE
    AI -. "不能修改" .-> GOAL
    EXP -. "不能直接决定" .-> STATE
    VIEW -. "不反向产生事实" .-> STATE
~~~

关键规则：AI 可以影响表达与内容形式；不能跨过规则系统写入目标、证据有效性或掌握状态。

## 3. 咩咩、技能和教学规则的关系

~~~mermaid
flowchart TB
    RULE["教学规则系统<br/>任务范围 / 知识点 / 先修 / 证据要求"]
    CONTEXT["获准的当前任务上下文"]
    ROUTER["AI 技能选择与调度"]
    MEIMEI["咩咩伙伴人格与对话"]
    SKILLS["讲解 / 故事 / 趣味出题 / 兴趣适配 / 价值引导"]
    CANDIDATE["候选题目 / 讲解 / 故事 / 互动参数"]
    ITEMCHECK["独立题目有效性检查"]
    SOURCE["课程资料 / 可靠知识来源"]
    BASIS["独立、可追溯的答案依据"]
    RUBRIC["依据任务目标与独立依据、在孩子作答前固定的评分规则 / 任务版本"]
    QUALITY["按风险分层检查与关键依据核验"]
    CHILD["孩子看到的探险互动"]
    RESULT["孩子原始回答 / 作品"]
    AIHELP["AI 辅助分析开放式回答 / 错误候选"]
    EVIDENCE["规则系统接收并验证证据"]
    MASTERY["规则系统计算掌握状态"]
    RULE --> CONTEXT
    CONTEXT --> ROUTER
    MEIMEI <--> ROUTER
    ROUTER --> SKILLS
    SKILLS --> CANDIDATE
    CANDIDATE --> ITEMCHECK
    SOURCE --> BASIS
    ITEMCHECK --> RUBRIC
    BASIS --> RUBRIC
    RUBRIC --> QUALITY
    QUALITY --> CHILD
    CHILD --> RESULT
    RESULT --> AIHELP
    AIHELP --> EVIDENCE
    ITEMCHECK --> EVIDENCE
    BASIS --> EVIDENCE
    RUBRIC --> EVIDENCE
    RULE --> EVIDENCE
    EVIDENCE --> MASTERY
~~~

技能可由同一模型按需执行，不要求一个技能对应一个独立模型或部署单元。技能是能力组织方式，不是教学权限主体。

## 4. 生活关注与安全的双通道图

~~~mermaid
flowchart TD
    SOURCE["孩子表达 / 明确分享 / 允许的观察情境"]
    CLASSIFY["来源区分与初步分类"]
    UNCERTAIN["AI 推断？标记可信度与待确认"]
    NORMAL["普通生活关注候选"]
    PRIVATE["普通私人交流"]
    RISK["疑似安全风险"]
    CONFIRM["按待定规则确认、纠错或撤回"]
    PARENT["按授权形成必要家长关注提醒"]
    SAFETY["独立安全处理流程"]
    TRUST["可信成年人求助路径"]
    GUARDIAN["监护人可能涉事？"]
    NOAUTO["不得自动通知该监护人"]
    SOURCE --> CLASSIFY
    CLASSIFY --> UNCERTAIN
    UNCERTAIN --> NORMAL
    CLASSIFY --> PRIVATE
    CLASSIFY --> RISK
    PRIVATE -->|"默认不进入报告"| PRIVATE
    NORMAL --> CONFIRM
    CONFIRM --> PARENT
    RISK --> SAFETY
    SAFETY --> TRUST
    SAFETY --> GUARDIAN
    GUARDIAN -->|"是"| NOAUTO
~~~

普通关注提醒和安全风险处置必须分开。监护人可能涉事时，不得机械地把风险通知发给该监护人。

## 5. 多学习者隔离图

~~~mermaid
flowchart TB
    FAMILY["家庭空间"]
    G1["监护人授权关系"]
    ACTOR["当前操作者身份（需确认）"]
    PROFILE["选择目标学习者档案"]
    TARGET["目标学习者身份"]
    AUTHZ["按操作者 + 目标学习者 + 操作目的校验授权"]
    L1["学习者 A"]
    L2["学习者 B"]
    A["A 的独立数据域"]
    B["B 的独立数据域"]
    A1["对话 / 记忆 / 兴趣"]
    A2["目标 / 课程 / 题目 / 答案依据 / 评分 / 证据 / 掌握"]
    A3["作品 / 生活关注 / 报告"]
    A4["缓存 / 后台任务 / 离线队列 / 备份"]
    B1["对话 / 记忆 / 兴趣"]
    B2["目标 / 课程 / 题目 / 答案依据 / 评分 / 证据 / 掌握"]
    B3["作品 / 生活关注 / 报告"]
    B4["缓存 / 后台任务 / 离线队列 / 备份"]
    CHECK["每次访问均校验学习者归属与授权"]
    FAMILY --> G1
    FAMILY --> L1
    FAMILY --> L2
    L1 --> A
    L2 --> B
    A --> A1
    A --> A2
    A --> A3
    A --> A4
    B --> B1
    B --> B2
    B --> B3
    B --> B4
    ACTOR --> AUTHZ
    PROFILE --> TARGET
    TARGET --> AUTHZ
    G1 --> AUTHZ
    AUTHZ --> CHECK
    CHECK --> A
    CHECK --> B
~~~

此图表达逻辑隔离边界，不代表具体数据库或存储分区方案。选择档案只确定目标学习者空间，不证明操作者真实身份或授予访问权；家庭关系、共用设备和前端状态均不能替代逐项授权。学习者身份在基础产品模型中不永久依附于监护人；成年人自主学习和教师等角色属于长期扩展原则，不代表首发立即实现。

## 6. 在线与离线连续性图

~~~mermaid
flowchart TD
    ONLINE["在线：规则可用、授权有效"]
    AI["按授权调用 AI / 内容检查"]
    LOCAL["本地保存任务、证据、作品"]
    OFFLINE["离线：已下载资料与允许任务"]
    QUEUE["带学习者归属、版本和唯一事件标识的待同步队列"]
    RECONNECT["恢复联网"]
    AUTHCHECK["重新校验授权与删除状态"]
    SYNC["幂等同步与冲突检测"]
    RESOLVE["保留原始记录 / 待处理冲突"]
    VIEW["更新报告和知识星球投影"]
    ONLINE --> AI
    AI --> LOCAL
    LOCAL --> OFFLINE
    OFFLINE --> QUEUE
    QUEUE --> RECONNECT
    RECONNECT --> AUTHCHECK
    AUTHCHECK --> SYNC
    SYNC --> RESOLVE
    RESOLVE --> VIEW
~~~

离线记录可以先保存，但不能绕过规则要求生成不可信的掌握结论。同步前必须重新检查权限、授权撤销和删除状态。

## 7. 模块依赖清单

| 模块 | 必须依赖 | 不得依赖/不得由其决定 |
|---|---|---|
| 家庭身份与授权 | 家庭关系、身份凭证、授权规则 | 不依赖 UI 显隐作为权限 |
| 目标与课程 | 身份授权、课程来源与版本 | 不依赖模型自由文本作为正式目标 |
| 教学规则与证据 | 目标课程、任务版本、答案/评分依据 | 不依赖咩咩口头判断掌握 |
| 探险与创作 | 教学任务、通过检查的候选内容、学习者上下文 | 不得自行决定知识状态 |
| 咩咩伙伴 | 当前学习者授权、当前任务上下文、允许的记忆 | 不直接依赖/读取其他学习者数据 |
| AI 技能调度 | 授权上下文、规则约束、内容风险要求 | 不拥有规则系统写权限 |
| 生活观察与安全 | 来源记录、分享授权、安全策略 | 不把普通家长报告作为安全处置 |
| 家长端与报告 | 权限授权、教学状态、可分享生活关注 | 不从 UI 事件或模型文案推断事实 |
| 数据连续性 | 记录归属、版本、授权和删除状态 | 不更改领域事实含义或覆盖历史 |

## 8. 说明与限制

1. 图中的模块是产品领域，不等于微服务、进程或代码包。
2. AI 技能可共享模型能力；产品职责边界不能因共用模型而合并。
3. 任何待决定的实施参数不得从图中推导为已批准范围。
4. 本文件不包含技术栈、数据库、模型供应商或开源项目选择。
