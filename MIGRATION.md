# withdrawals.json — schema 7 → 8 migration

**Nothing is wiped.** Any position with `units > 0` is left exactly as it is. Events are never rewritten, only appended.

## What changed in the file I'm handing you

| Field | Before | After | Why |
|---|---|---|---|
| `schema_version` | (none) | `8` | Marks the new popup schema |
| `year3Buffer.aiBasket.assets[SOXXon]` | `units 0`, `costBasisUsd 450` | `units 1.065272`, `costBasisUsd 453.00` | Verified fill; the slot was empty |
| `year3Buffer.aiBasket.assets[AIQon]` | `units 0`, `costBasisUsd 225` | `units 3.954703`, `costBasisUsd 226.96` | Verified fill; the slot was empty |
| NVDAon, TQQQon, ANTon, XAUT | your fills | **unchanged** | Already funded |
| `initialPrincipalUsd` (all) | 450 / 300 / 225 … | **unchanged** | Plan budget only; the cap uses `costBasisUsd` |
| `year3Buffer.popupControl` | `{snoozedUntil: 0, dismissedAtPct: {}}` | `{snoozedUntil: {}, dismissedUntilPct: {}, dismissedAt: {}}` | Snooze/dismiss are now per trigger id |
| `level1_rules.topupUsd` | `9000` | `6650` | Stale $9,000 removed; the top-up target is the locked $6,650 shield (the old page already clamped it to 6,650) |
| `aiBasket.assets[*].houseMoneyDone` | (none) | `false` | New once-only flag (Q1). `true` = single 2x executed: no single trigger on that asset ever again. The 2x sells only the original cash not yet back (Q18) |
| `aiBasket.assets[*].trim75Done` | (none) | `false` | New once-only flag (Q2). `true` = single +75% executed: it stays off until that asset's 2x |
| `aiBasket.basket50Done` / `basket100Done` | (none) | `false` / `false` | New once-only flags (Q4). +50% waits for basket 2x; basket 2x is final |
| `year3Buffer.gold.skimTargetPct` | `50` | **removed** | Dead field (Q5): gold is never auto-booked |
| `year3Buffer.tierScalingMode` | `"fixed_y3"` | **removed** | Dead config: Levels 2–5 are locked at 30 months (Q13) |
| `year3Buffer.liquidTargetMonths` | `24` | **removed** | Dead config, same reason |
| `_help` | old text | rewritten | Documents the new fields and events |

Result: 6/6 funded, **$3,015.11** invested, $0.00 pending. Cap = $64,482.00 + $3,000.00 + $3,015.11 = **$70,497.11** (shown as **$70.5k / $74k**).

## You don't have to upload the new file first

If the live repo still has the old file, the new `index.html` handles it like this:

- **Empty slots:** any asset with `units 0` is read with its verified default fill.
- **Real fills win:** the default is used only while `units` is 0, so a real fill in the JSON always replaces it.
- **No double counting:** if you later log the same fill as a `y3_buy`, it is skipped and listed in Vault → Year-3 position check.
- **Old popup keys:** v7 `dismissedAtPct` entries are converted on read:
  - `TQQQon` → `single:TQQQon:100`
  - `ASSET_X` → `single:X:75`
  - `AI_BASKET_50` / `AI_BASKET_100` → `basket:50` / `basket:100`
  - Each re-arms 10 points above the % it was dismissed at.
  - The old global numeric `snoozedUntil` is dropped.
- **Missing flags:** an asset with no `houseMoneyDone` / `trim75Done` is read as `false`. Old files keep working.
- **First sync to GitHub:** the merge does five things:
  - Writes the verified fills, but only into `units 0` slots.
  - Converts `popupControl` to the new shape.
  - Appends only event ids the remote file doesn't already have.
  - Writes `houseMoneyDone`, `trim75Done`, `basket50Done` and `basket100Done` from a replay of the file's flags plus every `y3_trigger_booked` (→ `true`) and `y3_trigger_reversed` (→ `false`) event, in time order. The latest one wins.
  - Deletes the three dead fields if they are still there. `aiBasket.skimTargetPct` (the basket +50% setting) is kept.

## New and extended event fields (all optional; old events still replay)

- **`y3_sell`:** now stores these fields:
  - `usd` (exact proceeds)
  - `cost_basis_sold_usd`
  - `realized_usd`
  - `trigger` (for example `single:ANTon:75` or `manual`)
  - `dest`, which is one of `usdt`, `gold` or `salary`

  Old sells without `usd` replay as `units × price_usd`.
- **`y3_buy`:** gains `source: "internal"`, used when profit is routed to gold. It doesn't count toward the cap and doesn't touch USDT.
- **`y3_trigger_booked` (new):** `{date, key, at}`. It's written only when a trigger is actually **executed** (Confirm), never by Snooze or Dismiss. Each key is once-only:
  - `single:X:75`: sets `trim75Done`. +75% stays off for that asset; only its 2x can fire.
  - `single:X:100`: sets `houseMoneyDone` (House Money). No single trigger on that asset again. Only a basket trigger or the salary waterfall can sell it.
  - `basket:50`: sets `basket50Done`. It waits for basket +100%.
  - `basket:100`: sets `basket100Done`. No basket trigger again.

  Undo works until the event is synced. After a sync, use **Vault → Re-arm / Reverse** (below). No hand edits are needed.
- **`y3_trigger_reversed` (new, Q23):** `{date, key, at, reason}`, with `reason` either `"vault"` or `"new_buy"`. It re-arms an executed trigger, and the next sync writes the flag back to `false` on every device. The sale itself stays in the ledger. Two things write it:
  - The **Re-arm / Reverse** button. It appears only in the Vault trigger table, only next to executed keys, and only after a confirmation sheet.
  - A top-up with "Reset triggers" set to Yes.
- **Dismiss until +10% (not executed):** only `popupControl` changes. That trigger re-alerts 10 points higher, and the next level (2x) still fires as normal.
- **Manual gold sale (XAUT card → Sell profit):** writes a `y3_sell` with `trigger: "manual"` and `dest: "usdt"` only. No booked event and no flag.
- **`y3_buy.reset_triggers` (new, Q21):** this is `true` when "Reset triggers for this asset?" was set to **Yes**. That question appears only when the asset is House Money or its +75% has already run, and it defaults to No.
  - **Yes:** the asset's single flags are reversed. Original cash in restarts at the open cost after the top-up, and earlier trims are cleared.
  - **No:** the flags stay and the top-up is added to original cash in.
- **2x amount (Q18):** `max(0, originalCashIn − cashBack)`, capped at the live value.
  - `originalCashIn` = fills + top-ups.
  - `cashBack` = net proceeds (after fees) from this asset's +75%, 2x and manual sales. Basket and salary sales don't count.
  - If nothing is left to recover, Confirm only marks the asset as House Money and sells $0.
  - No new stored field is needed: this is worked out by replaying your events.
- **`fill`:** `kind: "external"` counts toward the $74k cap; `kind: "internal"` does not.
- **`withdraw`:** may carry `from_y3_usd` and `from_outside_usd`. Only the USDT part lowers the shield.

## What stays only in your browser

- **`rwa_gh`:** your GitHub owner, repo and token. **Never** pushed or copied.
- **`rwa_y3_ov`:** local settings, plus dismiss/snooze records until they are synced.
- **`rwa_local_ev`:** events not yet synced. They are pruned automatically once they appear in the live JSON.
- **`lastKnownPrices`, `rwa_spike_log`:** price cache and spike-guard log.
