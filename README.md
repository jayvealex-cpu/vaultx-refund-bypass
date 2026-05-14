# VaultX — Refund Flag Bypass via `depositCurve`

**Severity:** Medium
**Pattern:** Asymmetric validation (Pattern 2 — missing validation helper)
**Status:** Educational PoC (sanitized — protocol name generalized as "VaultX")

A clean example of one of the most common DeFi vulnerability classes: a helper guard that is enforced on one code path but silently omitted on a parallel path doing the same thing.

## The bug

The vault has two entry functions: `depositStandard()` and `depositCurve()`. Both let a whitelisted user enter the vault with assets in exchange for shares.

`depositStandard()` enforces a `hasRefunded` guard:
```solidity
function depositStandard(uint256 amount) external {
    require(isWhitelisted[msg.sender], "not whitelisted");
    require(!hasRefunded[msg.sender],  "already refunded"); // GUARD
    ...
}
```

`depositCurve()` does not:
```solidity
function depositCurve(uint256 amount, uint256 poolId) external {
    require(isWhitelisted[msg.sender], "not whitelisted");
    // MISSING: require(!hasRefunded[msg.sender], "already refunded");
    ...
}
```

The `hasRefunded` flag is set in `requestRefund()` — a fee-free emergency-exit path. The flag's purpose is to permanently eject users who used the emergency exit, so they can't re-enter and dilute remaining depositors. Because `depositCurve` skips the check, an attacker can re-enter via the curve pool and effectively avoid the protocol's withdrawal fee on a full deposit/exit cycle.

## Attack path

1. Attacker is whitelisted.
2. `depositStandard(N)` — enter the vault normally.
3. `requestRefund()` — exit with 100% of deposited assets, no fee. Sets `hasRefunded[attacker] = true`.
4. `depositCurve(N, poolId)` — re-enter despite the `hasRefunded` flag. **This call must revert. It doesn't.**
5. `withdraw(shares)` — exit normally (pays 1% fee, but the fee was already saved on cycle 1).

Net effect: attacker bypasses the 1% withdrawal fee on one full cycle per address. At $1M protocol TVL across N attackers, the leaked fee revenue scales linearly with attacker count.

## Repro

```bash
forge install foundry-rs/forge-std
forge test -vvv --match-contract VaultXExploitTest
```

Expected output: all three tests pass and console logs show `BUG CONFIRMED: depositCurve allows re-entry after requestRefund`.

The PoC is fully self-contained — the test file includes a minimal `MockUSDC` and a minimal `VaultXMinimal` that reproduces the relevant logic. No mainnet fork required.

## Fix

One-line addition:

```diff
function depositCurve(uint256 amount, uint256 poolId) external {
    require(isWhitelisted[msg.sender], "not whitelisted");
+   require(!hasRefunded[msg.sender], "already refunded");
    ...
}
```

## How I found it

This is Pattern 2 in my catalog — **asymmetric state checks**. Whenever a protocol has two parallel code paths for similar operations, I build a validation table:

| Function | isWhitelisted | hasRefunded | other |
|----------|---------------|-------------|-------|
| depositStandard | ✓ | ✓ | ✓ |
| depositCurve | ✓ | **✗** | ✓ |

A missing cell on a parallel path is almost always a bug. The grep-and-table approach catches these mechanically — no inspiration required.

## Related techniques

- **Dual-path inconsistency hunting:** compare every function pair (`depositA` vs `depositB`, `redeemA` vs `redeemB`) for input validation, state updates, fee deductions, share calculations. Auditors who analyze functions in isolation miss these. The bug only shows up when you compare paths.
- **Missing validation helper grep:** `grep -rn "_verify\|_check\|_require\|_validate" *.sol` then verify every call site. Helpers exist for a reason — every site that doesn't call them is a candidate finding.

## License

MIT — sanitized educational example.
