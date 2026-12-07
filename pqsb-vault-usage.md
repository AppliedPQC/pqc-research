# PQSB vault 使用规则：助记词、地址与支出

> [PQSB](https://github.com/EspressoSystems/PQSB)（Practical Quantum Safe Bitcoin，Espresso Systems）用比特币现有脚本实现抗量子的一次性签名锁。
> 本文整理用户使用 vault 时的三条规则。
>
> 核对日期：2026 年 12 月 7 日。依据：
> - 仓库 `main` 的提交 [`d021ad9`](https://github.com/EspressoSystems/PQSB/commit/d021ad9)（2026-12-06），含已合并的 [#22](https://github.com/EspressoSystems/PQSB/pull/22)；
> - 未合并的 [#26](https://github.com/EspressoSystems/PQSB/pull/26) 和 [#27](https://github.com/EspressoSystems/PQSB/pull/27)。
>
> 仓库自称实验性软件，未经审计，秘密以明文存放，不应用于大额资金。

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
