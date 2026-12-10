# 全球 PQC 迁移：政府计划与企业投入

**日期**：2026-12-10（最后事实核查：2026-12-10）
**范围**：全球主要司法管辖区 + 核心企业投入
**数据来源**：见每节末尾的 Source 标签

> **事实核查说明**：本报告中的企业级数据主要来自调查和分析师估算，存在以下局限：
> - **Keyfactor**（2026-12）：仅 30 名受访者，每个代表 ~3.3 个百分点；调查在 NSA 2026-12-02 警告之前进行
> - **Sectigo**（2026-10）：500 名受访者，但 2025/2026 样本不同（2025 仅美欧 272 人，2026 扩展到 APAC），年同比比较应视为方向性的
> - **QuantumGate/UAE CSC**（2026-09）：仅 125 名受访者（UAE、沙特、卡塔尔）
> - **BCG**（via FT）：明确说明"Neither figure represents a committed industry budget or disclosed spending by named banks"——是规划上限，不是确认支出
> - **GAO-27-108740**：敏感版有 89 条建议，公开版没有新增建议；$7.1B 是"rough order of magnitude"，不是承诺上限
> - 所有分析师估算（BCG、Everest、Meticulous、QSECDEF）都是 scoping 估算，非已完成迁移的实际支出

---

## 1. 政府级迁移预算与计划

### 1.1 有公开预算数字的

| 司法管辖区 | 预算 | 时间范围 | 状态 | 来源 |
|---|---|---|---|---|
| **美国联邦（民事）** | **$7.1B** | 2025–2035 | OMB 估算，各机构已提交迁移计划 | [White House PQC Report 2024](https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/07/REF_PQC-Report_FINAL_Send.pdf)；[OMB M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf) |
| **美国 NSS（国家安全系统）** | 单独估算中 | — | NSA CNSA 2.0，未公开具体数字 | [NSA Press Release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/) |
| **韩国金融** | **₩2.4T**（~$1.8B） | 至 2035 | 业界估算，非政府预算 | [dataeconomy.co.kr](https://www.dataeconomy.co.kr/news/articleView.html?idxno=35684) |
| **英国（仅金融）** | **$625M – $1.2B** | — | BCG 估算 | [BCG via FT](https://ft.com/content/523d684d-0aca-409b-9ba6-5f8623f189f1)；[aiweekly.co](https://aiweekly.co/alerts/bcg-puts-rushed-bank-encryption-migration-at-25b-after-ai-alerts) |

### 1.2 无公开预算数字的（仅时间表和指南）

| 司法管辖区 | 关键日期 | 状态 | 来源 |
|---|---|---|---|
| **EU** | 2026 底：国家战略+清单+试点；2030：高风险完成；2035：全面 | 软法（Recommendation）；Quantum Act 提案中 | [EU Digital Strategy](https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography) |
| **德国** | 2026 底：清单+责任部门；2030：高风险；2035：全面 | BMI/BMDS/BSI 联合指南（2026-10-12） | [BSI](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Krypto/Leitlinie-Umstellung-PQC.html) |
| **法国** | 2027：ANSSI 停止认证非 PQC 产品；2030：DINUM 受限系统 | ANSSI 立场文件 | [ANSSI](https://messervices.cyber.gouv.fr/guides/en-anssi-views-post-quantum-cryptography-transition) |
| **荷兰** | 2026 底：风险管理+密码政策；2027 底：计划草案；2030：高风险；2035：中风险 | 内阁量子战略（2026-10-05） | [tweedekamer.nl](https://www.tweedekamer.nl/kamerstukken/detail?id=2026D48409&did=2026D48409) |
| **英国（政府）** | 2027-01：SRO；2027-04：行动计划；2028-04：采购嵌入；2028-12：发现完成；2031-01-01：最高优先级；2035：全部 | GCU Strategic Approach（2026-12-09） | [security.gov.uk](https://www.security.gov.uk/policy-and-guidance/pqc-migration/pqc-strategic-approach/) |
| **日本** | FY2026（至 2027-03）：路线图；2035：全面 | 内阁府中间报告（2025-11）；CRYPTREC 指南（2025-04） | [ssh.com](https://www.ssh.com/academy/the-global-shift-to-post-quantum-cryptography-pqc-regional-initiatives) |
| **韩国（政府）** | 2025–2028：试点；2031：关键系统（草案，从 2035 提前）；2035：全面 | NIS + MSIT PQC 主计划（2023）；KpqC 标准（2025） | [quantumzeitgeist.com](https://quantumzeitgeist.com/pqc-deadlines-by-country/) |
| **新加坡** | 2027-03-31：CII 所有者提交迁移计划；2031-12-31：CII 完成；2035：其他组织 | CSA 指南（2026-06）；Quantum-Safe Kickstarter Grant（2026-11） | [csa.gov.sg](https://www.csa.gov.sg/news-events/press-releases/csa-sets-out-quantum-safe-migration-timeline-for-organisations-and-launches-new-grant/) |
| **加拿大** | 2026-04：各部门提交计划；2031 底：高优先级；2035：全部 | ITSP.40.111 Roadmap | [cyber.gc.ca](https://www.cyber.gc.ca/en/guidance/roadmap-migration-post-quantum-cryptography-government-canada-itsm40001) |
| **澳大利亚** | 2030 底：停止使用 RSA/ECDH；2033：全面 | ASD Planning Guide（2025-09） | [cyber.gov.au](https://www.cyber.gov.au/sites/default/files/2025-09/Planning%20for%20post-quantum%20cryptography%20%28September%202025%29.pdf) |
| **中国** | 无迁移截止日；NGCC 首轮评估 2027-06 完成；标准预计 2027 底–2028 初 | ICCS 算法征集（2025-02）；第一轮候选（2026-09-20） | [niccs.org.cn](https://niccs.org.cn/symmbzyjy/tzgg/pc/content/2100859557292625920/content_2100859557292625920.html)；[pqc-security.org](https://pqc-security.org/countries/china) |
| **越南** | 2026–2035：开发抗量子密码系统 | 政府密码委员会（2026-10-17）；总理批准计划 | [cnfin.com](https://m.cnfin.com/yw-lb//zixun/20261103/4490394_1.html) |
| **瑞士** | 2027 底：迁移战略；2030：高风险；2035：剩余关键系统 | Ständerat 动议 26.3628 | [qcomply.tech](https://qcomply.tech/compliance/) |

### 1.3 关键观察

1. **只有美国有政府级汇总预算（$7.1B）**。其他国家的政府要么不公开预算，要么只要求组织自行预算。
2. **EU 是软法框架**，无法像 OMB 那样汇总各机构预算。Quantum Act 的 €105.92M 只是监管合规成本，不含实际迁移支出。
3. **中国走自己的路**：NGCC 算法征集，不与 NIST 互操作，无迁移截止日。标准预计 2027 底–2028 初。
4. **新加坡有专项资助**：Quantum-Safe Kickstarter Grant 覆盖最高 70% 的迁移试点成本。
5. **时间线趋同**：几乎所有司法管辖区都收敛到 2030（高风险）/ 2035（全面）。

---

## 2. 企业级投入

### 2.1 行业级估算

> **事实核查**：以下估算的范围和性质各不相同，不可直接相加或比较。BCG 明确说明"Neither figure represents a committed industry budget or disclosed spending by named banks"——是规划上限（planning ceiling），不是确认支出。所有分析师估算都是 scoping 估算，非已完成迁移的实际支出。

**注意**：以下估算的范围不同。BCG 和 Everest Group 的估算是 **PQC 迁移专项**（密码发现、PKI 升级、HSM 替换、应用改造、测试、供应商协调）；Meticulous Research 的估算是 **PQC 产品和服务市场**（软件、HSM 硬件、密钥管理、迁移与咨询服务）；QSECDEF 和 PostQuantum.com 的估算是 **单个组织的迁移成本**。三者不可直接相加或比较。

| 来源 | 估算范围 | 行业 | 估算 | 时间范围 | 性质 | 来源链接 |
|---|---|---|---|---|---|---|
| **BCG**（via FT） | **PQC 迁移专项**（全栈：发现、PKI、HSM、应用、测试、供应商） | 全球银行业 | **$12B**（有序）/ **$25B**（压缩） | 至 2035 | 分析师估算，非承诺预算 | [FT](https://ft.com/content/523d684d-0aca-409b-9ba6-5f8623f189f1)；[chipdispatch.com](https://chipdispatch.com/articles/banks-rushed-post-quantum-upgrade-could-cost-25-billion) |
| **BCG** | **PQC 迁移专项**（车辆硬件+软件） | 全球汽车业 | **$400M – $750M** | — | 同上 | [hankyung.com](https://www.hankyung.com/article/2026120406011) |
| **BCG** | **PQC 迁移专项** | 制造/公用事业/交通/信息媒体 | **$10M – $20M**（每家） | — | 同上 | 同上 |
| **BCG** | **PQC 迁移专项**（仅金融） | 英国金融 | **$625M – $1.2B** | — | 同上 | [aiweekly.co](https://aiweekly.co/alerts/bcg-puts-rushed-bank-encryption-migration-at-25b-after-ai-alerts) |
| **Everest Group** | **PQC 准备与早期迁移**（发现、PKI、供应商就绪检查、测试、遗留系统、SaaS 依赖） | 全球 Top 50 金融服务企业 | **平均 $130M–$150M/家**（至 2030）；累计 **$6.5B–$7.5B** | 至 2030 | 分析师估算 | [everestgrp.com](https://www.everestgrp.com/blogs/post-quantum-cryptography-pqc-readiness-in-bfsi-why-the-migration-clock-has-already-started) |
| **Meticulous Research** | **PQC 产品和服务市场**（软件、量子安全 HSM 与密钥管理、密码发现工具、迁移与咨询服务） | 金融 + 市场基础设施 | **$0.8B–$1.2B**（2026）→ **$12B–$18B**（2034） | 2026–2034 | 市场预测（厂商收入，非组织支出） | [meticulousresearch.com](https://www.meticulousresearch.com/meticulous-next/meticulous-next-post-quantum-cryptography-banking-market-outlook-2026-2034)；[cnfin.com](https://m.cnfin.com/yw-lb//zixun/20261103/4490394_1.html) |
| **QSECDEF** | **单组织迁移成本**（发现、库迁移、HSM、培训、审计） | Tier-1 金融机构 | **$5M–$50M/家** | 18–36 个月 | 成本基准（scoping 估算） | [quantumsecuritydefence.com](https://quantumsecuritydefence.com/insights/pqc-migration-cost-benchmarks-enterprise/) |
| **QSECDEF** | **单组织迁移成本** | 中型企业 | **$500K–$5M/家** | 12–24 个月 | 同上 | 同上 |
| **PostQuantum.com** | **单组织迁移成本**（三场景） | 大型企业（$100M IT 预算） | **$16.3M–$69.5M/家** | 5–7 年 | 三场景估算 | [postquantum.com](https://postquantum.com/pqc-governance/pqc-migration-cost/) |

**关键区分**：
- **BCG $12B/$25B** 和 **Everest $6.5B–$7.5B** 是组织侧的迁移支出（钱花出去）
- **Meticulous $0.8B–$1.2B（2026）** 是厂商侧的市场收入（钱收进来）
- 两者不应直接比较：组织支出包含内部人力成本，厂商收入只包含外部采购
- **QSECDEF** 和 **PostQuantum.com** 是单个组织的成本，不是行业总量

### 2.1.1 机会分析

基于上述数据和成本构成，以下是可识别的市场机会：

#### 机会 1：HSM 替换与密钥迁移服务（最确定）

| 维度 | 数据 |
|---|---|
| **为什么确定** | 物理约束无法绕过：旧 HSM 无 PQC 固件路线图 → 必须换硬件 |
| **成本占比** | 总迁移的 15–30%（QSECDEF） |
| **单价** | 企业级 HSM $20K–$100K/台 |
| **Tier-1 银行持有量** | 50–200 台 |
| **仅硬件 TAM** | $1M–$20M/家 × 全球数百家 Tier-1 银行 |
| **服务乘数** | 密钥迁移 ceremony + provisioning + FIPS 140-3 validation → 实际支出是硬件的 2–3 倍 |
| **时间窗口** | 2027–2028 采购高峰（HSM 采购周期 12–24 个月，2030 截止日倒推） |
| **竞争格局** | Thales/Utimaco/Entrust 已发布 PQC 路线图，但旧型号替换是确定性收入；FIPS 140-3 验证（12–24 个月 + $50K–$200K/模块）是护城河 |
| **风险** | 云 KMS（AWS/Azure/GCP）替代；软件 PQC（liboqs、OpenSSL 3.5+）蚕食非硬件场景 |

**机会本质**：不是卖 HSM 硬件（红海），而是**"帮银行从旧 HSM 迁移到 PQC-capable HSM，同时做密钥 ceremony 和 FIPS 140-3 validation"的完整服务链**（蓝海）。

#### 机会 2：密码发现与清单工具（最紧迫）

| 维度 | 数据 |
|---|---|
| **为什么紧迫** | 所有迁移始于发现；EU/德国/荷兰/新加坡/加拿大 2026–2027 截止日要求密码资产清单 |
| **当前状态** | 仅 38% 完全评估（Sectigo 2026）；35% 已开始发现（GCC）；71% 未评估（Entrust/Ponemon） |
| **成本占比** | 总迁移的 5–15%，但**被严重低估**（QSECDEF：发现陷阱，$100–200K 工具 vs $2–5M 项目） |
| **现有工具** | 8 个静态/网络扫描器（awesome-pqc 列出），但均不覆盖动态加载、vendored 二进制、硬件模块 |
| **机会** | 覆盖 OT/IoT/嵌入式系统、供应商管理系统的发现工具；CBOM（Cryptography Bill of Materials）自动化；与 SBOM 工具集成 |
| **时间窗口** | 2026–2027（EU/德国/荷兰截止日） |

#### 机会 3：应用改造与库迁移（最大单项）

| 维度 | 数据 |
|---|---|
| **成本占比** | 总迁移的 **40–60%**（最大单项，QSECDEF） |
| **范围级联** | 算法迁移只占 10–20%，其余 80–90% 是应用重构、集成变更、数据格式更新、回归测试 |
| **单应用成本** | 现代微服务 $50K；遗留系统 $500K+（PostQuantum.com） |
| **机会** | PQC-ready 的密码抽象层（crypto-agility middleware）；自动化代码迁移工具；混合模式（hybrid）配置管理 |
| **风险** | 这是最 labor-intensive 的部分，难以产品化；咨询公司（Accenture、Deloitte、BCG）会吃掉大部分 |

#### 机会 4：测试与验证（被低估）

| 维度 | 数据 |
|---|---|
| **成本占比** | 应用迁移成本的 **25–40%**（PostQuantum.com：一个组织发现测试消耗了总预算的 40%，初始估算 15%） |
| **范围** | 集成测试、性能测试（PQC 密钥/签名更大）、回归测试、FIPS 140-3 验证、渗透测试 |
| **机会** | PQC 测试自动化平台；FIPS 140-3 validation-as-a-service；混合模式性能基准测试 |
| **时间窗口** | 2028–2030（迁移高峰期） |

#### 机会 5：合规与审计（监管驱动）

| 维度 | 数据 |
|---|---|
| **驱动** | DORA、NIS2、CNSA 2.0、EU Quantum Act 采购规则、法国 ANSSI 2027 认证截止日 |
| **成本占比** | 总迁移的 5–15% |
| **机会** | PQC 合规审计工具；监管报告自动化；Quantum Act 采购文档生成（€105.92M 社会成本的主要部分） |
| **时间窗口** | 2027–2030（监管截止日密集期） |

#### 机会 6：供应商协调与合同管理

| 维度 | 数据 |
|---|---|
| **痛点** | 供应商时间错配是六大成本陷阱之一；银行依赖供应商的密码可见性 |
| **机会** | 供应商 PQC 就绪度评估平台；合同 PQC 条款模板；供应商路线图追踪工具 |
| **数据** | Quantum Act 要求采购程序包含 PQC 证明（3 投标者日 + 2 当局日/程序） |

#### 机会排序（确定性 × 规模 × 时间窗口）

| 排名 | 机会 | 确定性 | 规模 | 时间窗口 | 理由 |
|---|---|---|---|---|---|
| 1 | **HSM 替换 + 密钥迁移服务** | 最高 | 大（$1.8B–$7.5B 仅硬件） | 2027–2028 | 物理约束无法绕过；CapEx 必须花；服务链是蓝海 |
| 2 | **密码发现与清单** | 高 | 中 | 2026–2027 | 所有迁移始于发现；监管截止日最近；现有工具覆盖不全 |
| 3 | **应用改造** | 高 | 最大（40–60%） | 2028–2030 | 最大单项但难以产品化；咨询公司主导 |
| 4 | **测试与验证** | 中高 | 中 | 2028–2030 | 被低估；FIPS 140-3 验证是瓶颈 |
| 5 | **合规与审计** | 中 | 中 | 2027–2030 | 监管驱动；Quantum Act 采购规则创造新需求 |
| 6 | **供应商协调** | 中 | 小 | 2027–2029 | 痛点真实但工具化难度大 |

### 2.2 企业预算占比与分配

| 来源 | 指标 | 数值 | 来源链接 |
|---|---|---|---|
| **Forrester** | 量子安全占 IT 安全预算 | **>5%**（2026） | [forrester.com](https://forrester.com/press-newsroom/forrester-tech-security-2026-predictions/)；[cybrsecmedia.com](https://www.cybrsecmedia.com/quantum-security-spending-hits-a-tipping-point-why-5-of-security-budgets-now-belong-to-post-quantum-migration/) |
| **Gartner** | PQC 迁移占总 IT 预算 | **1%–5%**（至 2030） | [elisity.com](https://www.elisity.com/blog/cybersecurity-budget-planning-guide)；[softwarestrategiesblog.com](https://softwarestrategiesblog.com/2026/10/05/gartner-3q26-information-security-forecast-post-quantum-firewalls-2030/) |
| **BCG** | PQC 占年 IT 预算 | **2.5%–5%**（分数年） | [aiweekly.co](https://aiweekly.co/alerts/bcg-puts-rushed-bank-encryption-migration-at-25b-after-ai-alerts) |
| **Trusted Computing Group** | 计划投入 IT+安全预算的 6%–10% 用于 PQC | **58%** 的受访企业（2025） | [trustedcomputinggroup.org](https://trustedcomputinggroup.org/wp-content/uploads/State-of-PQC-Readiness-2025-November-2025.pdf) |
| **Sectigo** | 已有量子安全预算 | **40%** 显著增加（≥5%）；**53%** 增加（1%–5%） | [sectigo.com](https://www.sectigo.com/uploads/resources/Sectigo_State-of-Crypto-2026-report.pdf) |
| **Entrust/Ponemon** | 预算担忧（主要挑战） | **39%**（↑ 从 31%） | [postquantum.com](https://postquantum.com/security-pqc/entrust-ponemon-pqc-report-2026/) |
| **Keyfactor** | 既无紧迫感也无资金 | **40%**；仅 **17%** 表示资金与紧迫感匹配 | [keyfactor.com](https://www.keyfactor.com/press-releases/keyfactor-report-reveals-why-quantum-risk-awareness-has-yet-to-translate-into-readiness)（n=30，2026-10-05 调查） |
| **QuantumGate/UAE CSC** | GCC 市场已预算 PQC 迁移 | **64%**（n=125，UAE/沙特/卡塔尔） | [quantumgate.ae](https://quantumgate.ae/64-percent-of-gcc-organizations-budgeted-for-post-quantum-migration) |
| **Gartner** | 延迟惩罚 | 2027 年前未开始试点 → 全迁移成本至少高 **200%**；每延迟一年成本翻倍 | [gartner.com](https://gartner.com/en/newsroom/press-releases/2026-09-30-gartner-identifies-top-five-actions-for-cisos-to-take-by-end-of-2026)；[elisity.com](https://elisity.com/blog/cybersecurity-budget-planning-guide) |

### 2.2.1 资金与行动的关联

| 发现 | 数值 | 来源 |
|---|---|---|
| 有资金的团队已达到评估或更高阶段 | **85%** | [Keyfactor](https://www.keyfactor.com/press-releases/keyfactor-report-reveals-why-quantum-risk-awareness-has-yet-to-translate-into-readiness)（n=30） |
| 无资金的团队已达到评估或更高阶段 | **33%** | 同上 |
| 已完全评估量子脆弱系统 | **38%**（↑ 从 2025 年的 14%） | [Sectigo](https://www.sectigo.com/uploads/resources/Sectigo_State-of-Crypto-2026-report.pdf)（n=500，2026；2025 n=272 仅美欧，年同比为方向性） |
| 正在测试或试点 PQC | 仅 **7%** | [Keyfactor](https://www.keyfactor.com/press-releases/keyfactor-report-reveals-why-quantum-risk-awareness-has-yet-to-translate-into-readiness) |
| 报告活跃部署或迁移 | **0%** | 同上 |
| 对监管理解清晰（高）→ 已进入评估/规划/试点 | **100%**（所有高清晰度受访者） | 同上 |
| GCC 市场已开始密码发现 | **35%** | [QuantumGate](https://quantumgate.ae/post-quantum-readiness-report/)（n=125） |
| GCC 市场有明确路线图 | **42%** | 同上 |
| GCC 市场自评准备好（好/很好） | 仅 **34%** | 同上 |
| GCC 市场要求国家治理/本地控制的密码方案 | **98%** | 同上 |

### 2.2.2 美国联邦预算细节（GAO-27-108740，2026-10）

> **事实核查**：GAO 敏感版（2025-09）向 CISA 和 23 个机构发出 89 条建议；公开版（2026-10-06）没有新增建议。$7.1B 是 OMB 给国会的"rough order of magnitude"，不是承诺上限。21/24 机构提交了不完整的成本估算，3/24 没提交任何数据。所有 21 个做了估算的机构都承认数据不完全准确。S.3597 的 $85M/年是**提案**，未立法。

| 发现 | 数值 | 来源 |
|---|---|---|
| 24 个 CFO Act 机构中，完全实施 OMB 要求 preparatory practices 的 | **0 个** | [GAO-27-108740](https://www.gao.gov/assets/gao-27-108740.pdf)；[thequantuminsider.com](https://thequantuminsider.com/2026/10/07/federal-quantum-readiness-falls-short-as-agencies-face-cryptography-skills-gaps/) |
| 提交了不完整成本估算的机构 | **21/24** | 同上 |
| 未提交任何资金数据的机构 | **3/24** | 同上 |
| 承认估算不完全准确的机构 | **21/21**（所有做了估算的） | 同上 |
| 记录了迁移资金估算流程的机构 | **1/24** | 同上 |
| GAO 建议（敏感版，2025-09） | **89 条**（向 CISA + 23 个机构） | [gao.gov](https://www.gao.gov/products/gao-27-108740)；[rosettaquantum.com](https://rosettaquantum.com/blog/how-much-does-it-cost-to-migrate-to-post-quantum-cryptography-en) |
| GAO 建议（公开版，2026-10） | **0 条新增**（敏感版的公开版本） | [gao.gov](https://www.gao.gov/products/gao-27-108740) |
| NIST PQC 授权（S.3597，FY2026–FY2030） | **$85M/年**（最高 $425M/5 年），含量子活动，非 PQC 专项，**提案未立法** | [nextmsc.com](https://www.nextmsc.com/industry-deep-dive/post-quantum-cryptography-budgeting) |
| QuSecure 联邦合同（FA864924P1081） | 原始 $1.23M → 净义务 **$3.07M**（+150.5%） | [thepricer.org](https://www.thepricer.org/how-much-would-it-cost-to-replace-rsa-encryption) |
| Cloudflare 后量子 Web 流量份额（2025-01 至 12-02） | **52%**（人类生成流量）；**73%**（总流量） | [nextmsc.com](https://www.nextmsc.com/industry-deep-dive/post-quantum-cryptography-budgeting)；[thepricer.org](https://www.thepricer.org/how-much-would-it-cost-to-replace-rsa-encryption) |
| Google 内部 PQC 迁移目标 | **2029**（2026-03-25 宣布）；Google Cloud 目标 2027 底缓解 store-now-decrypt-later | [nextmsc.com](https://www.nextmsc.com/industry-deep-dive/post-quantum-cryptography-budgeting)；[sectigo.com](https://www.sectigo.com/uploads/resources/Sectigo_State-of-Crypto-2026-report.pdf) |
| 英国议会确认 | 未建立政府范围迁移成本估算；各部门纳入既有支出流程 | [questions-statements.parliament.uk](https://questions-statements.parliament.uk/written-questions/detail/2026-10-16/35511/)（via [thepricer.org](https://www.thepricer.org/how-much-would-it-cost-to-replace-rsa-encryption)） |
| 英国 DCC（智能电表）PQC 项目 | Ofgem 确定 Required Revenue **£1,163.0M**（2026-11 至 2028-03），但 PQC 专项金额未公开 | [nextmsc.com](https://www.nextmsc.com/industry-deep-dive/post-quantum-cryptography-budgeting) |

### 2.3 具体企业/机构披露

| 实体 | 披露 | 来源 |
|---|---|---|
| **JPMorgan Chase** | 2026 技术预算 **$19.8B**（+10%），未单独披露 PQC 份额 | [businessinsider.com](https://www.businessinsider.com/jpmorgan-tech-budget-ai-20-billion-jamie-dimon-2026-2) |
| **韩国 5 大商业银行** | 2025 上半年信息保护预算合计 **₩3,101 亿**（~$230M）；PQC 转换估算 **₩2.4T**（~$1.8B），约为年信息保护预算的 4 倍 | [dataeconomy.co.kr](https://www.dataeconomy.co.kr/news/articleView.html?idxno=35870) |
| **Cloudflare** | 将所有产品和内部系统转换为抗量子方法的目标从 2029 提前到 **2027 底** | [hankyung.com](https://www.hankyung.com/article/2026120406011) |
| **中国上市银行** | 多家已披露抗量子密码（PQC）布局相关信息；国泰海通联合格尔软件、海光信息 2026-05 发布抗量子密码平滑迁移方案，已在证券网上交易环境完成部署 | [cnfin.com](https://m.cnfin.com/yw-lb//zixun/20261103/4490394_1.html) |
| **EBA（欧洲银行管理局）** | 85 家欧洲银行中仅 **8%** 有可执行的 PQC 迁移路线图 | [tokenpost.com](https://www.tokenpost.com/news/regulation/70125)；[bloomingbit.io](https://en.bloomingbit.io/feed/news/125895) |
| **PwC** | 71 个国家企业调查中，仅 **21%** 引入了量子安全；**49%** 尚未着手 | [edaily.co.kr](https://marketin.edaily.co.kr/News/ReadE?newsId=01918806645676552) |

### 2.4 成本构成（通用比例）

| 组件 | 占比 | 说明 | 来源 |
|---|---|---|---|
| 发现与清单（CBOM） | 5–15% | 前置条件；未完成前估算应视为下限 | [QSECDEF](https://quantumsecuritydefence.com/insights/pqc-migration-cost-benchmarks-enterprise/) |
| **库迁移** | **40–60%** | 最大单项 | 同上 |
| **HSM 替换** | **15–30%** | 资本支出；企业级 HSM $20K–$100K/台 | 同上 |
| 人员培训 | 5–10% | 常被遗漏 | 同上 |
| 审计与保证 | 5–15% | 合规证明 | 同上 |
| 测试与验证 | 25–40%（占应用迁移成本） | 一个组织发现测试消耗了总迁移预算的 40%，初始估算为 15% | [PostQuantum.com](https://postquantum.com/pqc-governance/pqc-migration-cost/) |

### 2.5 六大成本陷阱

| 陷阱 | 说明 | 来源 |
|---|---|---|
| 发现陷阱 | 预算 $100–200K 买工具，实际是 $2–5M 的项目 | [PostQuantum.com](https://postquantum.com/pqc-governance/pqc-migration-cost/) |
| 范围级联 | 算法迁移只占 10–20%，其余 80–90% 是应用重构、供应商协调、测试 | 同上 |
| 供应商时间错配 | 你的时间表和供应商的对不上 | 同上 |
| 混合运营税 | 同时运行两套密码栈数年的持续成本 | 同上 |
| 重做乘数 | 每个项目至少一次重大返工，估算需乘 1.5–2x | 同上 |
| 预算结构陷阱 | 独立 CapEx vs OpEx 吸收 vs 分散到 BU | 同上 |

---

## 2.6 迁移顺序：什么先迁，什么后迁

### 2.6.1 核心原则：两条并行轨道，不是串行列表

**来源**：[Applied Quantum PQC Migration Framework v3.0](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf)（Marin Ivezic，2026-09）；[Keyfactor](https://www.keyfactor.com/education-center/pqc-migration-guide-how-to-migrate-to-post-quantum-cryptography/)；[NCSC](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)；[Secria](https://secria.me/blog/pqc-migration-roadmap)

早期框架把"密钥交换 → 签名 → 静态数据"作为单一优先级列表。**v2.1 废除了这种串行化**（v3.0 延续），因为把签名当作"第二梯队"会系统性地延迟那些**前置时间最长**的迁移（PKI 架构决策、工具链支持、HSM 依赖）。

正确的模型是**两条并行轨道**：

| 轨道 | 内容 | 驱动力 | 为什么先/后 |
|---|---|---|---|
| **Track A：密钥交换与机密性** | TLS、VPN、SSH、邮件、静态数据加密 | **HNDL**（现在截获，将来解密） | 不需要 CRQC 就能受害；今天录制的流量明天可被解密 |
| **Track B：签名、PKI 与认证** | 代码/固件签名、CA 基础设施、文档签名、令牌 | **TNFL**（将来伪造）+ **前置时间** | 伪造需要 CRQC，但 PKI 迁移前置时间最长（根 CA 有效期 20 年），必须提前启动 |

**关键洞察**：签名迁移**不是**"等密钥交换做完再说"。Track B 必须与 Track A **并行启动**，因为：
- 根 CA 和固件签名密钥一旦部署，有效期 10–20 年
- 伪造的更新会传播到所有信任它的下游系统
- PKI 架构决策、工具链支持、HSM 依赖都需要提前规划

### 2.6.2 Track A：密钥交换（按暴露面排序）

| 顺序 | 目标 | 为什么 | 来源 |
|---|---|---|---|
| **1** | **面向互联网的 TLS 和合作伙伴 VPN** | 每条迁移的通道都停止向部署在某个位置的收集器添加会话。HNDL 风险最高 | [Applied Quantum Framework](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf)；[Encryption Consulting](https://www.encryptionconsulting.com/pqc-migration-strategy/) |
| **2** | **内部东西向流量** | 暴露面低于互联网，但仍在 HNDL 范围内 | 同上 |
| **3** | **应用内嵌密钥建立** | 最分散，依赖应用代码变更 | 同上 |

**典型首波（90 天）**：

| 时间 | 工作 | 退出证据 |
|---|---|---|
| 天 1–30 | 选择优先工作流，映射终止点和密钥路径，识别所有者，请求供应商确切支持 | 审查过的依赖图 + 优先 backlog |
| 天 31–60 | 试点支持的密钥建立，复现兼容性故障，设计 PKI 和存储变更 | 来自实际客户端构建的测试记录；文档化的差距和恢复计划 |
| 天 61–90 | 金丝雀发布已批准的路由，观察协商的保护，演练恢复，仅在标准通过时扩展 | 生产路由证据、异常登记册和拥有所有者的下一波计划 |

来源：[NeuralTrust](https://neuraltrust.ai/blog/post-quantum-cryptography-migration-guide)

**具体协议**：

| 协议 | 迁移内容 | 标准 | 状态 |
|---|---|---|---|
| **TLS** | 混合 ML-KEM 密钥交换（X25519MLKEM768） | TLS 1.3 + 混合组 | OpenSSL 3.5、Go 1.24、Chrome/Firefox/Safari 已默认 |
| **VPN（IKEv2）** | RFC 9370 混合密钥交换 | RFC 8784/9242/9370 | Palo Alto、Cisco 等厂商固件支持中 |
| **SSH** | mlkem768x25519-sha256 | RFC 10042 | OpenSSH 10.0 默认 |
| **邮件（S/MIME/OpenPGP）** | RFC 9936（CMS 中的 ML-KEM） | RFC 9936 | 早期；RFC Editor 队列 |
| **静态数据** | 信封加密的 DEK/KEK 路径 | 无统一标准 | 需逐数据流评估 |

来源：[Skopx](https://skopx.com/post-quantum/post-quantum-migration-plan)；[Secria](https://secria.me/blog/pqc-migration-roadmap)；[Red Hat](https://access.redhat.com/kb/guidance-on-accelerated-post-quantum-migration)

### 2.6.3 Track B：签名与 PKI（按信任锚寿命和前置时间排序）

| 顺序 | 目标 | 为什么 | 来源 |
|---|---|---|---|
| **1** | **代码和固件签名** | 伪造的更新会传播到所有信任它的下游系统；设备验证根在制造时固定，有效期 10+ 年 | [Applied Quantum Framework](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf)；[NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/) |
| **2** | **CA 现代化和密钥寿命缩短** | 根 CA 有效期 20 年；必须提前规划 | [NCSC](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) |
| **3** | **终端实体和文档签名** | 依赖 CA 和信任链就绪 | [Applied Quantum Framework](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf) |

**短寿命 vs 长寿命**：

| 类型 | 优先级 | 理由 |
|---|---|---|
| 短寿命会话令牌 | **低** | TNFL 利用窗口受限于其寿命 |
| 令牌签名密钥 | **高**（Track B 资产） | CRQC 恢复的签名密钥会铸造新凭证和新鲜过期时间 |
| 长寿命凭证（passkeys、设备证书、令牌签名密钥） | **高** | 标准 Track B 优先级 |

来源：[Applied Quantum Framework](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf)

**PKI 迁移模型**（[NCSC](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)）：

| 模型 | 描述 | 适用场景 |
|---|---|---|
| **并行 PKI** | 新的 PQC PKI 与传统 PKI 并行运行 | 最常见；需要协议支持证书协商（TLS、IKE） |
| **交叉签名根** | 新 PQC 根交叉签名旧根，允许未升级证书仍被验证 | 过渡期；非升级证书可继续验证 |
| **一步跳转** | 从遗留直接跳到新 PKI，不运行两者 | 非常受控的环境 |

**关键约束**：在 PKI 迁移完成、传统证书过期或撤销之前，系统**不提供量子安全认证**。

### 2.6.4 五阶段路线图（2026–2035）

**来源**：[Secria](https://secria.me/blog/pqc-migration-roadmap)；[ArcQubit](https://www.arcqubit.ai/blog/pqc-migration-roadmap)；[NCSC](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)；[OMB M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf)

| 阶段 | 完成时间 | 内容 | 对齐的日期 |
|---|---|---|---|
| **1. 发现** | 2027 底 | 密码资产清单（CBOM）、数据寿命、供应商清单 | NCSC：2028 完成发现 |
| **2. 优先排序** | 2028 中 | 每系统策略、排序计划、预算、供应商要求 | NCSC：2028 初始计划 |
| **3. 混合密钥交换** | 2029–2030 | TLS、VPN、SSH、邮件和静态数据迁移到 ML-KEM 混合 | 厂商目标 2029；NIST 2030 后弃用 |
| **4. 签名和 PKI** | 2031 | 代码签名、证书、内部 PKI、令牌 | NCSC 最高优先级 2031；美国联邦签名 2031 底 |
| **5. 完成** | 2035 | 长尾、遗留退役、关闭纯经典路径 | NCSC 和 NIST：2035 |

**注意**：此表综合多个外部来源（Secria、ArcQubit、NCSC、OMB M-26-15），**不是** Applied Quantum Framework 的直接路线图。Applied Quantum Framework 的 Activity 4.2 使用不同的 Year 1–5 结构：

| 年份 | 焦点 | 关键里程碑 |
|---|---|---|
| **Year 1** | Foundation | Crypto-BOM v1；2–4 个混合试点（TLS、VPN）；供应商承诺；策略更新；团队培训 |
| **Year 2** | Tier-1 Rollout | 所有 Tier-1 互联网端点部署混合/PQC；PKI 密钥寿命缩短；代码签名双签试点 |
| **Year 3** | Bulk Migration | Tier-2 系统迁移；内部东西向流量混合启用；HSM 固件升级；供应商产品升级跟踪 |
| **Year 4** | Long Tail & OT | Tier-3/4 系统处理；OT 网关保护部署；嵌入式设备迁移或遏制；补偿控制 |
| **Year 5** | Hardening & Agility | 消除剩余补偿控制；实现全资产 crypto-agility；从混合过渡到纯 PQC；达到目标成熟度 |

来源：[Applied Quantum Framework](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf)，Activity 4.2

### 2.6.5 发现优先级分层

**来源**：[Applied Quantum Framework](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf)，Activity 1.0 Step 3

| 优先级 | 描述 | 目标时间 | 覆盖 |
|---|---|---|---|
| **A** | 互联网暴露 + 处理长寿命机密数据或信任锚 | 30–60 天 | **20–30% 的发现努力 → 70–80% 的风险覆盖** |
| **B** | 内部 Tier-1 系统，Significant 数据敏感性 | 60–120 天 | 中等 |
| **C** | 其他所有 | 6–12 个月（持续） | 剩余 |

**事实核查**：此表与框架 Activity 1.0 Step 3 完全一致。框架原文："This approach delivers 70–80% of risk coverage with 20–30% of total discovery effort."（第 49 页）

### 2.6.6 典型迁移顺序（综合多来源）

**来源**：[PostQuantumField](https://www.postquantumfield.com/blog/post-quantum-migration-checklist)；[Nomios](https://www.nomios.com/news-blog/planning-transition-post-quantum-cryptography-pqc)；[Encryption Consulting](https://www.encryptionconsulting.com/pqc-migration-strategy/)；[NeuralTrust](https://neuraltrust.ai/blog/post-quantum-cryptography-migration-guide)

| 顺序 | 目标 | HNDL 风险 | 最佳首步 | 关键依赖 |
|---|---|---|---|---|
| **1** | **TLS 边缘终止**（面向互联网） | 高，所有入站流量 | 混合 ML-KEM 密钥交换 | OpenSSL 3.5 或厂商 TLS 更新 |
| **2** | **站点到站点 VPN（IKEv2）** | 高，所有隧道流量 | RFC 9370 混合密钥交换 | 厂商固件支持 |
| **3** | **内部 PKI 和 CA 层级** | 高，长寿命认证链 | 混合 ML-DSA 证书 | HSM ML-DSA 支持 |
| **4** | **代码签名** | 高，长寿命工件 | ML-DSA 签名密钥和链 | HSM 固件或硬件刷新 |
| **5** | **SSH 密钥交换和认证** | 中 | mlkem768x25519-sha256 | OpenSSH 10.0+ |
| **6** | **内部 TLS 和认证** | 低（但仍需要） | 混合密钥交换 | 同上 |
| **7** | **嵌入式和遗留系统** | varies | 补偿控制、隔离或计划替换 | 设备寿命和更新可行性 |

**通常先迁的**（[PostQuantumField](https://www.postquantumfield.com/blog/post-quantum-migration-checklist)）：
1. 面向互联网的 TLS 密钥建立，携带长寿命敏感数据
2. 长寿命签名密钥（根 CA、代码签名、固件密钥）
3. 通过公共网络携带敏感数据的 VPN 隧道
4. 面向互联网系统的 SSH 密钥交换和认证
5. 内部 TLS 和认证（优先级较低，但仍需要）

**重要说明**：此表呈现为**串行顺序**，但 Applied Quantum Framework 的 Two-Track Migration Model 明确指出：**Track A（密钥交换）和 Track B（签名/PKI）必须作为并行工作流运行，不是串行列表**。框架原文："Earlier versions of this framework presented key exchange, then signatures, then data at rest as a single priority order; v2.1 retires that serialization, because treating signatures as second in line systematically delays the migrations with the longest lead times."（第 99–100 页）

正确的理解是：
- **Track A 内部**：按暴露面排序（互联网 TLS/VPN → 内部东西向 → 应用内嵌）
- **Track B 内部**：按信任锚寿命和前置时间排序（代码/固件签名 → CA 现代化 → 终端实体）
- **Track A 与 Track B 之间**：并行启动，Track B 应在 90 天内启动（第 132 页）

### 2.6.7 什么**不**需要迁移

| 组件 | 为什么不需要 | 来源 |
|---|---|---|
| **对称加密（AES、SHA-2、SHA-3）** | Grover 算法只给出平方根加速；AES-256 保持 ~128 位量子安全，SHA-512 保持 ~256 位 | [global-pqc-upgrade-algorithms.md](./global-pqc-upgrade-algorithms.md)；[Skopx](https://skopx.com/post-quantum/post-quantum-migration-plan) |
| **短寿命会话令牌** | TNFL 利用窗口受限于寿命 | [Applied Quantum Framework](https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf) |

### 2.6.8 迁移顺序的机会映射

| 迁移阶段 | 对应机会（见 2.1.1） | 时间窗口 |
|---|---|---|
| Track A 首波（TLS/VPN） | 密码发现与清单（机会 2） | 2026–2027 |
| Track A 完整（2029–2030） | 应用改造（机会 3） | 2028–2030 |
| Track B 首波（代码/固件签名） | HSM 替换 + 密钥迁移（机会 1） | 2027–2028 |
| Track B 完整（PKI，2031） | 测试与验证（机会 4）、合规与审计（机会 5） | 2028–2031 |
| 完成（2035） | 供应商协调（机会 6） | 2032–2035 |

**关键洞察**：HSM 替换（机会 1）的采购高峰在 **2027–2028**，因为 Track B 的首波（代码/固件签名）需要 HSM 支持。框架指出："HSM procurement alone can take 6–12 months from order to deployment"（第 156 页），以及"Organizations that wait until Year 3 to discover their HSMs don't support PQC key types face 12–18 month delays for procurement, delivery, and deployment"（第 168 页）。倒推 2030/2031 截止日，**2027–2028 是采购窗口**。

---

## 3. PQC 市场规模（产品和服务）

| 来源 | 2025 | 2026 | 2030 | 2031 | 2034 | CAGR |
|---|---|---|---|---|---|---|
| Grand View Research | $1.6B | $2.2B | — | — | — | — |
| ResearchAndMarkets | — | $0.60B | — | $3.80B | — | 44.5% |
| Market Growth Reports | $0.42B | — | $2.84B | — | — | 46.2% |
| MarketsandMarkets（美国） | $203.9M | — | $1.22B | — | — | — |
| AMEC Research | $0.58B | $0.84B | — | — | — | — |
| Meticulous Research（金融） | — | $0.8–1.2B | — | — | $12–18B | 38–42% |
| openpr.com | — | — | — | — | $26.25B | — |
| Signisys | — | — | — | — | $17.69B | — |

**美国 PQC 迁移服务市场**（LinkedIn / FnH）：2026 年 $2.5B → 2036 年 $30.5B（CAGR 28.5%）。

**关键判断**：这些是**产品和服务市场**（安全厂商的收入），不是**企业迁移支出**。两者不能混为一谈。

---

## 4. 网络安全整体预算中的 PQC

| 来源 | 指标 | 数值 |
|---|---|---|
| **Gartner** | 2026 全球信息安全支出 | **$247.5B**（+12.7% 恒定汇率） |
| **Gartner** | 2030 预测 | **$372.8B** |
| **Gartner** | PQC 对防火墙的影响 | 2027 防火墙支出增长从 7.8% 上调到 **13.4%**（唯一上调的类别） |
| **Gartner** | 延迟惩罚 | 2027 年前未开始 PQC 试点的组织，全迁移成本至少高 **200%** |
| **IANS Research** | 安全占 IT 预算 | 2026 年 **9.9%**（2025 年 10.9%） |
| **Forrester** | 量子安全占 IT 安全预算 | **>5%**（2026） |

来源：[softwarestrategiesblog.com](https://softwarestrategiesblog.com/2026/10/05/gartner-3q26-information-security-forecast-post-quantum-firewalls-2030/)；[elisity.com](https://www.elisity.com/blog/cybersecurity-budget-planning-guide)；[forrester.com](https://forrester.com/press-newsroom/forrester-tech-security-2026-predictions/)

---

## 5. 中国：特殊路径

### 5.1 算法主权

- **NGCC**（新一代商用密码算法）：2025-02 启动，2026-09-20 公布第一轮候选（84 个公钥 + 35 个哈希），首轮评估预计 2027-06 完成
- **不与 NIST 互操作**：中国拒绝任何已在其他地方标准化的算法
- **标准预计**：2027 底–2028 初（行业预期，非官方时间表）
- **无迁移截止日**：中国没有 PQC 迁移的官方时间表或约束性规则
- 来源：[niccs.org.cn](https://niccs.org.cn/symmbzyjy/tzgg/pc/content/2100859557292625920/content_2100859557292625920.html)；[pqc-security.org](https://pqc-security.org/countries/china)；[reuters.com](https://www.reuters.com/world/asia-pacific/china-likely-have-standards-post-quantum-crytography-3-years-expert-says-2026-03-19/)

### 5.2 产业状态

- **咨询热、采购冷**：2026-12 NSA 警告后，A 股量子科技概念股大涨，但上市公司公告称"抗量子密码产品尚未形成规模化收入"
- **双轨并行**：奇安信等国际侧适配 NIST PQC 标准以支持出海，国内侧参与 NGCC 征集
- **密码敏捷性架构**：算法支持热加载、热卸载，可在不中断业务的情况下在线切换
- **银行业**：中国人民银行金融研究所牵头起草《银行业抗量子计算密码迁移管理指南》（2026-04-17），但是研究部门而非监管部门
- **市场预测**：Meticulous Research 预计 2026 年金融机构 PQC 支出 $0.8B–$1.2B，2034 年 $12B–$18B
- 来源：[21jingji.com](https://www.21jingji.com/article/20261209/herald/f9dd882225287b2fbc902e4830af0fd3.html)；[cnfin.com](https://m.cnfin.com/yw-lb//zixun/20261103/4490394_1.html)；[cls.cn](https://m.cls.cn/detail/2552486)

### 5.3 QKD 与 PQC 并行

- 中国 QKD（量子密钥分发）已有国家标准（2026-05 发布，2026-12-01 实施）
- PQC 与 QKD 并行布局，"国密托底、PQC 增强"是务实路径
- 来源：[21jingji.com](https://www.21jingji.com/article/20261209/herald/f9dd882225287b2fbc902e4830af0fd3.html)

---

## 6. 关键判断

### 6.1 政府 vs 企业投入的断层

| 维度 | 政府 | 企业 |
|---|---|---|
| 有预算数字的 | 仅美国（$7.1B） | 无单独披露；只有行业级估算 |
| 有汇总估算的 | 美国（OMB）；韩国金融（业界估算 ₩2.4T） | BCG $12B/$25B；Everest $6.5B–$7.5B；Meticulous $0.8B–$1.2B（2026） |
| 预算占比 | N/A | Forrester >5% IT 安全预算；Gartner 1%–5% IT 预算；BCG 2.5%–5% |
| 实际支出 | 美国联邦已开始（各机构提交计划） | 绝大多数企业仍在发现/规划阶段 |

### 6.2 核心数字汇总

| 数字 | 含义 | 来源 |
|---|---|---|
| **$7.1B** | 美国联邦 PQC 迁移（2025–2035） | OMB |
| **$12B / $25B** | 全球银行业有序/压缩迁移 | BCG via FT |
| **$6.5B–$7.5B** | 全球 Top 50 金融服务企业累计（至 2030） | Everest Group |
| **$0.8B–$1.2B** | 2026 年金融+市场基础设施 PQC 支出 | Meticulous Research |
| **$12B–$18B** | 2034 年金融+市场基础设施 PQC 支出 | Meticulous Research |
| **>5%** | 量子安全占 IT 安全预算（2026） | Forrester |
| **1%–5%** | PQC 迁移占总 IT 预算（至 2030） | Gartner |
| **200%** | 延迟到 2027 年后的成本惩罚 | Gartner |
| **₩2.4T (~$1.8B)** | 韩国金融 PQC 转换 | 业界估算 |
| **$625M–$1.2B** | 英国金融 PQC 迁移 | BCG |
| **$400M–$750M** | 全球汽车业 PQC 转换 | BCG |

### 6.3 时间线

| 时间 | 事件 |
|---|---|
| 2026 | 美国联邦各机构提交迁移计划（10-22）；EU 成员国启动国家战略；德国/荷兰/新加坡/加拿大各有截止日 |
| 2027 | 法国 ANSSI 停止认证非 PQC 产品；中国 NGCC 首轮评估完成；日本路线图 |
| 2028 | 英国发现完成；美国 M-26-15 Phase 3 开始 |
| 2029 | 金融+市场基础设施 PQC 支出拐点（Meticulous）；加拿大高优先级 |
| **2030** | **美国联邦 HVA/高影响系统密钥建立完成；EU 高风险完成；德国高风险完成；荷兰高风险完成；澳大利亚停止 RSA/ECDH；G2H 金融关键系统** |
| **2031** | **英国最高优先级完成；新加坡 CII 完成；韩国关键系统（草案）；加拿大高优先级完成** |
| **2035** | **全面迁移（几乎所有司法管辖区）；NIST 弃用 RSA/ECC；中国标准落地后开始** |

### 6.4 没有回答的问题

1. **单个企业的实际 PQC 支出是多少？** 没有银行或大型企业在 10-K/年报中单独披露 PQC 预算。JPMorgan 的 $19.8B 技术预算中 PQC 占多少，无人知道。
2. **欧洲企业的实际支出是多少？** EBA 调查显示 85 家欧洲银行中仅 8% 有可执行路线图，但无支出数据。
3. **中国企业的实际支出是多少？** 上市公司公告称"尚未形成规模化收入"，但无反向数据（企业侧支出）。
4. **HSM 替换的实际成本分布如何？** QSECDEF 给出 $20K–$100K/台的估算，但无实际采购数据。
5. **PQC 市场规模预测的可靠性如何？** 所有数字都是分析师预测，无一家厂商披露 PQC 相关收入。

---

## 来源索引

| # | 来源 | URL | 用于 |
|---|---|---|---|
| 1 | White House PQC Report 2024 | https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/07/REF_PQC-Report_FINAL_Send.pdf | 美国 $7.1B |
| 2 | OMB M-26-15 | https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf | 美国联邦时间表 |
| 3 | NSA CNSA 2.0 | https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/ | 美国 NSS |
| 4 | EU Digital Strategy - PQC | https://digital-strategy.ec.europa.eu/en/policies/post-quantum-cryptography | EU 路线图 |
| 5 | Germany BSI Guideline | https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Krypto/Leitlinie-Umstellung-PQC.html | 德国时间表 |
| 6 | ANSSI Views on PQC | https://messervices.cyber.gouv.fr/guides/en-anssi-views-post-quantum-cryptography-transition | 法国立场 |
| 7 | Netherlands Quantum Strategy | https://www.tweedekamer.nl/kamerstukken/detail?id=2026D48409&did=2026D48409 | 荷兰战略 |
| 8 | UK GCU Strategic Approach | https://www.security.gov.uk/policy-and-guidance/pqc-migration/pqc-strategic-approach/ | 英国政府战略 |
| 9 | UK NCSC Timelines | https://www.ncsc.gov.uk/guidance/pqc-migration-timelines | 英国时间表 |
| 10 | Singapore CSA | https://www.csa.gov.sg/news-events/press-releases/csa-sets-out-quantum-safe-migration-timeline-for-organisations-and-launches-new-grant/ | 新加坡时间表+资助 |
| 11 | Canada ITSP.40.111 | https://www.cyber.gc.ca/en/guidance/roadmap-migration-post-quantum-cryptography-government-canada-itsm40001 | 加拿大时间表 |
| 12 | Australia ASD | https://www.cyber.gov.au/sites/default/files/2025-09/Planning%20for%20post-quantum%20cryptography%20%28September%202025%29.pdf | 澳大利亚时间表 |
| 13 | China ICCS NGCC | https://niccs.org.cn/symmbzyjy/tzgg/pc/content/2100859557292625920/content_2100859557292625920.html | 中国算法征集 |
| 14 | pqc-security.org China | https://pqc-security.org/countries/china | 中国状态 |
| 15 | Reuters - China PQC standards | https://www.reuters.com/world/asia-pacific/china-likely-have-standards-post-quantum-crytography-3-years-expert-says-2026-03-19/ | 中国标准预期 |
| 16 | FT - BCG bank migration | https://ft.com/content/523d684d-0aca-409b-9ba6-5f8623f189f1 | BCG $12B/$25B |
| 17 | ChipDispatch - BCG | https://chipdispatch.com/articles/banks-rushed-post-quantum-upgrade-could-cost-25-billion | BCG 细节 |
| 18 | AIWeekly - BCG | https://aiweekly.co/alerts/bcg-puts-rushed-bank-encryption-migration-at-25b-after-ai-alerts | BCG 英国 $625M–$1.2B |
| 19 | Everest Group | https://www.everestgrp.com/blogs/post-quantum-cryptography-pqc-readiness-in-bfsi-why-the-migration-clock-has-already-started | Top 50 金融 $130M–$150M/家 |
| 20 | Meticulous Research | https://www.meticulousresearch.com/meticulous-next/meticulous-next-post-quantum-cryptography-banking-market-outlook-2026-2034 | 金融 PQC 市场 |
| 21 | QSECDEF | https://quantumsecuritydefence.com/insights/pqc-migration-cost-benchmarks-enterprise/ | 企业成本基准 |
| 22 | PostQuantum.com - Cost | https://postquantum.com/pqc-governance/pqc-migration-cost/ | 大型企业三场景 |
| 23 | PostQuantum.com - Entrust/Ponemon | https://postquantum.com/security-pqc/entrust-ponemon-pqc-report-2026/ | 企业准备度 |
| 24 | Forrester 2026 Predictions | https://forrester.com/press-newsroom/forrester-tech-security-2026-predictions/ | >5% IT 安全预算 |
| 25 | Gartner 3Q26 Forecast | https://softwarestrategiesblog.com/2026/10/05/gartner-3q26-information-security-forecast-post-quantum-firewalls-2030/ | $247.5B；200% 延迟惩罚 |
| 26 | Elisity - Cybersecurity Budget 2027 | https://www.elisity.com/blog/cybersecurity-budget-planning-guide | Gartner 1%–5%；IANS 9.9% |
| 27 | TCG State of PQC Readiness 2025 | https://trustedcomputinggroup.org/wp-content/uploads/State-of-PQC-Readiness-2025-November-2025.pdf | 58% 计划 6%–10% |
| 28 | Sectigo State of Crypto 2026 | https://www.sectigo.com/uploads/resources/Sectigo_State-of-Crypto-2026-report.pdf | 40% 显著增加预算 |
| 29 | dataeconomy.co.kr - Korea | https://www.dataeconomy.co.kr/news/articleView.html?idxno=35684 | 韩国 ₩2.4T |
| 30 | dataeconomy.co.kr - Korea banks | https://www.dataeconomy.co.kr/news/articleView.html?idxno=35870 | 韩国 5 大银行预算 |
| 31 | 21jingji.com - China PQC | https://www.21jingji.com/article/20261209/herald/f9dd882225287b2fbc902e4830af0fd3.html | 中国产业状态 |
| 32 | cnfin.com - China PQC | https://m.cnfin.com/yw-lb//zixun/20261103/4490394_1.html | 中国银行业+Meticulous |
| 33 | cls.cn - China PQC | https://m.cls.cn/detail/2552486 | 中国产业+双轨 |
| 34 | hankyung.com - Korea | https://www.hankyung.com/article/2026120406011 | BCG 汽车/制造；Cloudflare |
| 35 | bloomingbit.io - Korea | https://en.bloomingbit.io/feed/news/125895 | EBA 8%；BCG |
| 36 | tokenpost.com - EBA | https://www.tokenpost.com/news/regulation/70125 | EBA 85 家银行 |
| 37 | edaily.co.kr - Korea | https://marketin.edaily.co.kr/News/ReadE?newsId=01918806645676552 | PwC 21%/49% |
| 38 | businessinsider.com - JPMorgan | https://www.businessinsider.com/jpmorgan-tech-budget-ai-20-billion-jamie-dimon-2026-2 | JPMorgan $19.8B |
| 39 | quantumzeitgeist.com - Deadlines | https://quantumzeitgeist.com/pqc-deadlines-by-country/ | 各国截止日 |
| 40 | ssh.com - Global PQC | https://www.ssh.com/academy/the-global-shift-to-post-quantum-cryptography-pqc-regional-initiatives | 日本/新加坡/韩国 |
| 41 | encryptionconsulting.com - Deadlines | https://www.encryptionconsulting.com/pqc-migration-deadlines-by-country/ | 全球截止日 |
| 42 | pqshield.com - Timelines | https://pqshield.com/timelines/ | CNSA 2.0 |
| 43 | fortanix.com - Roadmap | https://www.fortanix.com/blog/practical-roadmap-for-post-quantum-cryptography-pqc-migration | 荷兰/澳大利亚 |
| 44 | openssl-corporation.org - Deadlines | https://openssl-corporation.org/blog/post-quantum-cryptography-now-has-deadlines.html | 法国/日本/韩国 |
| 45 | gsma.com - Government Initiatives | https://www.gsma.com/newsroom/post-quantum-government-initiatives-by-country-and-region/ | 各国算法+时间表 |
| 46 | cybrsecmedia.com - 5% | https://www.cybrsecmedia.com/quantum-security-spending-hits-a-tipping-point-why-5-of-security-budgets-now-belong-to-post-quantum-migration/ | Forrester 5% |
| 47 | signisys.com - Quantum Spending | https://www.signisys.com/blog/quantum-security-spending/ | 5%；$17.69B by 2034 |
| 48 | openpr.com - PQC Market | https://www.openpr.com/news/4679007/post-quantum-cryptography-market-heads-toward-us-26-25 | $26.25B by 2035 |
| 49 | qcomply.tech - Compliance | https://qcomply.tech/compliance/ | 瑞士；NIS2 |
| 50 | intercede.com - $7.1B question | https://www.intercede.com/the-7-1bn-question-budgeting-for-post-quantum-credential-migration/ | $7.1B 分析 |
| 51 | GAO-27-108740 | https://www.gao.gov/assets/gao-27-108740.pdf | 美国联邦机构准备度、成本估算缺口 |
| 52 | thepricer.org - RSA replacement cost | https://www.thepricer.org/how-much-would-it-cost-to-replace-rsa-encryption | QuSecure 合同、Cloudflare 流量、英国 DCC |
| 53 | rosettaquantum.com - PQC cost | https://rosettaquantum.com/blog/how-much-does-it-cost-to-migrate-to-post-quantum-cryptography-en | $7.1B 审计细节、GAO 建议 |
| 54 | nextmsc.com - PQC budgeting | https://www.nextmsc.com/industry-deep-dive/post-quantum-cryptography-budgeting | NIST 授权、Google 目标、Cloudflare、英国 DCC |
| 55 | Keyfactor report | https://www.keyfactor.com/press-releases/keyfactor-report-reveals-why-quantum-risk-awareness-has-yet-to-translate-into-readiness | 40% 无资金、85% vs 33% |
| 56 | QuantumGate GCC report | https://quantumgate.ae/post-quantum-readiness-report/ | GCC 64% 预算、35% 发现 |
| 57 | Gartner CISO actions | https://gartner.com/en/newsroom/press-releases/2026-09-30-gartner-identifies-top-five-actions-for-cisos-to-take-by-end-of-2026 | 200% 延迟惩罚、1%–5% |
| 58 | thequantuminsider.com - GAO | https://thequantuminsider.com/2026/10/07/federal-quantum-readiness-falls-short-as-agencies-face-cryptography-skills-gaps/ | GAO 发现细节 |
| 59 | UK Parliament written answer | https://questions-statements.parliament.uk/written-questions/detail/2026-10-16/35511/ | 英国无中央估算 |
| 60 | postquantum.com - Sectigo analysis | https://postquantum.com/security-pqc/sectigo-crypto-agility-survey/ | Sectigo 调查分析 |
| 61 | Applied Quantum PQC Migration Framework v3.0 | https://pqcframework.org/wp-content/uploads/2026/09/The-Applied-Quantum-PQC-Migration-Framework-Universal-v3.0.pdf | 双轨模型、迁移顺序、发现优先级 |
| 62 | Keyfactor PQC Migration Guide | https://www.keyfactor.com/education-center/pqc-migration-guide-how-to-migrate-to-post-quantum-cryptography/ | 分阶段策略、签名 vs 密钥交换 |
| 63 | NCSC PQC Migration Timelines | https://www.ncsc.gov.uk/guidance/pqc-migration-timelines | PKI 迁移模型、企业 PKI |
| 64 | Secria PQC Migration Roadmap | https://secria.me/blog/pqc-migration-roadmap | 五阶段路线图、参数选择 |
| 65 | ArcQubit PQC Migration Roadmap | https://www.arcqubit.ai/blog/pqc-migration-roadmap | 五阶段、OMB/NCSC 对齐 |
| 66 | Skopx PQC Migration Plan | https://skopx.com/post-quantum/post-quantum-migration-plan | 三问排序、协议标准 |
| 67 | Encryption Consulting PQC Strategy | https://www.encryptionconsulting.com/pqc-migration-strategy/ | 层级迁移、PKI 场景 |
| 68 | NeuralTrust PQC Migration Guide | https://neuraltrust.ai/blog/post-quantum-cryptography-migration-guide | 90 天首波、认证签名分离 |
| 69 | PostQuantumField Migration Checklist | https://www.postquantumfield.com/blog/post-quantum-migration-checklist | 优先级矩阵、能力时间线 |
| 70 | Nomios PQC Transition Planning | https://www.nomios.com/news-blog/planning-transition-post-quantum-cryptography-pqc | 分阶段推出、CBOM |
| 71 | Red Hat Accelerated PQC Migration | https://access.redhat.com/kb/guidance-on-accelerated-post-quantum-migration | 四步行动、TLS 1.3 |
| 72 | IQCDL Protocol Migration Guide | https://iqcdl.org/guides/pqc-protocol-and-infrastructure-migration | 两波模型、PKI/HSM/签名 |
| 73 | nhimg.org PQC Migration Guide | https://nhimg.org/post-quantum-cryptography-migration-guide | 密钥交换先、签名按截止日 |
| 74 | TNO PQC Migration Handbook | https://publications.tno.nl/publication/34643386/fXcPVHsX/TNO-2024-pqc-en.pdf | 迁移规划建议 |