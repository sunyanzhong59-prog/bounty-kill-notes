# 两小时判死一个 25 万美元目标

**语言：[English](README.md) · 简体中文**

> 赏金猎人真正值钱的技能，不是找洞，是**在付钱之前砍掉目标**。

我在一个奖池 $250,000 的赏金项目上花了大约四小时，读完了它的核心模块，然后决定一分钱都不付。

这不是一次失败。这是这个月我做的最赚钱的一笔判断——它省下了 $50 提交费、约二十小时的深挖时间，以及最要紧的那样东西：**我对"自己能找到洞"这件事的信心，没有被一次注定被驳回的提交消耗掉。**

下面是我用的方法。四道闸门，外加一道前置检查。全部可以在两小时内跑完，全部有可复现的判据。

---

## 前置：先看门槛，别看奖池

几乎所有赏金页面的第一行都是那个巨大的数字：`$250,000`、`$1,000,000`。这是营销位，不是决策依据。

真正决定你要不要动手的是四行小字：

| 项目 | 为什么致命 |
|---|---|
| **收哪些严重度** | 只收 Critical / High 意味着 Medium 级发现一分不给；而 Medium 才是大多数人的现实产出 |
| **提交费 / 押金** | $50 一条，判错三次就是 $150，纯沉没 |
| **是否强制 KYC** | 无法用化名、无法用中间人，等于把身份押进去 |
| **已收多少条提交** | 16 天收 87 条，和 6 个月收 101 条，是两个完全不同的战场 |

举个对照。同一个平台上：

- **3F Grunt**：奖池 $250,000，提交费 $50，**五个严重度全收**（连 Low 和 Informational 都给钱），六个月累计 101 条提交。
- **Exactly**：奖池 $25,000，提交费 $50，**只收 Critical / High**，Critical 赔付封顶"经济损失的 10%"，强制 KYC，上线 16 天已经收了 87 条。

后者看着更"新"，但它的单位时间提交密度是前者的 **9.8 倍**，而且只认重伤。

**前置闸门的结论很简单：如果只收 Critical/High，而你的目标是"这个月拿到第一笔钱"，直接放弃。** 这不是能力问题，是概率结构问题。

---

## 闸门一：钱到底在不在

`max bounty` 是写在页面上的数字，`vaultBalance` 是写在链上/接口里的数字。这两个经常差两个数量级。

我踩过的坑：

- 某个目标页面标 $150 —— 不是 $150K，是 $150。它压根没往金库里充钱，只是挂了个程序占位。
- 另一个目标标"最高 $500K"，实际金库余额约 $40,000。你就算找到 Critical，也按金库比例分，拿不到标价。

**做法**：不要读页面文案，去读接口返回的原始字段。Immunefi 的程序详情接口、Cantina 的 `bounties` 接口、HackenProof 的 program JSON，里面都有余额/奖池的结构化字段。三分钟能查完，能省掉后面所有的白干。

---

## 闸门二：审计窗口要算到"天"，不是算到"上线多久"

这一条是我几个月里唯一真正的技术长进，也是大部分猎人做错的地方。

普遍的误解是：*项目上线九个月了，仓库最近没动，所以没有新代码可打。*

错。**零审计窗口的定义是"最后一份审计报告的落款日之后新增的代码"，不是"程序上线日之后"。** 而且还要再细分：仓库里可能有多个分支、多份报告，你要找的是**审计覆盖的那一版**和**当前部署的那一版**之间的差集。

以 3F Grunt 为例，把它拆开看：

```
审计：ChainSecurity 2026-04（核心 + funds 各一份）
      Cantina        2026-05
      Cantina FeeReview 2026-05-27   ← 落款日
提交线：89cbfa0（05-29，审计报告入库）→ v1.2.1
        之间 src 只增加 2 个文件：
          IMorphoAllocator.sol（46 行，接口）
          SyncAllocatorDeposit.s.sol（72 行，脚本）
        两者都不是可被攻击的业务逻辑。

真正的增量：88ac439（05-28）
        feat: levered-slice performance fee (#190)
        PositionManagerBase.sol 改 117 行
        LibStorage.sol 改 36 行
        LibView.sol 改 37 行
        新增存储槽 lastDebt
```

**审计报告落款 05-27，费率模块落地 05-28。差一天。**

这就是零审计窗口。它不是一个模糊的猜测，是可以精确到 `git log` 和 PDF 落款日的一条缝。

顺带说一句，这一步还有个反直觉的地方：**审计次数越多不等于越安全，要看审计密度换算到"自定义代码占比"上。** 一个 fork 自 Compound 的协议，哪怕做了五轮审计，那些审计覆盖的都是别人写了三年的代码；真正属于它自己的那 800 行，可能一轮都没被认真看过。判据是：`git diff <审计时的 tag> <当前 tag> -- src/`，只看自己写的那部分。

---

## 闸门三：谁站在攻击者的位置上

这是全文最硬的一段，也是最能区分"读过代码"和"跑过脚本"的地方。

大多数审计思路是从"哪里有 bug"出发。我的做法反过来：**先穷举"谁能在没有权限的情况下改变状态"，再在这些人能碰到的代码里找 bug。**

理由很现实：赏金规则里几乎都有一条 "trusted role / admin action is out of scope"。也就是说，**即使你找到一个数学上完全成立的洞，只要它只能由 owner、curator、facilitator 触发，它就值 0。** 先画攻击面，能省掉 80% 的无效深挖。

具体做法是一条正则：

```
function <name>(...) [external|public] 且修饰符里没有 only* / initializer / view / pure
```

在 3F Grunt（`src` 共 12,267 行）上跑完，结果是：

```
全仓 61 处 only* 修饰符
     39 处 onlyRoles(...)
     ↓
真·任意人可调的状态变更函数：8 个
```

八个。全部核完：

| 入口 | 位置 | 结论 |
|---|---|---|
| `Facility.deposit / withdraw / claim` | `facility/base/FacilityLP.sol:37/56/71` | 分账数学核过，正确 |
| `WrappedAsset.mint / burn` | `funds/WrappedAsset.sol:110/123` | 1:1 包装，只收自己的 underlying |
| `preLiquidate` | `borrow/MorphoBorrowPosition.sol:292` | 清算量被 Morpho 的 `withdrawCollateral` 硬卡，不能超额 |
| `onMorphoRepay` | 同上 `:410` | `msg.sender == MORPHO` 硬检查 |
| `MorphoFlashLoanRequest.repay` | `request/MorphoFlashLoanRequest.sol:293` | 无上限，但只能把钱捐进来 |
| `Request.mint` | `request/Request.sol:378` | 需 `authorizeMinting` 授权 |
| PT/YT `withdraw/redeem/burnAll` | `request/abstract/vault/` | 赎回公式核过，两个极端取序都等于总额 |
| 各 `Factory.create*` | — | 只造新实例，不碰别人的状态 |

而所有记账类逻辑——`create / cancel / commit / unlock / recover / depositManager / withdrawManager / burnManager`——**全部挂在 `FACILITATOR_ROLE` 上**。

这一步的结论直接改写了我的搜索方向：**费率、快照、记账这类洞，位置从一开始就错了。** 不是它们不存在，是它们不值钱。

### 我确实找到了一个洞，然后自己砍掉了它

不是所有闸门都能这么干脆地过关。在 Facility 里我发现了一处真实的记账缺口：

Facility 是**所有 intent 共用一个合约**的，`_commitSnapshots` 用 `balanceOf(address(this))` 的差分来记账。而 `burnManager(id, shares, ...)` **没有校验 `shares <= intent.amounts[positionManager]`**。

后果是：如果两个 intent 共用同一个 PositionManager，调用方可以烧掉池子里属于另一个 intent 的份额，并把拿回的抵押品整笔记到自己这个 intent 头上。

代码上是成立的。但 `burnManager` 是 `FACILITATOR_ROLE`。

赏金规则原文说 facilitator 是半信任运营角色，"只造成损失或坏的运营选择"属于 known。**所以这个发现值 0，最多作为修复建议附在报告里。**

我把这条写进了笔记，标红"不可投"。这是整个方法里最难执行的一步——因为你已经花了钱（时间），本能会想把它变成点什么。

---

## 闸门四：NatSpec 是对方的免责声明，不是文档

最后一道闸门最省时间，也最容易被忽略。

3F Grunt 的费率模块我逐行核过数学，找出四个可疑点。然后我打开注释，发现四个点作者全写出来了：

| 可疑点 | NatSpec 原文 |
|---|---|
| 管理费按 aggregate collateral 收，不按 NAV（杠杆越高基数越大） | `"materially larger than the NAV"` |
| `lastDebt == 0` 哨兵命中就跳过整轮业绩费 | `"gains realised across good → bad-debt → recovery are not performance-fee charged"` |
| 100% LTV 处的剔除悬崖（一 wei 之差整个 module 剔除，坏账不社会化） | `"worth noting"` |
| 费率合计 ≥ NAV 时费用全额归零 | 数学上 `basis ≤ NAV` 恒成立，5 倍杠杆下要五年才撞到 |

第一条和第二条如果交上去，对方一句 "documented design" 就打回，还白扔 $50；第三条同理；第四条在数学上不可达，构不成攻击路径。

**所以判据很明确：动手之前，先全文搜一遍 NatSpec 里的 `note`、`known`、`caveat`、`design`、`intentionally`、`materially`、`worth`。** 作者主动写出来的边界，基本等于他提前把赏金关掉了。

这不是说注释里写了的就一定是安全的——恰恰相反，注释写错、注释与代码不一致，本身就是一类高价值发现。但那是"注释说 A、代码做 B"的洞，不是"注释说 A、代码也做 A"的设计。

---

## 换一个战场：ExaPlugin

同一天下午我换了另一个目标。Exactly 的 ExaPlugin 是 2026 年的新代码，ERC-6900 模块化账户，CHANGELOG 里一个版本连打八个补丁，全是"允许跨任意市场借款/还款/滚债"这类**放松限制**的改动。放松限制最容易漏校验。

我找到一个很像洞的地方：

`IssuerChecker.check()` 的 EIP-712 签名域只有三个字段：

```solidity
Collection(address account, uint256 amount, uint40 timestamp)
Refund(address account, uint256 amount, uint40 timestamp)
```

而 `collectCollateral` 的完整签名是：

```solidity
function collectCollateral(
    uint256 amount,
    IMarket collateral,      // ← 不在签名里
    uint256 maxAmountIn,     // ← 不在签名里
    uint256 timestamp,
    bytes calldata route,    // ← 不在签名里
    bytes calldata signature
)
```

**后端签发的是"允许扣 100 USDC"，但链上这个签名同时放行了"从任意抵押市场提任意数量、按任意路径兑换"。**

看起来是标准的"签名未覆盖关键参数"。要坐实，我继续往下走了三步：

1. `pluginManifest()` 里 13 个 execution function，`preUserOpValidationHooks` **全部**是 `PRE_HOOK_ALWAYS_DENY` —— 用户**无法**通过 UserOp 自己发起任何资金动作。
2. 执行权限改由 `runtimeValidationFunctions` 分配，其中 `collectCollateral / collectCredit / collectDebit / collectInstallments / poke` 的校验是 **`KEEPER`**，只有 keeper 能调。
3. 部署脚本 `script/ExaPlugin.s.sol:40` 写死 `firstKeeper: acct("keeper")`，`deploy.json` 里 keeper、issuer、collector 三个都是硬编码的后端地址。

然后是最关键的一步，也是我后来认为最有价值的一步：**逐条走通"钱最终进谁的口袋"。**

- `collectCollateral` 里 `_withdrawFromSender(collateral, maxAmountIn, address(this))` 的 owner 恒为 modular account 本身；
- swap 多出来的 `unspent` 走 `EXA_USDC.deposit(unspent, msg.sender)`，也是回到 account；
- 少收的 USDC 去 `collector`（固定后端地址）。

所以即使把参数拉到最大：**钱要么回到用户账户，要么进 collector 的口袋。攻击者一分拿不到。**

这不是洞。这是产品的正常运维路径——只不过运维方是半信任的 keeper。

顺手核过、确认干净的四处：`_checkCallHash` 的位运算（`|1` 比对 + 最低位区分"消费提案"与"签名直通"）、`receiveFlashLoan` 的双 assert（`flashLoaning` 只在 `_hash()` 同交易内设置）、`Refunder`（onlyKeeper + onlyIssuer，签名绑 account 和金额）、`swap`（nonReentrant，只动自己的余额）。

**这一节的方法论可以压成一句话：参数没被签名覆盖，只是"可疑"；要成为"漏洞"，必须有一条把钱送到攻击者手里的路径。**

---

## 这套方法到底值多少

三次判死，直接省下：$150 提交费、约二十小时的深挖时间、以及三次"提交后被驳回"的心理消耗。

但真正的价值不在这里。**它让我能在两小时内给一个目标定价。**

我知道它值不值得投入，而不是"先读读看，读着读着就舍不得停了"。后者才是赏金猎人最常见的亏损方式——沉没成本把人钉在一个零 EV 的目标上，一直到押金花完。

我也清楚这套方法的局限，写在这里免得自欺：

- **它是筛子，不是探测器。** 它能砍掉明显不值得的目标，但砍不掉之后剩下的那个目标，仍然需要几天到两周的建模、fork 复现、对抗模拟。真正值钱的洞在复合经济逻辑里，那部分没有任何两小时方法能替代。
- **它会产生假阴性。** 我判死的每一个目标，都可能藏着一个我没看到的洞。所以我给每个判死目标都留了完整笔记，写清"我为什么放弃、放弃了哪些面"，方便日后复盘自己的误判率。
- **它不适用于"已经被人打烂"的目标。** 提交数是一种公开的成本信号：101 条提交 / 6 个月，说明这个池子被认真扫过；87 条 / 16 天，说明它正被围猎。冷门的往往是因为没有 Solidity 资产，而不是因为没人发现。

还有一句更不讨喜的实话：**公开赏金池这个入口，正在被 AI 和全职猎人挤满。** 新项目上线 24 小时内，全球的扫描器和 agent 已经跑过一遍。留给"两小时人工筛查"的空间，只剩下那些**跨合约、跨协议、需要建模经济激励**的部分——那正是这套闸门筛完之后，你真正要下去的地方。

闸门的作用不是让你不去，是让你只在值得去的地方下去。

---

*本文涉及的全部代码均来自公开仓库（`3FLabs/grunt` v1.2.1、`exactly/exa`），审计结论仅为个人研究判断，不构成对项目安全性的评价。*

*系列第 1 篇。*

*作者 **MirSun**，独立智能合约安全研究员。Cantina KYC 已通过。公开审计方法论数据集：[`sunyanzhong59-prog/smart-contract-audit-methodology`](https://huggingface.co/datasets/sunyanzhong59-prog/smart-contract-audit-methodology)（HuggingFace）。*

*X：[@SunYanzhong61056](https://x.com/SunYanzhong61056) · 欢迎就方法论本身来找我讨论。*
