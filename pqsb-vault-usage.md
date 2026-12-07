# PQSB 详解与 vault 使用规则

> [PQSB](https://github.com/EspressoSystems/PQSB)（Practical Quantum Safe Bitcoin，Espresso Systems）用比特币现有脚本实现抗量子的一次性签名锁。
> 本文先解释 PQSB 的设计，再整理用户使用 vault 时的三条规则。
>
> 核对日期：2026 年 12 月 7 日。依据：
> - 仓库 `main` 的提交 [`d021ad9`](https://github.com/EspressoSystems/PQSB/commit/d021ad9)（2026-12-06），含已合并的 [#22](https://github.com/EspressoSystems/PQSB/pull/22)；
> - 未合并的 [#26](https://github.com/EspressoSystems/PQSB/pull/26) 和 [#27](https://github.com/EspressoSystems/PQSB/pull/27)。
>
> 仓库自称实验性软件，未经审计，秘密以明文存放，不应用于大额资金。

## PQSB 详解

### 它要解决的问题

比特币的花费授权靠椭圆曲线签名（ECDSA、Schnorr），Shor 算法能破解。哈希式一次性签名不依赖离散对数，但 Script 无法直接验证它：脚本看不到它所授权的交易，没法对交易做哈希，再和公开的秘密比对。直接支持需要改协议（软分叉）。

PQSB 不改协议。它沿用 Binohash、QSB 和 PQB 的思路：在现有指令里，只有 ECDSA 验签（`CHECKSIG`）会读到交易摘要。可以让脚本"接受与否"取决于这个摘要和脚本里已认证数据之间的某种关系。这种关系很少成立，签名者只能像挖矿一样反复尝试，直到找到满足条件的交易。

论文把这类构造统一称为 **introspection signature**（[论文](https://github.com/EspressoSystems/PQSB/blob/d021ad9/Paper/introspection-pqsb.pdf)，[LaTeX 源](https://github.com/EspressoSystems/PQSB/blob/d021ad9/Paper/introspection-pqsb.tex)）：
- 签名者持有若干一次性密钥（哈希承诺），每个对应一个"槽"；
- 每个槽要找到一个能解开谜题的签名，谜题把签名和整笔交易绑在一起；
- 设单次尝试通过的概率为 p、槽数为 k，签名约需 k/p 次尝试，伪造约需 p^-k 次。

签名者的工作量是 k 个槽相加，伪造者是 k 个槽相乘，这就是两者之间的差距。论文中单轮签名的伪造上界定理已在 Lean 中机器验证。

### 距离谓词：PQSB 的核心

PQSB 的新谜题叫距离谓词。以 SegWit PQSB 为例（[`docs/p2wsh.md`](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/p2wsh.md)、[`docs/pins.md`](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/pins.md)）：

1. **密钥。** 生成 N 个秘密标量 s_j，每个有 2^200 以上的取值；再取一个固定的公开值 r（R = kG，k = (q+1)/2）。把 Σ_j = (r, s_j) 编码成 ECDSA 签名格式，脚本里只放承诺 C_j = HASH160(Σ_j)。
2. **摘要。** 脚本里有若干 `OP_CODESEPARATOR`，同一笔交易因此产生 h+1 个不同的签名摘要 D_0…D_h。第 i 个位置取相邻两个摘要，算出 d = (D_{i+1} − D_i)/k。
3. **通过条件。** 某个 s_j 通过第 i 个位置，当且仅当 t = d ± s_j 足够小，使 T = (r, t) 编码后恰好是规定长度（55–59 字节）。T 每短 1 字节，难度乘以 256，所以难度能以 256 倍为单位调节。
4. **脚本怎么检查。** Script 读不到 d，于是用 4 次 `CHECKSIG` 和 `OP_SIZE` 代替距离检查。签名者用自己的秘密构造两把公钥 A、B，四次检查分别是：Σ 对 A 验 D_i，T 对 B 验 D_i，Σ 对 B 验 D_{i+1}，T 对 A 验 D_{i+1}。四次都通过，就说明距离条件成立。ECDSA 在这里只用到它的代数关系，安全性不依赖离散对数难题。

签名者与伪造者不对称：签名者知道全部 s_j，可以把一个 d 和所有 s_j 一起比对，用排序查找，不需要椭圆曲线运算；伪造者只能用这次支出已经公开的那几个。

### 签名搜索

签名者不断改变交易的"随机数"：locktime 和输入的 sequence。这两个字段不影响金额和收款地址，但会改变所有摘要。
- locktime 取大于 5 亿的值，按 Unix 时间解释，是过去的时间，交易立即有效；sequence 设了第 31 位，不启用相对时间锁。
- 每试一次：重算摘要（SHA-256d），算出 d，在排好序的 ±s_j 窗口里查找。
- 所有位置都找到能通过的 opening、且每个 opening 只用一次，就找到了一个解。

找到后，见证数据公开所用的 Σ_j 和对应的 T，最后附一个普通 ECDSA 签名。搜索可以在 CPU、CUDA 或 Apple Metal 上运行（`solver/`）。

### 为什么签名要用 GPU

严格说不是必须，签名需要的是大量哈希运算，GPU 只是快得多。签一笔 PQSB 支出就是一次搜索，和挖矿很像。

**一次"尝试"是什么。** 签名者改变交易里两个不影响金额和地址的字段（locktime 和 sequence），用双 SHA-256 重算交易的签名摘要，再查结果在每个位置上是否足够接近某个秘密标量。几乎每次都失败。需要多少次尝试由安全级别决定：

| 锁 | 级别 | 期望尝试次数 | RTX 5090 | MacBook M3 GPU | 4 个 x86 核心 |
|---|---|---|---|---|---|
| SegWit | 80 | 2^31.8 ≈ 37 亿 | 不到 1 秒 | 73 秒 | 88 秒 |
| SegWit | 88 | 2^39.8 ≈ 9,600 亿 | 4 分钟 | 5.2 小时 | 6.3 小时 |
| SegWit | 95 | 2^45.8 | 4.2 小时 | 14 天 | 17 天 |
| Legacy | 124 | 2^28.7 | 不到 1 秒 | 24 秒 | 41 秒 |

**为什么适合 GPU。** 每次尝试相互独立，几乎不占内存，主要就是 SHA-256，和比特币挖矿的计算形态相同。RTX 5090 每秒约 40 亿次尝试，4 个 x86 核心约 4,200 万次，差约 100 倍。

**为什么工作量减不下来。** 安全性来自签名者和伪造者之间的差距。设单个位置通过的概率为 p、共有 k 个位置：
- 签名者能同时比对所有秘密，约需 k/p 次尝试；
- 伪造者只有一次支出公开的那几个秘密，约需 p^-k 次。

比特币的脚本限制卡住了 k：标准 P2WSH 支出最多 201 个操作、3,600 字节，只放得下 8–9 个位置。要达到 80 位以上，只能把 p 调小，而 p 小就意味着签名要试很多次。Legacy 用更少的工作量（2^28.7）达到 124 位，是因为它把检查拆成四个组件：伪造难度在组件之间相乘，签名者的工作只是相加；它还用了一个只有 legacy Script 才有的技巧，让"公开哪几项"本身改变摘要，多出搜索空间。

**什么时候真正需要 GPU：**
- SegWit 80 位（存放真实资金的建议下限），笔记本的 CPU 或 GPU 一两分钟就能签完；
- Legacy 124 位，CPU 不到一分钟；
- 只有 SegWit 的高级别（88–95 位）才需要 GPU，CPU 要几小时到几周。

签名慢不会降低安全性：搜索在广播之前完成，伪造者的时间从支出公开才开始算。表中都是期望时间，单次搜索可能比期望长好几倍。

### SegWit PQSB（带 pins）

- **形式：** 锁是 P2WSH 输出，地址是普通的 P2WSH 地址，任何钱包都能付款。支出是标准交易，任何节点都会转发。
- **pins：** 一次支出公开多个 openings，伪造者可以把它们换个顺序放到各位置上（9 个位置有 9! 种排法，约 18.5 位优势）。pin 让某些位置额外打开"往下数第 j 个承诺"的 SHA-256 值（tag），把 opening 钉在固定位置，消除大部分排列自由。
- **级别**（[README](https://github.com/EspressoSystems/PQSB/blob/d021ad9/README.md) 的表）：

  | 级别 | 位置 / 承诺 / pins | 签名者期望尝试 | RTX 5090 | MacBook M3 GPU |
  |---|---|---|---|---|
  | 64 | 9 / 79 / 4 | 2^15.8 | 不到 1 秒 | 不到 1 秒 |
  | 80 | 9 / 79 / 4 | 2^31.8 | 不到 1 秒 | 73 秒 |
  | 88 | 9 / 79 / 4 | 2^39.8 | 4 分钟 | 5.2 小时 |
  | 95 | 8 / 88 / 6 | 2^45.8 | 4.2 小时 | 14 天 |

- **大小：** 脚本约 2 kB；一次支出约 1,060 vB（8 个位置时约 1,076 vB）。
- **主网记录：** 80 位的支出在区块 978,456，88 位在 978,542，91 位在 978,653（RTX 5090 搜索约 30 分钟）。
- **建议：** 存放真实资金至少用 80 位。

### Legacy PQSB（四个组件）

见 [`docs/legacy.md`](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/legacy.md)。

- **形式：** 锁是约 10 kB 的裸脚本输出（9,987–10,000 字节，198–199 个操作），没有地址可以表示它。钱包先付到一个普通的 P2WPKH 中转地址，再由工具签一笔注资交易转进锁。注资和支出都是非标准交易，节点不会转发，要直接交给接受非标准交易的矿工。
- **结构：** 四个组件，每个有一个位置和自己的一组秘密标量，各自做与 SegWit 相同的四次检查。
  - 组件 0 是"随机数组件"：签名者改变 locktime 和 sequence，直到某个标量通过。
  - 组件 1–3 是"子集组件"：每个从一份共用的列表（206 个辅助秘密）中挑 t 个（通常 4 个）打开。每个列表项前放一个 9 字节的哑签名；`OP_CHECKMULTISIG` 会把检查过的签名从它要哈希的脚本里删掉（`FindAndDelete`），所以选哪几项就决定了该组件的摘要。这样能在同一个随机数下搜索 C(206, 4) ≈ 2^26 种子集，不干扰已经解开的组件。
  - 三个组件对同一列表的打开深度不同：x_e、SHA256(x_e)、SHA256(SHA256(x_e))。后面的组件只能往前推哈希，前面的组件要用后面的值就得求 SHA-256 的原像。
- **为什么是四个：** 伪造难度在四个组件之间相乘，签名者的工作相加。四个约 2^-31 的因子合起来到 124 位，每个组件只需约 2^26 次尝试。
- **级别：** 92 到 140 位共七档。124 位期望 2^28.7 次尝试，RTX 5090 上 30 次平均 0.76 秒（求解器内），M3 GPU 约 24 秒；132 位约 2^35.2 次。
- **费用：** 以 124 位、2 sat/vB 计，注资交易约 20,154 sats，支出约 3,500 sats（[`docs/pqsb-app.md`](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/pqsb-app.md)）。
- **主网记录：** 124 位的支出在区块 978,560。

### 安全性

依据论文的 "Interpreting the security level" 一节和 [`docs/security.md`](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/security.md)。

- **未花之前约 150 位。** 没花之前没有任何 opening 公开，伪造者要自己求 160 位哈希的原像，两种构造都是如此，与级别无关。
- **花费途中就是"级别"。** 从支出广播到确认（平均约 10 分钟），伪造者要找到伪造并让它先被确认。
  - SegWit 的 P2WSH 输出只公开脚本的哈希，伪造者无法提前计算。
  - Legacy 的脚本从注资起就公开，可以提前算，但结果要和支出时才公开的标量比对，期望要存约 2^124 个值。
- **用挖矿收益衡量伪造成本。** 伪造的每次尝试和挖矿一样是双 SHA-256，能伪造的算力也能拿去挖矿。按论文的估算：
  - 91 位的一次期望伪造约等于 10,600 个区块的收益，约 33,000 BTC；
  - 88 位约 1,060 个区块，约 3,300 BTC；
  - 124 位远超比特币的总发行量。

  论文因此建议单个地址不超过约 30,000 BTC，更大的金额分散到多个地址。这是量级估算，不是证明。
- **量子攻击。** Shor 算法对这里没用，最好的量子攻击是 Grover 搜索：花费途中 91 位约需 2^46 次评估，124 位约 2^62 次，未花之前约 2^75 次。这些评估要在一台相干的机器上串行执行，分到 S 台机器上只能快 √S 倍，而且要在支出确认前完成。论文认为 124 位的 Legacy 相当于 NIST 第 1 类安全级别。仓库的 `security.md` 则明说，表中的数字是经典的，没有覆盖 Grover。
- **ECDSA 作为第二道防线。** 每笔支出还带一个普通 ECDSA 签名，私钥是这把锁专用的，所以哈希构造和 ECDSA 只要有一个不被伪造就安全。
  - SegWit 的 ECDSA 公钥藏在脚本哈希后面，直到支出才公开。
  - Legacy 的公钥从注资起就公开，对量子攻击者没有额外保护。
- **前提假设：** 交易摘要表现得像随机预言机；HASH160 不可求逆、找不到第二原像；脚本按 Bitcoin Core 的规则执行；每把锁只花一次；每把锁的秘密都是全新的。

### 局限

- 实验性软件，未经审计，秘密以明文存放，不宜存放大额资金。
- 机器验证只覆盖论文的数学部分，脚本本身没有机器验证的证明；Legacy 的列表选择没有 clamp，"每次被接受的支出都选中了公开项"是论证和测试，不是证明。
- 一把锁只能花一次、整笔花完、没有找零；支出后付款方无法 RBF 提价。
- 高级别需要 GPU：SegWit 88 位在 M3 上要 5 小时以上。
- Legacy 依赖矿工直接收录非标准交易。

## 三条规则

- **一套助记词 → 多个 vault**：当前 PQSB 实现不支持助记词。每个 vault 的秘密由系统随机源单独生成，明文存放在该 vault 的文件夹中，只能逐个备份文件夹。若将来改为由助记词派生，至少要做到：
  - 按 vault 序号做域分离，序号只增不复用；
  - 只用哈希派生，不经过椭圆曲线：不用 BIP-32 非硬化路径，不导出 xpub；
  - 使用 24 词助记词；
  - 另行记录每个 vault 的模式、网络和安全级别。
- **一个 vault → 一个 SegWit PQSB 地址，只收一笔付款**：地址是该 vault 锁脚本的 P2WSH 地址。
  - 同一笔交易中有多个输出付到同一 vault 时，只能花其中一个，其余永久锁定。
  - vault 支出后，再付到该地址的款项仍会被比特币网络确认，但 PQSB 不支持再花，同样视为永久锁定。
  - 这笔付款确认之前，付款方可以用 RBF 把它改付到新 vault 的地址；确认之后无法补救。
  - Legacy PQSB 没有地址，只有一个普通的 P2WPKH 中转地址。
- **一个 vault 只支出一次，且整笔支出**：支出交易只有一个输出，没有找零。vault 的全部金额扣除手续费后，转到一个地址。
  - 需要继续抗量子保护的余额，应先整笔转入新 vault，再从新 vault 支付。每次转移都要单独做一次签名搜索，并单独付手续费。
  - 支出交易卡住时，付款方不能用 RBF 提高手续费，因为改动交易需要重新搜索，还会多暴露秘密。只能由收款方用 CPFP 加速。

## 依据

以下链接均固定到提交 `d021ad9`。

**第 1 条**

| 内容 | 位置 |
|---|---|
| 秘密从系统随机源生成 | SegWit：[`qsb2/p2wsh.py` L47](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/qsb2/p2wsh.py#L47)（带 pins 的锁在 [`qsb2/p2wsh_pins.py` L138](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/qsb2/p2wsh_pins.py#L138) 调用它）；Legacy：[`qsb2/legacy_four.py` L107](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/qsb2/legacy_four.py#L107) |
| 每个锁必须用全新的秘密 | [`docs/security.md` L40](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/security.md#L40)："Fresh secrets" |
| 按文件夹备份 | [`docs/pqsb-app.md` L68](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/pqsb-app.md#L68)、[L230](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/pqsb-app.md#L230) |
| 秘密明文存放 | [README L118](https://github.com/EspressoSystems/PQSB/blob/d021ad9/README.md#L118) |

助记词派生的四项要求是本文的建议，不出自 PQSB 文档。

**第 2 条**

| 内容 | 位置 |
|---|---|
| SegWit 地址是 P2WSH 地址 | [`docs/pqsb-app.md` L35](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/pqsb-app.md#L35) |
| 每笔付款用一个新 vault | [`docs/pqsb-app.md` L53](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/pqsb-app.md#L53) |
| 一笔交易多次付到同一 vault，其余输出永久锁定 | [`docs/pqsb-app.md` L124–L131](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/pqsb-app.md#L124-L131)（[#22](https://github.com/EspressoSystems/PQSB/pull/22)） |
| vault 支出后的重复付款，以及确认前用 RBF 改付 | [#26](https://github.com/EspressoSystems/PQSB/pull/26)（未合并） |
| Legacy 用 P2WPKH 中转地址 | [`docs/pqsb-app.md` L84–L92](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/pqsb-app.md#L84-L92) |

**第 3 条**

| 内容 | 位置 |
|---|---|
| 一个锁只花一次 | [`docs/security.md` L39](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/security.md#L39)："One use" |
| SegWit 支出只有一个输出 | [`qsb2/cli.py` L513](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/qsb2/cli.py#L513) |
| Legacy 支出只有一个输出 | [`docs/legacy.md` L212](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/legacy.md#L212)："the spend has one output" |
| 由收款方用 CPFP 加速 | [#27](https://github.com/EspressoSystems/PQSB/pull/27)（未合并） |

"付款方不能用 RBF"是本文的推论：支出的签名由搜索得到，绑定整笔交易的摘要，改动任何字段都要重新搜索，并公开更多秘密（见 [`docs/security.md` L39](https://github.com/EspressoSystems/PQSB/blob/d021ad9/pqai-btc-everything/implementation-app/docs/security.md#L39)）。
