# 欧洲 PQC 迁移调研

**日期**：2026-12-10（更新：2026-12-10，增加预算与最新进展）
**范围**：EU 层面 + 主要成员国（德国、法国、荷兰、英国）
**数据来源**：见每节末尾的 Source 标签

---

## 0. 预算与资金（2026-12 更新）

### 0.1 EU 层面

| 项目 | 金额 | 性质 | 来源 |
|---|---|---|---|
| EU + 成员国公共量子投资（截至 2025 中） | **€11B+**（5 年承诺） | 已承诺 | [Quantum Europe Strategy 2025](https://digital-strategy.ec.europa.eu/en/library/quantum-europe-strategy)；[beresol.eu](https://beresol.eu/quantum/) |
| EU 公共量子投资（2025 单年） | **€8.6B** | 已发生 | [COM(2026) 965](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=COM:2026:965:FIN) |
| 美国公共量子投资（2025） | €5.3B | 对比 | 同上 |
| 中国公共量子投资（2025） | ~€17B（"twice as much"） | 对比 | 同上 |
| EU 量子创业公司私人融资（2025） | €1.1B | 对比：美国 ~€7B | [european-quantum-act.com](https://www.european-quantum-act.com/) |
| **Sovereign Tech Equity Fund (STEF)** | **目标 €50B**（$54.7B） | **提案中，未承诺资本** | [Reuters 2026-11-25](https://www.reuters.com/world/china/europe-plans-50-billion-sovereign-tech-equity-fund-boost-quantum-technology-2026-11-25/)；[govinfosecurity.com](https://www.govinfosecurity.com/europe-proposes-50-billion-euro-fund-for-quantum-tech-a-33525) |
| STEF 覆盖范围 | 量子、AI、半导体、云、生物技术 | 股权基金，非 PQC 专项 | 同上 |
| STEF 状态 | 委员会**未承诺任何资本**；"ceilings on a financing need, not committed or mobilised finance" | 法律基础已建立（Quantum Act），运营目标：下一个 MFF（2028-2034）开始时 | [digital-strategy.ec.europa.eu FAQ](https://digital-strategy.ec.europa.eu/en/faqs/quantum-act-explained) |

### 0.2 Quantum Act 的成本模型（COM(2026) 965，2026-11-25）

| 指标 | 金额 | 说明 | 来源 |
|---|---|---|---|
| 首选方案（PO2）社会成本 | **€105.92M**（现值，2028-2037） |  societal resource costs | [COM(2026) 965](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=COM:2026:965:FIN)；[impact assessment](https://www.parliament.bg/pub/ECD/8766531_EN_impact_assessment_part2_v3.docx) |
| 成员国当局节省 | €13.59M | 从社会成本中扣除 | 同上 |
| 净模型化成本 | **€92.34M** | €105.92M - €13.59M | [publications.europa.eu](https://publications.europa.eu/resource/cellar/b131c72a-e8b5-11f1-b745-01aa75ed71a1.0001.03/DOC_1) |
| 三个政策选项对比 | PO1: €41.44M / PO2: €105.92M / PO3: €163.56M | PO2 是首选 | [impact assessment part 2](https://www.parliament.bg/pub/ECD/8766531_EN_impact_assessment_part2_v3.docx) |
| PQC 采购合规成本假设 | 每年 270 个相关采购程序中 60% 含 PQC 要求（~160 个/年），每个程序 3 个投标者日 + 2 个当局日 | "by analogy with other information obligations; no observed data on PQC procurement" | [postquantum.com](https://postquantum.com/quantum-policy/eu-quantum-act-sovereignty/) |

**关键判断**：€105.92M 是 **Quantum Act 本身的监管合规成本**（采购文档、迁移计划记录），**不是 PQC 迁移的总成本**。迁移成本由各国和各组织自行承担。

### 0.3 各国 PQC 迁移预算

| 国家 | PQC 迁移预算 | 来源 |
|---|---|---|
| **德国** | **无公开数字**。指南要求组织"在自身预算中安排人员和资金"（"Organizations told to budget staff and money"），使用现有部门预算 | [postquantum.com](https://postquantum.com/security-pqc/germany-national-pqc-guideline/) |
| **法国** | **无公开数字**。ANSSI 未发布迁移成本估算 | — |
| **荷兰** | **无 PQC 专项预算**。各组织在自身预算中寻找资金。量子技术整体投资：Quantum Delta NL €614.9M（National Growth Fund）；Deep Tech Fund 扩展至 €610M；NWO 量子安全研究调用 €4.5M | [postquantum.com](https://postquantum.com/security-pqc/netherlands-quantum-strategy-pqc-deadlines/)；[thequantuminsider.com](https://thequantuminsider.com/2026/10/06/netherlandss-quantum-strategy-sets-2035-goals-links-industry-growth-to-cybersecurity/) |
| **英国** | **无 PQC 迁移专项预算**。量子技术投资 £2B（National Quantum Strategy）；量子计算 £670M（Industrial Strategy）。PQC 迁移成本由各部门自行承担。Strategic Approach 提供三种成本估算方法，但不提供总额 | [security.gov.uk](https://www.security.gov.uk/policy-and-guidance/pqc-migration/pqc-strategic-approach/) |

### 0.4 与美国 $7.1B 的对比

| 维度 | 美国 | 欧洲 |
|---|---|---|
| 政府级 PQC 迁移预算 | **$7.1B**（2025-2035，OMB 估算） | **无对应数字** |
| 估算方法 | 各机构提交迁移计划 + 资金估算，ONCD 汇总 | 无汇总估算；各国要求组织自行预算 |
| 人均锚点 | ~$21/人（$7.1B ÷ 3.35 亿人） | 无 |
| Quantum Act 成本 | N/A | €105.92M（监管合规成本，非迁移成本） |

**判断**：欧洲在 PQC 迁移预算上**没有美国那样的政府级汇总估算**。原因：
1. EU 是软法框架（Recommendation），不是联邦政府，无法像 OMB 那样汇总各机构预算
2. 各成员国的迁移由各自政府和企业承担，没有统一的成本模型
3. Quantum Act 的 €105.92M 只是监管合规成本，不含实际迁移支出
4. STEF 的 €50B 是量子技术整体投资目标（含 AI、半导体等），不是 PQC 专项

### 0.5 企业级成本参考（非欧洲特定，但适用于欧洲组织）

| 组织类型 | 估算范围 | 来源 |
|---|---|---|
| Tier-1 金融机构 | $5M – $50M（18-36 个月） | [QSECDEF](https://quantumsecuritydefence.com/insights/pqc-migration-cost-benchmarks-enterprise/) |
| 中型企业 | $500K – $5M（12-24 个月） | 同上 |
| 大型企业（$100M IT 预算） | $16.3M – $69.5M（5-7 年） | [PostQuantum.com](https://postquantum.com/pqc-governance/pqc-migration-cost/) |
| 英国政府组织 | 未公开；Strategic Approach 提供三种估算方法但不给总额 | [security.gov.uk](https://www.security.gov.uk/policy-and-guidance/pqc-migration/pqc-strategic-approach/) |

---

## 1. EU 层面：协调路线图

### 1.1 法律框架时间线

| 日期 | 事件 | 文件 | Source |
|---|---|---|---|
| 2024-04-11 | 委员会发布 PQC 协调实施路线图建议 | Commission Recommendation (EU) 2024/1101 | [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) |
| 2025-06 | NIS 合作组发布《协调实施路线图》（第一份交付物） | Coordinated Implementation Roadmap | [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography) |
| 2026-01 | 委员会提议将 PQC 写入 NIS2 文本 | NIS2 amendment (COM(2026) 13) | [qcomply.tech](https://qcomply.tech/compliance/) |
| 2026-09-02 | 欧盟路线图调查反馈 | EU Roadmap on PQC - Survey feedback | [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/library/eu-roadmap-post-quantum-cryptography-survey-feedback) |
| 2026-11 | **Quantum Act 通过** | Quantum Act proposal | [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/quantum-act) |

### 1.2 三个截止日期

| 截止日期 | 要求 | Source |
|---|---|---|
| **2026 年底** | 所有成员国启动 PQC 迁移：国家战略、密码资产清单、量子风险分析、高/中风险用例试点 | [EU roadmap](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) |
| **2030 年底** | 高风险用例（关键基础设施等）完成迁移 | 同上 |
| **2035 年底** | 中低风险用例尽可能完成迁移 | 同上 |

### 1.3 Quantum Act（2026-11-25 提案，非已通过）

- **状态**：委员会提案（COM(2026) 965），普通立法程序下审议中，**尚未通过**
- 目标：2030 年前让欧洲成为量子技术全球领导者
- **PQC 采购规则（Article 24）**：受 NIS2 覆盖的公共行政机构在特定数字采购中**必须包含 PQC**，或在无合适产品时记录迁移计划
- 生效：采购程序在法规生效后 6 个月启动时适用
- 法律形式：Regulation（直接适用于所有 27 个成员国，通过后）
- **Buy-European 规则（Article 20）**：量子技术公共采购限于 EU 控制实体和授权伙伴
- **Article 24(5)**：委员会可通过委托法案（delegated acts）为密码迁移设定具体里程碑和时间表
- **实施**：主要委托给 EuroHPC Joint Undertaking（或 MFF 2028-2034 下的继任者）
- 伴随措施：Sovereign Tech Equity Fund（STEF）法律基础，目标 €50B，但**未承诺资本**
- Source: [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/quantum-act)；[encryptionconsulting.com](https://www.encryptionconsulting.com/eu-quantum-act-post-quantum-cryptography/)；[postquantum.com](https://postquantum.com/quantum-policy/eu-quantum-act-sovereignty/)；[european-quantum-act.com](https://www.european-quantum-act.com/)

### 1.4 工作流组织

- NIS 合作组下的 PQC 工作流，由**德国、法国、荷兰**联合主席
- 正在开发第二份交付物（补充路线图）
- Source: [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography)

---

## 2. 德国

### 2.1 国家指南

| 项目 | 内容 | Source |
|---|---|---|
| 发布机构 | BMI（内政部）+ BMDS（数字化部）+ BSI（联邦信息安全局） | [bsi.bund.de](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261012_Leitlinie-PQC.html) |
| 发布日期 | 2026-10-12（页面标注 2026-01-23 版本） | 同上 |
| 适用对象 | 联邦、州、地方行政机构；关键基础设施运营商；企业 | [postquantum.com](https://postquantum.com/security-pqc/germany-national-pqc-guideline/) |
| 法律依据 | BSI Act §30（重要和特别重要实体必须达到密码技术最新水平） | [quentir.ai](https://www.quentir.ai/blog/2026/germany-pqc-guideline-bmi-bmds-bsi-inventory-2026-high-risk-2030-bsig-30-12-october-2026) |

### 2.2 时间表

| 截止日期 | 要求 | Source |
|---|---|---|
| **2026-12-31** | 完成初始准备和规划（PQC readiness）：密码资产清单、责任部门、有约束力的实施计划、启动首批迁移步骤 | [bsi.bund.de](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Krypto/Leitlinie-Umstellung-PQC.html) |
| **2030 年底** | 高风险用例迁移完成 | 同上 |
| **2035 年底** | 整体迁移基本完成 | 同上 |

### 2.3 风险分级

- 三个因素：密码可攻击性、保密性损失损害、迁移时间和工作量
- 来源：荷兰 AIVD/CWI/TNO 的 PQC Migration Handbook
- 一个系统可能因为**难以更改**而被评为高风险，即使保护的数据价值不高

### 2.4 算法

- BSI 技术指南 TR-02102 定义哪些方案算"量子安全"
- 参考 NIST 2024 年 8 月发布的首批 PQC 标准
- Source: [secria.me](https://secria.me/blog/eu-post-quantum-roadmap/)

### 2.5 市场准备度

- 2023 年 BSI 市场调查（与 KPMG 合作）：**近 90% 受访者预计无法及时应对量子威胁**
- Source: [quentir.ai](https://www.quentir.ai/blog/2026/germany-pqc-guideline-bmi-bmds-bsi-inventory-2026-high-risk-2030-bsig-30-12-october-2026)

---

## 3. 法国

### 3.1 ANSSI 立场

| 项目 | 内容 | Source |
|---|---|---|
| 2027 年 | ANSSI 计划**停止认证不含量子安全加密的安全产品**（qualification requirement） | [postquantum.com](https://postquantum.com/pqc-migration-timelines/pqc-deadlines-2026-2030/) |
| 2030 年 | ANSSI 期望届时可信的 PQC 解决方案已可用 | [infosecurity-magazine.com](https://www.infosecurity-magazine.com/news-features/how-cybersecurity-vendors-prepare/) |
| 混合模式 | ANSSI 要求声称长期安全的产品**现在就必须支持混合模式**；纯 PQC 可能 2030 年前不可用 | [openssl-corporation.org](https://openssl-corporation.org/blog/post-quantum-cryptography-now-has-deadlines.html) |

### 3.2 DINUM 路线图

- 所有"diffusion restreinte"（受限分发）系统在 **2030 年底前**部署 PQC
- Source: [cryptonext-security.com](https://www.cryptonext-security.com/en/blog/post-quantum-cryptography-the-white-house-shifts-into-higher-gear/)

### 3.3 ANSSI 文档

- ANSSI views on the Post-Quantum Cryptography transition（2022, 2023 立场文件）
- 鼓励所有行业为声称长期安全的产品启动 PQC 迁移，此阶段应持续到至少 2030 年
- Source: [messervices.cyber.gouv.fr](https://messervices.cyber.gouv.fr/guides/en-anssi-views-post-quantum-cryptography-transition)

---

## 4. 荷兰

### 4.1 国家量子战略

| 项目 | 内容 | Source |
|---|---|---|
| 发布 | 2026-10-05，内阁向议会提交政府范围量子战略 | [tweedekamer.nl](https://www.tweedekamer.nl/kamerstukken/detail?id=2026D48409&did=2026D48409) |
| 2026 年底 | 量子风险纳入每个组织的风险管理流程；组织级密码政策 | [postquantum.com](https://postquantum.com/security-pqc/netherlands-quantum-strategy-pqc-deadlines/) |
| 2027 年底 | 迁移计划草案 | [fortanix.com](https://www.fortanix.com/blog/practical-roadmap-for-post-quantum-cryptography-pqc-migration) |
| **2030 年底** | 高风险用例迁移完成 | [postquantum.com](https://postquantum.com/security-pqc/netherlands-quantum-strategy-pqc-deadlines/) |
| **2035 年底** | 中风险用例迁移完成 | 同上 |
| 年度汇报 | 2027 年起每年向议会汇报进展 | [postquantum.com](https://postquantum.com/security-pqc/netherlands-quantum-strategy-pqc-deadlines/) |

### 4.2 算法推荐

- NL-2026：TLS 混合模式推荐 **ML-KEM、Classic McEliece、FrodoKEM**
- Source: [gsma.com](https://www.gsma.com/newsroom/post-quantum-government-initiatives-by-country-and-region/)

### 4.3 特点

- **无 QKD**（量子密钥分发）
- 允许警方访问破译量子计算机
- 迁移中央政府部门组织预计至少需要 **8 年**
- Source: [quentir.ai](https://www.quentir.ai/blog/2026/dutch-quantum-strategy-pqc-deadlines-2026-2035-no-qkd-police-code-breaking-5-october-2026)

---

## 5. 英国（非 EU，但欧洲范围内）

### 5.1 NCSC 时间表

| 截止日期 | 要求 | Source |
|---|---|---|
| **2028** | 完成发现和评估；制定初始迁移计划（最高优先级、供应商依赖、投资需求、长期硬件信任根）；通知供应商 | [ncsc.gov.uk](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) |
| **2031** | 完成最高优先级迁移活动；基础设施准备好支持 PQC；完善计划到 2035 全面迁移的清晰路径 | 同上 |
| **2035** | 所有系统、服务和产品完成 PQC 迁移 | 同上 |

### 5.2 政府战略方法（2026-12-09 更新）

UK Government Cyber Unit（GCU）发布了 [PQC Migration: Strategic Approach](https://www.security.gov.uk/policy-and-guidance/pqc-migration/pqc-strategic-approach/)（最后更新 2026-12-09），这是英国政府层面的正式 PQC 迁移战略。

**关键里程碑**（GCAP Outcome 10）：

| 日期 | 要求 |
|---|---|
| 2027 年 1 月 | 指定问责的 PQC 高级责任人（SRO） |
| 2027 年 4 月 | 制定 PQC 迁移行动计划（责任人、活动、里程碑），开始向 GCU 报告进展 |
| 2028 年 4 月 | 在适用采购中嵌入 PQC 要求 |
| 2028 年 12 月 | 完成全资产发现，完善迁移计划 |
| 2029 年 4 月 | 展示对行动计划的 measurable progress |
| **2031 年 1 月 1 日** | 最高优先级系统量子安全（NCSC 指导） |
| **2035** | 完成所有剩余系统迁移 |

**三个实施支柱**：Discover（发现）、Protect（保护）、Govern（治理）

**成本估算方法**（Section 2.5）：政府组织可使用三种方法估算 PQC 迁移成本：
- 方法 1：基于类比（comparable programmes）
- 方法 2：基于资产清单的自下而上估算
- 方法 3：分阶段风险调整方法（1 和 2 结合）
  - Horizon 1：初步估算
  - Horizon 2：细化估算
  - Horizon 3：确定估算（用于合同授予和交付保证），使用完整清单成本和竞争性招标

**预算**：
- 英国量子技术整体投资：**£2B**（National Quantum Strategy）
- 量子计算：**£670M**（Industrial Strategy）
- **PQC 迁移专项预算：未公开**。各部门自行承担，Strategic Approach 不提供总额
- 量子部门经济贡献：2023 年估计 £1.7B GVA/年；2045 年可能贡献 £11B GDP

**与 EU 的关系**：英国脱欧后不受 EU 路线图约束，但 NCSC 时间表（2028/2031/2035）与 EU（2026/2030/2035）大致对齐。Strategic Approach 明确提到"International partners, including the United States, the European Union, Canada and Australia, have set out expectations for migration to post-quantum cryptography, with timelines converging around 2030 to 2035."

Source: [security.gov.uk](https://www.security.gov.uk/policy-and-guidance/pqc-migration/pqc-strategic-approach/)

### 5.3 时间预估

- NCSC 预计大型组织需要 **2–3 年**做发现、战略和初始规划
- 再需要 **2–3 年**做早期迁移活动
- 2026 年 12 月，NCSC 首席执行官将第二个里程碑具体化为 **2031-01-01**
- Source: [cmsinfosec.com](https://cmsinfosec.com/guides/ncsc-post-quantum-migration-timeline/)

### 5.4 与 EU 的对比

- 英国时间表（2028/2031/2035）与 EU（2026/2030/2035）大致对齐
- 但英国没有 EU 那样的强制性采购规则（Quantum Act 尚在提案中）
- NCSC 时间表是**指导性的**（indicative timelines），不是法律约束
- 英国政府 Strategic Approach（2026-12）是**政府内部**的正式战略，但不直接约束私营企业

---

## 6. 对比总表

| 司法管辖区 | 2026 年底 | 2028 | 2030 年底 | 2031 | 2035 | 法律约束力 |
|---|---|---|---|---|---|---|
| **EU** | 国家战略、清单、试点 | — | 高风险完成 | — | 中低风险完成 | 软法（Recommendation）；Quantum Act 有采购约束 |
| **德国** | 清单、责任部门、实施计划 | — | 高风险完成 | — | 整体完成 | BSI Act §30（对重要实体有约束力） |
| **法国** | — | 停止认证非 PQC 产品 | DINUM 受限系统完成 | — | — | ANSSI 认证要求（事实上的约束） |
| **荷兰** | 风险管理、密码政策 | 迁移计划草案 | 高风险完成 | — | 中风险完成 | 政府战略（对中央政府部门有约束力） |
| **英国** | — | 发现 + 初始计划 | — | 最高优先级完成 | 全部完成 | 指导性（NCSC guidance） |

---

## 7. 关键观察

### 7.1 时间线趋同

所有主要欧洲司法管辖区都收敛到 **2030（高风险）/ 2035（全面）** 的时间框架，与 NIST IR 8547 和美国联邦时间表一致。

### 7.2 2026 年底是第一个实际截止日

- EU：国家战略 + 清单 + 试点
- 德国：清单 + 责任部门 + 有约束力的实施计划
- 荷兰：风险管理 + 密码政策

**这意味着 2026 年底前，欧洲组织至少要有密码资产清单和迁移计划。**

### 7.3 法国的 2027 认证截止日最具体

ANSSI 计划 2027 年停止认证不含 PQC 的安全产品——这是**产品层面**的约束，不是组织层面的时间表。对安全厂商影响最直接。

### 7.4 德国的市场准备度最差

2023 年 BSI 调查：近 90% 预计无法及时应对。但德国也是 EU PQC 工作流的联合主席之一，说明政府层面在积极推动。

### 7.5 荷兰的算法推荐最保守

推荐 ML-KEM + Classic McEliece + FrodoKEM 混合——后两者是"备份"选项，说明荷兰对单一算法的长期安全性持保留态度。

### 7.6 欧洲没有政府级 PQC 迁移预算汇总

与 US 联邦的 $7.1B 不同，**EU 和主要成员国都没有公开 PQC 迁移的政府级预算估算**。原因：
- EU 是软法框架，无法像 OMB 那样汇总各机构预算
- 各国要求组织"在自身预算中安排资金"，没有统一成本模型
- Quantum Act 的 €105.92M 只是监管合规成本，不含实际迁移支出
- STEF 的 €50B 是量子技术整体投资目标（含 AI、半导体等），不是 PQC 专项

### 7.7 Quantum Act 是 EU 层面第一个硬约束（但尚未通过）

2026-11-25 提案的 Quantum Act 包含 PQC 采购规则：受 NIS2 覆盖的公共行政机构必须购买 PQC 产品或记录迁移计划。**目前是提案，不是已通过的法规**。Article 24(5) 还授权委员会未来通过委托法案设定具体迁移里程碑。

### 7.8 英国政府有正式战略但无预算数字

UK GCU 的 Strategic Approach（2026-12-09）是英国政府层面的正式 PQC 迁移战略，有详细的里程碑（2027-2035）和三种成本估算方法，但**不提供迁移总额**。各部门自行承担。

### 7.9 量子技术投资 ≠ PQC 迁移预算

| 实体 | 量子技术投资 | PQC 迁移预算 |
|---|---|---|
| EU | €11B+（公共，截至 2025 中）；STEF 目标 €50B（未承诺） | 无 |
| 英国 | £2B（National Quantum Strategy）；£670M（量子计算） | 无 |
| 荷兰 | €614.9M（Quantum Delta NL）；€610M（Deep Tech Fund） | 无 |
| 德国 | 未公开专项 | 无 |
| 美国 | 未公开专项 | **$7.1B**（OMB，2025-2035） |

**关键区别**：量子技术投资（研究、硬件、创业公司）和 PQC 迁移（组织层面的密码替换）是两笔钱。欧洲在**前者**有大数字，在**后者**没有。

### 7.10 Quantum Act 成本模型的局限

€105.92M 的社会成本假设：
- 每年 270 个相关采购程序中 60% 含 PQC 要求（~160 个/年）
- 每个程序 3 个投标者日 + 2 个当局日
- "by analogy with other information obligations; no observed data on PQC procurement"
- **不含采购溢价**（procurement premium）
- **不含实际迁移支出**

这意味着 €105.92M 是监管合规的**行政成本**，不是迁移的**工程成本**。实际迁移成本由各国和各组织自行承担，且无汇总。

---

## 8. 未覆盖 / 待调研

- [ ] 其他成员国（意大利、西班牙、瑞典、北欧）的国家指南
- [ ] EU 层面是否有 PQC 迁移专项预算（Quantum Act 无，STEF 未承诺）
- [ ] ENISA 的 PQC 具体建议（除了 2024 年的概述研究）
- [ ] 欧洲银行/金融部门的 PQC 准备度（EBA/EIOPA 有无指引）
- [ ] DORA 对 PQC 的具体要求（目前只是间接引用）
- [ ] 欧洲 HSM/PKI 供应商的 PQC 路线图状态
- [ ] 瑞士（2026 年 Ständerat 动议 26.3628，要求国家 PQC 路线图）
- [ ] Quantum Act 立法进程（普通立法程序，需欧洲议会和理事会通过）
- [ ] 各国政府级 PQC 迁移预算汇总（目前无）
- [ ] 英国 Strategic Approach 的 Annex 2（Discovery Framework 和三个技术 playbook）具体内容

---

## 来源索引

| # | 来源 | URL | 用于 |
|---|---|---|---|
| 1 | EU Digital Strategy - PQC | https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography | EU 路线图、Quantum Act |
| 2 | EU Coordinated Implementation Roadmap | https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography | 三个截止日期 |
| 3 | EU Quantum Act | https://digital-strategy.ec.europa.eu/en/policies/quantum-act | 采购规则 |
| 4 | COM(2026) 965 - Quantum Act Proposal | https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=COM:2026:965:FIN | 成本模型 €105.92M、公共量子投资 €8.6B |
| 5 | Quantum Act Impact Assessment Part 2 | https://www.parliament.bg/pub/ECD/8766531_EN_impact_assessment_part2_v3.docx | 三个政策选项成本对比 |
| 6 | Germany BSI Guideline | https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Krypto/Leitlinie-Umstellung-PQC.html | 德国时间表 |
| 7 | Germany BSI Press Release | https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261012_Leitlinie-PQC.html | 德国指南发布 |
| 8 | PostQuantum.com - Germany | https://postquantum.com/security-pqc/germany-national-pqc-guideline/ | 德国分析、预算 |
| 9 | Quentir - Germany Guideline | https://www.quentir.ai/blog/2026/germany-pqc-guideline-bmi-bmds-bsi-inventory-2026-high-risk-2030-bsig-30-12-october-2026 | 德国细节 |
| 10 | ANSSI Views on PQC | https://messervices.cyber.gouv.fr/guides/en-anssi-views-post-quantum-cryptography-transition | 法国立场 |
| 11 | PostQuantum.com - PQC Deadlines | https://postquantum.com/pqc-migration-timelines/pqc-deadlines-2026-2030/ | 法国 2027 认证 |
| 12 | Netherlands Quantum Strategy | https://www.tweedekamer.nl/kamerstukken/detail?id=2026D48409&did=2026D48409 | 荷兰战略 |
| 13 | PostQuantum.com - Netherlands | https://postquantum.com/security-pqc/netherlands-quantum-strategy-pqc-deadlines/ | 荷兰时间表、预算 |
| 14 | Quentir - Netherlands | https://www.quentir.ai/blog/2026/dutch-quantum-strategy-pqc-deadlines-2026-2035-no-qkd-police-code-breaking-5-october-2026 | 荷兰特点 |
| 15 | UK NCSC PQC Migration Timelines | https://www.ncsc.gov.uk/guidance/pqc-migration-timelines | 英国时间表 |
| 16 | UK GCU PQC Strategic Approach | https://www.security.gov.uk/policy-and-guidance/pqc-migration/pqc-strategic-approach/ | 英国政府战略、里程碑、成本估算方法 |
| 17 | CMS InfoSec - NCSC Timeline | https://cmsinfosec.com/guides/ncsc-post-quantum-migration-timeline/ | 英国细节 |
| 18 | GSMA - Post Quantum Government Initiatives | https://www.gsma.com/newsroom/post-quantum-government-initiatives-by-country-and-region/ | 各国算法推荐 |
| 19 | Encryption Consulting - EU Quantum Act | https://www.encryptionconsulting.com/eu-quantum-act-post-quantum-cryptography/ | Quantum Act 采购规则 |
| 20 | QComply - Compliance | https://qcomply.tech/compliance/ | NIS2 amendment |
| 21 | Secria - EU PQC Roadmap | https://secria.me/blog/eu-post-quantum-roadmap/ | EU 路线图细节 |
| 22 | SSH Academy - EU Roadmap | https://www.ssh.com/academy/the-eu-post-quantum-cryptography-roadmap-deadlines-and-what-they-mean-for-critical-infrastructure | 截止日期解读 |
| 23 | Fortanix - PQC Roadmap | https://www.fortanix.com/blog/practical-roadmap-for-post-quantum-cryptography-pqc-migration | 荷兰计划草案 |
| 24 | OpenSSL Corporation - PQC Deadlines | https://openssl-corporation.org/blog/post-quantum-cryptography-now-has-deadlines.html | 法国混合模式 |
| 25 | InfoSecurity Magazine - Vendors | https://www.infosecurity-magazine.com/news-features/how-cybersecurity-vendors-prepare/ | ANSSI 2027 |
| 26 | CryptoNext - White House | https://www.cryptonext-security.com/en/blog/post-quantum-cryptography-the-white-house-shifts-into-higher-gear/ | DINUM 2030 |
| 27 | CMS Law - Preparing for PQC | https://cms.law/en/int/legal-updates/preparing-for-post-quantum-encryption-what-organisations-should-do-now | UK/EU 方向 |
| 28 | The Quantum Insider - Germany | https://thequantuminsider.com/2026/10/16/transition-post-quantum-cryptography-national-eu-roadmap-guideline/ | 德国指南报道 |
| 29 | The Quantum Insider - Netherlands | https://thequantuminsider.com/2026/10/06/netherlandss-quantum-strategy-sets-2035-goals-links-industry-growth-to-cybersecurity/ | 荷兰战略报道、€614.9M |
| 30 | Reuters - EU €50B Fund | https://www.reuters.com/world/china/europe-plans-50-billion-sovereign-tech-equity-fund-boost-quantum-technology-2026-11-25/ | STEF €50B |
| 31 | GovInfoSecurity - €50B Fund | https://www.govinfosecurity.com/europe-proposes-50-billion-euro-fund-for-quantum-tech-a-33525 | STEF 细节 |
| 32 | Beresol - EU Quantum Monitor | https://beresol.eu/quantum/ | €11B+ 公共量子投资 |
| 33 | European Quantum Act | https://www.european-quantum-act.com/ | Article 20/24 细节 |
| 34 | PostQuantum.com - EU Quantum Act Sovereignty | https://postquantum.com/quantum-policy/eu-quantum-act-sovereignty/ | 成本模型分析、采购假设 |
| 35 | EU Quantum Act FAQ | https://digital-strategy.ec.europa.eu/en/faqs/quantum-act-explained | STEF 状态、实施 |
| 36 | QSECDEF - PQC Cost Benchmarks | https://quantumsecuritydefence.com/insights/pqc-migration-cost-benchmarks-enterprise/ | 企业级成本基准 |
| 37 | PostQuantum.com - PQC Migration Cost | https://postquantum.com/pqc-governance/pqc-migration-cost/ | 大型企业成本估算 |
| 38 | European Sting - Quantum Act | https://europeansting.com/2026/11/25/commission-proposes-quantum-act-and-new-sovereign-tech-equity-fund-to-strengthen-europes-industrial-capacity-and-security/ | €11B、STEF |
| 39 | TechJackSolutions - Quantum Act | https://techjacksolutions.com/ai-brief/eu-quantum-act-com-2026-965-50b-sovereign-fund-pqc/ | €50B、€8.6B vs €5.3B vs €13.6B |