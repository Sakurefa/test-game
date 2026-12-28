# Astra project work log — index

> 本文件是当前状态索引，不是历史流水账。具体执行过程见 Astra/WORKFLOWS/；设计依据见 Astra/DISCUSSIONS/；强制原则见 Astra/IMPORTANT_PRINCIPLES/。

## Repository snapshot (2026-11-23)

- Repository: https://github.com/Sakurefa/test-game
- Branch: main
- Functional boundary-cleanup commit: [7c441c0b3dd59406bd127947fbfc904c1e8dc7a1](https://github.com/Sakurefa/test-game/commit/7c441c0b3dd59406bd127947fbfc904c1e8dc7a1).
- CI-generated Renderer output baseline: [a2d90f588de220276bc476aab28cbe795e625df9](https://github.com/Sakurefa/test-game/commit/a2d90f588de220276bc476aab28cbe795e625df9).
- Latest Astra global-foundation handoff documentation commit: [13fe59303ce78d45cd473c48ad2cc5902ea17143](https://github.com/Sakurefa/test-game/commit/13fe59303ce78d45cd473c48ad2cc5902ea17143).
- Latest Engine code commit: [e49c0b2c5955d979ecfd56fea928f38c93495faf](https://github.com/Sakurefa/test-game/commit/e49c0b2c5955d979ecfd56fea928f38c93495faf), adding per-rule/per-group population Need evaluation, optional request sourceId provenance and conditional population helper injection; prior [11226f0](https://github.com/Sakurefa/test-game/commit/11226f0af016db4f13679d5066a6ad5d2e3f287a) established Need Rule content and Tag matching.
- Latest species-direction documentation commit: [b19df9ce7c706b91b82363e063ff32e98a195403](https://github.com/Sakurefa/test-game/commit/b19df9ce7c706b91b82363e063ff32e98a195403).
- Latest source CI: [45163818200](https://github.com/Sakurefa/test-game/actions/runs/45163818200), success; 251/251 tests passed, Electron/Simulation syntax, Simulation/Mod Loader tests, Renderer build and generated-renderer steps all succeeded. The first integration-test attempt had one strict floating-point assertion error plus an intermittent existing Core market Hook 50ms timeout; the assertion now uses tolerance, and no timeout was changed. Local Node tests/build were not run.
- Earlier direction-documentation CI: [45155199026](https://github.com/Sakurefa/test-game/actions/runs/45155199026), success; syntax check, all tests and Renderer build succeeded. The 2026-11-23 global-foundation handoff docs CI [45166274413](https://github.com/Sakurefa/test-game/actions/runs/45166274413) is in progress at the time of this update.
- CI-generated follow-up commit a2d90f5 only updates dist/assets/index-BU1AwfrZ.js and dist/index.html; it contains generated Renderer output, not additional simulation source changes.
- No local tests/build were executed in this session. User-side Windows GUI acceptance remains outstanding. CI results do not prove user-device launch behavior.

## Mandatory principles and reading order

Read AGENTS.md → Astra/README.txt → WORKING_MEMORY.txt → this index → both:
- Astra/IMPORTANT_PRINCIPLES/【最高优先级重要原则】AK 原则.txt
- Astra/IMPORTANT_PRINCIPLES/【最高优先级重要原则】MOD 化原则.txt

Then read only relevant discussions and workflow records. The user owns project direction; inspection/recommendation does not authorize unrelated changes.

## Workflow archive

Files use YYYY-MM-DD_NN_topic.txt; NN is one shared chronological sequence per date.
- 2026-11-20: 01
- 2026-11-21: 01–08
- 2026-11-22: 01–17
- 2026-11-23: 01–12

Latest 2026-11-23 records:
- Astra/WORKFLOWS/2026-11-23_04_tag-based-population-needs-design.txt
- Astra/WORKFLOWS/2026-11-23_05_need-allocation-policy-interface.txt
- Astra/WORKFLOWS/2026-11-23_06_engine-mod-boundary-cleanup.txt
- Astra/WORKFLOWS/2026-11-23_07_shared-stockpile-allocation-engine-contract.txt
- Astra/WORKFLOWS/2026-11-23_08_species-based-population-matching-foundation.txt
- Astra/WORKFLOWS/2026-11-23_09_population-tag-mapping-foundation.txt
- Astra/WORKFLOWS/2026-11-23_10_population-need-rule-contract-foundation.txt
- Astra/WORKFLOWS/2026-11-23_11_population-need-line-and-request-provenance.txt
- Astra/WORKFLOWS/2026-11-23_12_population-need-mod-request-integration-test.txt

Key boundary discussion:
- Astra/DISCUSSIONS/Engine 与 Mod 边界清单.txt
- Astra/DISCUSSIONS/关于现状.txt
- Astra/DISCUSSIONS/经济系统设计.txt
- Astra/DISCUSSIONS/Trigger System 与系统 Event 架构.txt
- Astra/DISCUSSIONS/关于接下来的工作.txt

## Current Engine snapshot

- World schema 9; legacy schemas 1–8 migrate to 9.
- Population groups are authoritative per colony; scalar population is a derived compatibility projection. Group split/merge/dimension updates exist. `matchPopulationDimensionCategories` selects OR categories within one Mod-defined dimension and returns their exact headcount; independent dimensions do not imply joint distributions.
- Engine Formula service has no built-in gameplay defaults; API v4 Mods register versioned formulas through manifest [formulas]. Engine executes, injects named random streams, and audits inputs/steps/modifiers/random draws/results.
- Engine System Registry owns only generic cadence/order/dependency execution. API v4 Mods declare recurring systems in manifest [systems].
- Core is API v4 and provides four baseline systems in mods/core/scripts/simulation.js: weekly production, daily aggregate-population needs, daily market pricing and daily war chronology. The script is Mod-owned game behavior, not Engine foundation code. Content, formulas' balance parameters, opening finance data and player text remain in Core INI.
- Fresh-world financial initialization requires Mod-defined currencies/accounts and balanced opening balances. Historical CR/player-main/system-treasury initialization is isolated in a legacy-save migration function.
- Engine retains campaign clock, named random streams, catalog/INI loading and validation, population-group mechanics, Mod Runtime, command/event/trigger/resolution/settlement protocols, bounded Effects, save migration and atomic candidate-world day commits.
- Core Mod has no Engine scheduler, formula engine, Event Bus, Trigger Queue, low-level persistence or runtime storage implementation.

## Current gameplay foundation and non-goals

- Core currently keeps the transitional colony-aggregate daily-need rule: population × commodity.daily_need_per_thousand, stock-limited shared inventory consumption, requested/consumed/unmet/satisfaction reporting. It is not group Tag Need or a group-level allocation policy.
- Shared-stock execution is implemented as the generic Mod Effect `colony.stockpile.allocate`. Mod submits the allocation plan; Engine validates complete request coverage, per-request bounds and per-commodity inventory conservation, then applies and audits the result. No Engine allocation policy or fallback exists.
- The generic population module provides exact matching within one Mod-defined dimension; Catalog supports population_tag and population_need_rule. API v4 Hooks evaluate one rule against one group as an independent demand line; unknown shares remain null. Allocation requests may carry optional sourceId; per-request outcomes preserve provenance and same-commodity requests remain separate. A test Mod now verifies the full Hook → demand line → request → allocation Effect → audit path, with an explicitly fixture-only policy (separate request per rule/group and fail on unknown). Core still uses colony-aggregate Needs; formal overlap/unknown/shortage policy, explicit joint shares and a Core group-level consumer remain unresolved.
- No full cargo logistics, energy generation/capacity/storage/scheduling, cross-colony migration/robot transfer, ownership/lease framework.
- engine/queries.cjs retains read-only data projections for the current Core world model. Effect whitelist remains a bounded state-transition interface, not an arbitrary World patch.

## Confirmed design constraints

- Pop Group race/species categories are Mod-defined. Different races may have different Needs through Mod-defined Tags and rules; Engine does not predefine life-form population types or infer Needs from a race ID.
- Production capacity is not inferred from species labels or raw population totals; labor, automation and other contributors need explicit Mod-defined data.
- Energy is location/technology/capacity constrained; future design must distinguish generation, available supply, consumption/allocation, storage and transportable energy.
- Interstellar travel, gates and mixed transport exist; inhospitable colonies are possible but local self-sufficiency may be very expensive.
- Population location, political jurisdiction, origin, employment and ownership are separate relations. Employment references resident groups; it must not create a second population ledger.

Next work: define actual Mod-owned semantics for overlapping Need rules (accumulate / duplicate / modifier / conflict / exclusive), handling unknown population shares, and what happens under stock shortage. The test fixture's separate-request / fail-on-unknown behavior is illustrative only, not a project default. Only connect Core group requests after actual Core population data and its allocation policy are defined. Never infer joint population from marginal dimensions; Engine adds no rationing default.

## Verification and acceptance

Code commits: [0b253ab](https://github.com/Sakurefa/test-game/commit/0b253ab23eaf8e82cb1b0d0a3ad4222714a54ae2) added the shared-stock allocation contract; [29945fc](https://github.com/Sakurefa/test-game/commit/29945fc7e61bc9def4c03fa72a22ac55c582dea2) fixed allocation ID validation and test integration; [26641ef](https://github.com/Sakurefa/test-game/commit/26641ef625e3ad3c1c980b07a3075b61b3f43df8) added exact one-dimension matching; [bee6505](https://github.com/Sakurefa/test-game/commit/bee65051bce21cebdf85372d620c68ac3d418ef8) added population Tag mappings; [11226f0](https://github.com/Sakurefa/test-game/commit/11226f0af016db4f13679d5066a6ad5d2e3f287a) added Need Rule descriptors and the Hook matching helper. CI [45158883203](https://github.com/Sakurefa/test-game/actions/runs/45158883203) succeeded on retry: 249/249 tests passed. The initial attempt had a transient pre-existing 50ms Core market Hook timeout; no timeout limit was changed. Direction docs commit [b19df9c](https://github.com/Sakurefa/test-game/commit/b19df9ce7c706b91b82363e063ff32e98a195403) also passed CI [45155199026](https://github.com/Sakurefa/test-game/actions/runs/45155199026). The earlier allocation run 45151047812 exposed an uppercase-ID validation issue and strict floating-point/test-load problems; those were corrected in 29945fc. No local Node tests/build were run. User-side Windows GUI acceptance remains outstanding.


Latest population Need implementation: [e49c0b2](https://github.com/Sakurefa/test-game/commit/e49c0b2c5955d979ecfd56fea928f38c93495faf). API v4 evaluates one Need Rule per Pop Group; shared-stock requests retain optional sourceId provenance and separate same-commodity request outcomes. CI [45161571754](https://github.com/Sakurefa/test-game/actions/runs/45161571754) passed 250/250 tests. See Astra/WORKFLOWS/2026-11-23_11_population-need-line-and-request-provenance.txt. Local Node tests/build were not run; Windows GUI acceptance remains outstanding.

Latest Need integration-test commit: [14477c8](https://github.com/Sakurefa/test-game/commit/14477c8acc1f4c34edf06e749ba0f3e598f27e02), adding an end-to-end test fixture for Rule × Group evaluation, provenance-bearing stockpile requests and allocation audit. CI [45163818200](https://github.com/Sakurefa/test-game/actions/runs/45163818200) passed 251/251 tests. The test's separate-request and fail-on-unknown choices are fixture-only. See Astra/WORKFLOWS/2026-11-23_12_population-need-mod-request-integration-test.txt.

## 全局地基审视：下一阶段工作入口（2026-11-23）

用户已明确：下一轮新对话先讨论“下一个方向”的详细需求；在选定方向前，先以全局 Engine 地基为视角盘点，不把近期 Population Need 工作误当成项目唯一主线。当前尚未批准具体施工方向。

建议审视范围（不是已排定的施工顺序）：
1. **生产与商品经济**：商品/配方/库存及 Core 基线生产已有；建筑实体与生产能力、投入产出链、生产规模/容量、品质批次等仍需按真实消费者逐项审视。
2. **建筑与劳动力**：人口群体基础已有；建筑雇佣关系、就业人数、岗位/劳动力需求、工资与建筑条件结算尚未闭合。就业必须引用权威 Pop Group 人数，不得形成第二人口账本。
3. **人口需求与生活水平**：人口群体、单维份额匹配、Tag/Need Rule 描述、逐群体需求行、共享库存执行与审计基础已有；正式规则重叠、unknown、短缺政策及真实 Core 群体人口/Need 消费者仍未决定。
4. **市场、贸易与金融**：财务账本、账户转账、市场报价/价格计算等基础已有；订单/成交、市场清算、购买力与支付、工资流、跨殖民地贸易等仍需分别界定。报价、成交、货物流转和资金结算不能混为一谈。
5. **物流与能源**：完整货运路线、载具容量、在途库存、运输时间/成本与星际转运尚未形成；能源发电、可用供给、消耗分配、储能、传输分别是不同契约。
6. **政治、战争与军事**：战争时间线等部分基线行为已有；势力/政治归属、管辖关系、舰队实体与行动、战争目标、补给和战斗结果对世界状态的影响仍需盘点。
7. **跨系统 Engine 机制与表现边界**：时钟、随机流、Mod Runtime、Formula/System 注册执行与审计、Command、Domain Event、Trigger/Resolution、Effect、Settlement、持久化等已有不同程度基础；条件来源、动作调用、Modifier 生命周期及 Presentation 契约需按实际消费者审视，不为未来可能性先造框架。

建议新对话的第一项工作是逐项核对仓库代码和现有讨论，形成“已有 / 部分已有 / 缺失 / 依赖 / 暂不做”的全局矩阵，再由用户选择一个方向进入详细需求讨论。生产与建筑、人口与劳动力、市场贸易、物流能源、政治战争之间存在依赖，但不在本记录中替用户锁定优先级。

工程边界：继续遵守 AK 原则与 MOD 化原则；Engine 只做通用机制，Core 是 mods/core 下的必需内容 Mod。所有具体规则、内容 ID、数值和平衡由 Mod 定义。审视和建议不等于施工授权；没有用户确认，不实现某一方向，也不把测试夹具策略提升为正式游戏政策。

本次交接记录：Astra/WORKFLOWS/2026-11-23_13_global-foundation-roadmap-handoff.txt。


## 重新启动：全局地基方向复查（2026-12-28）

- 当前文档基线：`fdfd7d9c660ebbed5cd5c55e50fb12550f71c5b1`。
- 最新源码仍为此前的 Engine / Mod 基线；本轮未改动游戏源码。
- 最新 CI [45166350036](https://github.com/Sakurefa/test-game/actions/runs/45166350036) 失败：250/251，Core `core.simulation.needs` Hook 在经济存档恢复测试中超过 50ms；前一源码 CI [45163818200](https://github.com/Sakurefa/test-game/actions/runs/45163818200) 为 251/251 成功。
- 方向复查记录：`Astra/WORKFLOWS/2026-12-28_01_global-foundation-direction-review.txt`。
- 当前最值得讨论的候选方向：建筑与劳动力基础。现有 Recipe/Industry 生产已存在，但 workforce 仍是 metadata，没有实际建筑就业关系；这会阻塞生产能力、工资与建筑条件等后续闭环。
- 本轮未执行本地 Node tests/build，未进行 Windows GUI 验收；下一项施工方向等待用户确认。

## Pops 总体目标与社会关系/统计维度讨论（2026-12-28）

- 用户确认：Pops 的储存、统计、更新性能为第一优先级；可拓展性与可持续维护为第二优先级；玩法目标是最终支撑与 Victoria 3 相近深度的社会模拟。
- 该目标要求相近的玩法能力，不要求复刻 V3 内部数据结构；不得因为聚合人口而预先放弃社会模拟，也不得默认所有属性组合永久拆分为独立 Pop Group。
- 讨论概念：人口统计维度描述群组内部属性分布；社会关系描述群组/明确人口份额与建筑、所有权、政治组织、地点等实体的联系。职业、财富、阶级等可能同时有统计层与关系/派生层，具体边界仍未决定。
- 参考专题：[Pops：性能优先与社会模拟深度](https://github.com/Sakurefa/test-game/blob/main/Astra/DISCUSSIONS/Pops%EF%BC%9A性能优先与社会模拟深度.txt)；V3官方参考包括 Dev Diary #57（建筑就业、工资、所有权、政治力量）、#56（文化/宗教）、#6（Interest Groups）。
- 本次未批准具体人口字段、关系数据结构、建筑/劳动力实现或代码施工。下一阶段按职业/就业、财富/经济关系、阶级/所有权、政治组织支持等具体场景逐项讨论。
- 工作流：Astra/WORKFLOWS/2026-12-28_02_pops-performance-and-social-simulation-research.txt。
- 2026-12-28_01 基线文档提交 [72f634c](https://github.com/Sakurefa/test-game/commit/72f634c997493b6b5569c87ba69aad3c9eec42f7) 的 CI [52249381238](https://github.com/Sakurefa/test-game/actions/runs/52249381238) 已成功；本轮文档提交后的 CI 尚待触发/确认。本轮未执行本地测试或 Windows GUI 验收。


### 2026-12-28：就业变动与劳动力生产方向确认

- 更正上一轮错误记录：用户所说的“曾是 XXX”不是 Pop Group 的永久历史职业属性，而是就业变化发生时供玩家查看的事件上下文。报告应解释来源、去向、人数、原职业/岗位与原因；不要求逐人履历，也不建立第二人口账本。
- 用户确认两种就业变化处理：被动处理（建筑降级、停用、生产方式改变等导致岗位变化，释放人口直接进入失业池，不自动再就业）；更新处理（事件指派、强制劳役、主动跳槽、劳务派遣等主动安排）。
- 用户确认劳务所是建筑类型，而非外部管理实体；劳务所、机械体分配场、预备役训练场属于该建筑类型下的不同形式。劳务所自身定义职业需求、工资/补助并吸引 Pops 就业，生产产出为劳动力；其职业需求代理消费劳动力建筑原本需要直接提出的职业需求。
- 劳务所转换效率通常低于消费劳动力建筑直接雇佣人口的劳动力效率；具体数值/公式未决定。
- 用户确认劳动力可先作为本地商品，再由建筑配方转换为市场商品，并在同一市场的殖民地之间流通。该流通的是劳动力资源，不是 Pops；劳动力产出无需逐单位追溯到来源 Pop Group。
- 建筑配方的产出不限于商品，也可以是海军兵力等其他系统结果。Engine 提供通用转换机制，建筑、职业需求、配方、政策与效率由 Mod 定义。
- 专题讨论：[Pops：性能优先与社会模拟深度](https://github.com/Sakurefa/test-game/blob/main/Astra/DISCUSSIONS/Pops%EF%BC%9A性能优先与社会模拟深度.txt)。
- 工作流：[2026-12-28_03_employment-and-labor-production-design.txt](https://github.com/Sakurefa/test-game/blob/main/Astra/WORKFLOWS/2026-12-28_03_employment-and-labor-production-design.txt)。

- 同步更正旧工作流 [2026-12-28_02_pops-performance-and-social-simulation-research.txt](https://github.com/Sakurefa/test-game/blob/main/Astra/WORKFLOWS/2026-12-28_02_pops-performance-and-social-simulation-research.txt)：明确旧“保留前一职业”记录已被用户澄清并取代。
- 本轮文档变更提交：工作记忆 `c9ce2c0`；专题讨论 `7da3dbc`；新工作流 `5db09b1`；索引 `a234758`；旧工作流更正 `ffd281d`。最新已知 HEAD 为 `ffd281d8f875ab798200b951d02634ae8ed940f9`。
- 最新文档提交未发现对应 GitHub Actions push run，combined status 为空；不声称本轮 CI 通过。初始基线 CI 仍为 success。

- 本轮只更新 Astra 文档；没有修改游戏源码、Mod 内容、存档 Schema、Engine API 或测试。未运行本地 Node tests/build。初始基线 CI [52275302225](https://github.com/Sakurefa/test-game/actions/runs/52275302225) 为 success，但不代表本轮文档提交已通过 CI；新提交 CI 尚待检查。Windows GUI 验收不适用于本轮纯文档讨论，用户设备游戏验收仍未完成。
- 下一阶段建议讨论劳动力资源的定义粒度，以及建筑直接雇佣与消耗本地劳动力的组合边界；这只是讨论入口，不是已批准实现任务。



## 建筑生产线与生产方式设计讨论（2026-12-28）

- 用户确认：建筑是否需要雇员、劳动力或服务，由生产线当前生产方式的输入定义；建筑不另设固定雇员需求属性。
- 生产线由生产方式定义多种输入与输出；输出可为商品或科研点数等非商品结果。内部产线输出可满足同建筑其他产线输入，已满足部分不再向市场重复采购。
- 生产线需要独立/前置/连锁关系；生产线始终具有生效生产方式，停止主要生产通过切换闲置方式实现。自动连锁防止疏忽造成的不合理亏损，但玩家可手动覆盖并主动承担浪费/亏损。
- 自动化建筑通常仍可能需要维护/运营劳动力或服务；极先进技术可定义完全不需知性体服务的生产方式。
- 专题：[Astra/DISCUSSIONS/建筑生产线与生产方式设计.txt](https://github.com/Sakurefa/test-game/blob/main/Astra/DISCUSSIONS/%E5%BB%BA%E7%AD%91%E7%94%9F%E4%BA%A7%E7%BA%BF%E4%B8%8E%E7%94%9F%E4%BA%A7%E6%96%B9%E5%BC%8F%E8%AE%BE%E8%AE%A1.txt)。
- Pops/就业边界同步清理旧的“永久保留前一职业”错误表述，并链接上述专题。
- 工作流：Astra/WORKFLOWS/2026-12-28_04_building-production-line-design.txt。
- 本轮五个文档文件的内容提交：[fbfe010](https://github.com/Sakurefa/test-game/commit/fbfe0104619a0437ab9934a34574528f2be03571)，以初始基线为父提交；相对基线仅包含上述五个 Astra 文档变更，未改动源码或删除其他仓库文件。该提交未发现 GitHub Actions push run，combined status 为空，不声称 CI 通过。
- 本轮仅更新设计文档；未改源码/Mod/Schema/API/测试，未运行本地 Node tests/build。基线 CI [52280455269](https://github.com/Sakurefa/test-game/actions/runs/52280455269) 成功，但不代表本轮文档提交已通过 CI；Windows GUI 验收仍未完成。


## 2026-12-28：商品与储存机制设计交接（当前继续方向）

- 当前仓库基线：main / `1358484dac5ccbf7a0db6c6e3514066ef29476fe`（Electron runtime dependency sync）。该 commit 的 combined status 未返回状态项；不据此宣称 CI 成功。本轮文档提交后的 CI 尚待检查。
- 用户确认 Commodity 是唯一资源身份，不建立 Resource 上位体系；生产线输入/商品输出使用 Commodity ID。库存需求、过期、建筑内外流通、市场准入、跨市场贸易等属性独立组合。无库存需求/无市场资格的商品不必进入相应循环。
- 电力可采用 Commodity 身份但仍需功率、持续供给、容量、储能等专门语义；科研点数可作为不进入市场的 Commodity。
- 数值使用无现实单位纯数字体系；用户提出内部尺度 0.0001，显示层采用可扩展中文大数单位。具体内部数值表示由技术侧决定，显示缩放不得改变计算/库存。
- 储存是建筑通过生产线投入劳动力与运力执行的经济活动。存入建筑库存的商品暂时退出普通市场可交易供应；释放生产线可交付到 Mod 配置目标。生产线输出目标可由 Mod 配置，Engine 负责通用合法性检查、交付和结果记录。
- 四种库存位置（建筑/公共/市场可交易/运输中）目前只是分析模型，不是已批准的固定 Schema。商品保存/损耗、库存权威归属、市场有效供应口径、容量/吞吐、所有权/租赁仍未决定。
- 下一步策略：先研究商品保存特性与仓储环境/维护投入的组合；再明确库存位置与市场有效供应边界；继而讨论容量/吞吐及流通/交付契约。只有真实且不可兼容的权衡才向用户提问；低风险正向扩展和技术细节由 Astra 自行决定。当前是设计讨论，不是代码施工授权。
- 设计专题：Astra/DISCUSSIONS/经济系统设计.txt；当前状态：Astra/DISCUSSIONS/关于现状.txt；继续策略：Astra/DISCUSSIONS/关于接下来的工作.txt。
- 最新工作流：Astra/WORKFLOWS/2026-12-28_05_commodity-and-storage-design-handoff.txt。
- 本轮只改 Astra 文档；未改源码、Mod、Schema、API、Renderer 或测试；未运行本地 Node tests/build；Windows GUI 验收不适用于本轮文档更新，用户设备游戏验收仍未完成。

- 文档交接提交：最新 HEAD [7ab9aa5](https://github.com/Sakurefa/test-game/commit/7ab9aa5eb3a8d9962b7d953ab2ace18648657b15)。对应 GitHub Actions push run [52296591440](https://github.com/Sakurefa/test-game/actions/runs/52296591440) 在最后检查时为 pending；combined status 未提供独立状态项，暂不声称 CI 通过。
