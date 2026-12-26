# Product brief · One bottle, one packing receipt

**Proposed pilot** · Fictional order A17 · One bottle per order

An operator taps Pack. The spinner disappears without a confirmation. If the operator taps again, the system must resolve the uncertainty without consuming another set of supplies.

## Discovery before scope

Observe a packing shift. Ask operators what they check after a timeout, how they distinguish a repeat order from a retry and when they physically remove supplies. Compare receipt timestamps with adjustments. If most discrepancies occur during physical picking, prioritize a pick verification step instead.

## What ships first

Keep a request key across retries. Show the existing receipt after a successful replay. If another station already packed the order, show the recorded outcome and prevent a second deduction. A genuine reorder starts a new order. Exclude split shipments, returns and offline writes from the pilot.

| Acceptance scenario | Expected result |
|---|---|
| A17 approved at R3, working sample revised to R4 | A17 retains R3 |
| Response lost after A17 commits with K1 | Replaying K1 returns the original receipt with no new debit |
| Another device submits A17 with K2 | Conflict, no second receipt |
| B20 requires an available atomizer and an unavailable cap | Neither item is deducted and no receipt survives |
| Both stations compete for one cap | One succeeds, the other sees a shortage |

## Decide whether to expand

Measure a baseline over two weeks of observed packing. Run a staff-only trial with simulated timeouts before enabling a single station. These are proposed gates, not reported results.

- **Integrity** — Count orders with duplicate receipts or mismatched stock movements per 100 packed orders. Stop on any confirmed mismatch. Reconcile against the physical shelf before restarting.
- **Recovery** — Divide retries returning the original receipt by all valid post-commit retries. Require every scripted retry to pass. Report raw counts alongside rates and mark zero attempts as untested.
- **Time cost** — Compare median time from first tap to visible receipt against baseline. Investigate any increase over 10% before expansion.

If the pilot fails, pause new packing writes, preserve the ledger and reconcile outstanding orders manually. Never replay an uncertain order under a fresh key.

[Contract](https://github.com/adiva-ctrl/abena-architecture/blob/main/api.md) · [Independent reconciliation](https://github.com/adiva-ctrl/qa-engineering-lab)
