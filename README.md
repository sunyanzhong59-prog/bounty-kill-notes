# How I Killed a $250K Bounty Target in Two Hours

**Read in: English · [简体中文](README.zh-CN.md)**

*Four gates I run before I ever pay a submission fee.*

I spent about four hours on a target with a $250,000 reward pool. I read its core modules line by line. Then I decided not to submit anything.

That was not a failure. It was the most profitable decision I made that month — it saved a $50 submission fee, roughly twenty hours of deep work, and something harder to replace: the confidence that gets quietly spent every time you file a report that was never going to pay.

Here is the method. Four gates plus one pre-check. All of it runs in two hours, and every gate has a reproducible criterion rather than a gut feeling.

---

## Pre-check: read the fine print, not the headline

Every bounty page opens with a large number. `$250,000`. `$1,000,000`. That number is marketing, not a decision input.

What actually determines whether you should start:

| Signal | Why it decides everything |
|---|---|
| **Which severities pay** | Critical/High only means a Medium finding earns exactly zero — and Medium is the realistic output for most researchers |
| **Submission fee / deposit** | $50 per report. Three wrong calls is $150 burned with nothing to show |
| **KYC required** | No pseudonyms, no proxies. You are staking identity, not just time |
| **Reports already filed** | 87 reports in 16 days and 101 reports in 6 months are different universes |

Two targets on the same platform, as a concrete contrast:

- **3F Grunt** — $250,000 pool, $50 fee, **all five severities paid** (even Low and Informational), 101 cumulative reports across six months.
- **Exactly** — $25,000 pool, $50 fee, **Critical/High only**, Critical capped at 10% of economic loss, mandatory KYC, 87 reports in its first 16 days.

The second looks "fresher." Its submission density per unit time is **9.8x** the first, and it only recognises severe findings.

**Pre-check rule: if a program pays Critical/High only and your goal is "first payout this month," walk away.** That is not a skill problem. It is a probability-structure problem.

---

## Gate 1: is the money actually there

`max bounty` is a number on a page. `vaultBalance` is a number in an API response or a contract slot. These differ by two orders of magnitude more often than you would expect.

Two I have hit personally:

- One program advertised **$150**. Not $150K — one hundred fifty dollars. It had never funded the vault; the listing was a placeholder.
- Another advertised "up to $500K" with roughly **$40,000** actually in the vault. Find a Critical there and you get a pro-rata slice, not the headline.

**Do this:** stop reading page copy. Read the structured fields. Immunefi's program detail endpoint, Cantina's `bounties` API, HackenProof's program JSON — all expose pool and balance fields directly. Three minutes of work that eliminates every downstream hour.

---

## Gate 2: compute the audit window in days, not in "time since launch"

This is the one genuine technical upgrade I have made in months, and it is where most hunters get it wrong.

The common assumption: *the project launched nine months ago and the repo hasn't moved, so there is no new code to attack.*

Wrong. **The unaudited window is the code added after the last audit report's signature date — not after the program's launch date.** And it needs another cut: a repo can carry several branches and several reports. What you want is the diff between *the commit the audit covered* and *the commit currently deployed*.

3F Grunt, disassembled:

```
Audits:  ChainSecurity 2026-04 (core + funds, two reports)
         Cantina        2026-05
         Cantina FeeReview 2026-05-27        ← signature date
Commit line: 89cbfa0 (2026-05-29, audit reports merged) → v1.2.1
         src delta: exactly 2 files
           IMorphoAllocator.sol        (46 lines, interface)
           SyncAllocatorDeposit.s.sol  (72 lines, script)
         Neither is attackable business logic.

Actual delta: 88ac439 (2026-05-28)
         feat: levered-slice performance fee (#190)
         PositionManagerBase.sol  117 lines changed
         LibStorage.sol            36 lines changed
         LibView.sol               37 lines changed
         new storage slot: lastDebt
```

**The audit is signed 05-27. The fee module lands 05-28. One day apart.**

That is an unaudited window — not a vague suspicion, a gap you can pin to a `git log` entry and a PDF signature date.

One counter-intuitive corollary: **more audits does not mean safer.** Audit density has to be normalised against *custom code share*. A protocol forked from Compound can carry five audits that all cover code someone else wrote three years ago; the 800 lines that are actually theirs may never have been read carefully. The test is `git diff <audited-tag> <current-tag> -- src/`, and then only look at what they wrote themselves.

---

## Gate 3: find out who stands in the attacker's seat

This is the hardest section and the clearest separator between "read the code" and "ran the scan".

Most audit thinking starts from *where is the bug*. I invert it: **enumerate everyone who can change state without permission, then look for bugs only inside what they can reach.**

The reason is practical. Nearly every bounty rulebook contains a line about trusted roles and admin actions being out of scope. Which means: **even a mathematically airtight finding pays zero if only the owner, curator, or facilitator can trigger it.** Mapping the attack surface first eliminates about 80% of wasted depth.

The scan is one regex: state-changing functions marked `external` or `public` whose modifier list contains no `only*`, no `initializer`, no `view`/`pure`.

On 3F Grunt (12,267 lines under `src`):

```
61 `only*` modifiers across the repo
39 `onlyRoles(...)` guards
        ↓
Permissionless state-changing entry points: 8
```

Eight. All resolved:

| Entry point | Location | Finding |
|---|---|---|
| `Facility.deposit / withdraw / claim` | `facility/base/FacilityLP.sol:37/56/71` | Pro-rata math verified correct |
| `WrappedAsset.mint / burn` | `funds/WrappedAsset.sol:110/123` | 1:1 wrapper, accepts only its own underlying |
| `preLiquidate` | `borrow/MorphoBorrowPosition.sol:292` | Seizable amount hard-capped by Morpho's `withdrawCollateral` |
| `onMorphoRepay` | same file `:410` | Hard check on `msg.sender == MORPHO` |
| `MorphoFlashLoanRequest.repay` | `request/MorphoFlashLoanRequest.sol:293` | Uncapped, but it can only donate funds in |
| `Request.mint` | `request/Request.sol:378` | Requires prior `authorizeMinting` |
| PT/YT `withdraw/redeem/burnAll` | `request/abstract/vault/` | Redemption math verified; both extreme orderings sum correctly |
| `Factory.create*` | — | Only instantiates; touches no existing state |

Meanwhile every accounting path — `create / cancel / commit / unlock / recover / depositManager / withdrawManager / burnManager` — sits behind `FACILITATOR_ROLE`.

That single result rewrote my search direction: **fee, snapshot and accounting bugs were the wrong place to look from the start.** Not because they don't exist, but because they don't pay.

### I did find a real bug, then threw it away

Not every gate closes this cleanly. Inside the Facility module I found a genuine accounting hole.

Facility is **one contract shared by every intent**, and `_commitSnapshots` books value by diffing `balanceOf(address(this))`. Meanwhile `burnManager(id, shares, ...)` **does not check `shares <= intent.amounts[positionManager]`**.

Consequence: if two intents share a PositionManager, a caller can burn shares that belong to the other intent and book the recovered collateral entirely to their own.

It holds up in code. But `burnManager` is `FACILITATOR_ROLE`.

The rulebook states that the facilitator is a semi-trusted operational role, and that losses or bad operational choices caused by it are known issues. **So the finding is worth zero** — at best an appendix note in someone else's report.

I logged it, marked it "not submittable," and moved on. That is the hardest step in the whole method, because you have already paid for it in hours, and the instinct is to convert sunk cost into something that looks like progress.

---

## Gate 4: NatSpec is the vendor's disclaimer, not documentation

The cheapest gate, and the most frequently skipped.

I worked through the fee module's math line by line and surfaced four suspicious behaviours. Then I read the comments. The author had written up all four:

| Suspicion | NatSpec, verbatim |
|---|---|
| Management fee charged on aggregate collateral, not NAV (leverage inflates the base) | `"materially larger than the NAV"` |
| `lastDebt == 0` sentinel skips an entire performance-fee round | `"gains realised across good → bad-debt → recovery are not performance-fee charged"` |
| Inclusion cliff at 100% LTV (one wei removes an entire module; bad debt is never socialised) | `"worth noting"` |
| Total fee ≥ NAV zeroes the whole fee | Mathematically `basis ≤ NAV` always holds; at 5x leverage it takes five years to reach |

The first two, submitted as-is, get one line back: *documented design*. Plus a $50 hole. The third, the same. The fourth is unreachable and therefore not an attack path.

**Criterion: before you dig, grep the NatSpec for `note`, `known`, `caveat`, `design`, `intentionally`, `materially`, `worth`.** Boundaries the author documents proactively are boundaries where the bounty is already closed.

This is not the claim that documented behaviour is safe. Doc-versus-code mismatch is a high-value finding class of its own — but that is "comment says A, code does B." What you are looking for here is "comment says A, code does A," otherwise known as design.

---

## Changing fronts: ExaPlugin

Same day, different target. Exactly's ExaPlugin is 2026-era code — ERC-6900 modular accounts — and its CHANGELOG shows one release shipping eight patches in a row, all of the shape *"allow borrowing / repaying / rolling debt across arbitrary markets."* Loosening a restriction is where missing validation hides.

I found something that looked exactly like a bug.

The EIP-712 domain in `IssuerChecker.check()` carries three fields:

```solidity
Collection(address account, uint256 amount, uint40 timestamp)
Refund(address account, uint256 amount, uint40 timestamp)
```

The full function signature is:

```solidity
function collectCollateral(
    uint256 amount,
    IMarket collateral,      // not signed
    uint256 maxAmountIn,     // not signed
    uint256 timestamp,
    bytes calldata route,    // not signed
    bytes calldata signature
)
```

**The backend signs "you may charge 100 USDC." On-chain, that same signature authorises "withdraw any quantity from any collateral market, routed any way you like."**

Textbook unsigned-parameter finding. So I traced it three steps further:

1. `pluginManifest()` declares 13 execution functions, and `preUserOpValidationHooks` sets **`PRE_HOOK_ALWAYS_DENY` on all 13**. A user cannot initiate any fund movement through a UserOp at all.
2. Permission moves to `runtimeValidationFunctions`, where `collectCollateral / collectCredit / collectDebit / collectInstallments / poke` validate as **`KEEPER`**. Keeper-only.
3. `script/ExaPlugin.s.sol:40` hardcodes `firstKeeper: acct("keeper")`, and `deploy.json` shows keeper, issuer and collector all as fixed backend addresses.

Then the step I now consider the most valuable one: **trace where the money actually lands.**

- `_withdrawFromSender(collateral, maxAmountIn, address(this))` — owner is always the modular account itself.
- Swap leftovers go through `EXA_USDC.deposit(unspent, msg.sender)` — back to the account.
- Shortfall in USDC goes to `collector` — a fixed backend address.

So max out every parameter and the money still ends up either in the user's own account or in the collector's pocket. **The attacker captures nothing.**

That is not a vulnerability. It is the product's normal operational path, run by a semi-trusted keeper.

Four adjacent areas checked clean: the `_checkCallHash` bit logic (`|1` comparison, low bit distinguishing "consume proposal" from "signature pass-through"), `receiveFlashLoan`'s double assert (`flashLoaning` is only ever set inside `_hash()`, same transaction), `Refunder` (onlyKeeper + onlyIssuer, signature bound to account and amount), and `swap` (nonReentrant, touches only caller balances).

**Compressed to one line: an unsigned parameter is suspicious; it becomes a vulnerability only when a path exists that delivers the money to the attacker.**

---

## What the method is actually worth

Three kills. Direct savings: $150 in submission fees, about twenty hours, and three rounds of psychological burn from reports that were never going to land.

But that is not the real return. **The real return is that I can now price a target in two hours.**

I know whether it deserves investment, instead of "let me read a bit and see" — and "a bit" is how bounty hunters most commonly lose money. Sunk cost pins you to a zero-EV target until the deposit is gone.

I also know the limits, and I am writing them down so I don't fool myself later:

- **This is a filter, not a detector.** It removes targets that clearly don't deserve you. It does nothing for the one that survives — that still needs days to two weeks of threat modelling, fork reproduction and adversarial simulation. The findings that pay live in composite economic logic, and no two-hour method replaces that work.
- **It produces false negatives.** Every target I killed might have hidden something I did not see. I keep full notes on each kill — what I abandoned and which surfaces I never opened — specifically so I can measure my own miss rate later.
- **It doesn't help with exhausted targets.** Report count is a public cost signal: 101 reports over 6 months means the pool has been worked seriously; 87 in 16 days means it is being hunted right now. And when a target looks unusually cold, it is usually because it has no Solidity assets rather than because nobody looked.

One more uncomfortable truth: **the public bounty funnel is being saturated by AI and full-time hunters.** Within 24 hours of a launch, global scanners and agents have already swept it. What remains for a two-hour human pass is the part that resists pattern matching — cross-contract, cross-protocol state, economic incentive modelling. That is precisely where these gates tell you to go.

The gates don't keep you out. They make sure that when you go in, it's worth the trip.

---

*All code referenced here is public (`3FLabs/grunt` v1.2.1, `exactly/exa`). Conclusions are independent research judgements, not assessments of either project's security.*

*Part 1 of a series.*

**Part 2:** [I wrote 15 PoCs for a 20-round-audited protocol, then submitted nothing](02-audit-saturation-15-pocs.md) — audit density, cross-module assumptions, and why "no finding" is a result.

*Written by **MirSun**, independent smart contract security researcher. Cantina KYC verified. Public audit reports, PoCs and bounty kill notes: [github.com/sunyanzhong59-prog](https://github.com/sunyanzhong59-prog).*
