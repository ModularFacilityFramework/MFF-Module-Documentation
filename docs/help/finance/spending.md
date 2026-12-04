---
title: Spending
audience: all
updated: 04/12/2026
---

## What it is for {#spending}

Five sub-tabs: **Rules**, **Requisitions**, **Transactions**, **Reconcile** and **Summary**.

The usual order of work is:
1. Import requisitions (REQs).
2. Import the SAP transactions.
3. Classify them, by rules or by hand.
4. Reconcile each purchase order (PO) with its REQ.

Costing items on this tab are the **Non-Salary** items of the year's Costing Model.

## Requisitions {#spending-requisitions}
**Import PDF:** choose the requisition PDF and any attachments (up to 10 files, 30 MB each), then click **Import**. The REQ goes into the financial year of its date of request. If that REQ is already there you can **Replace existing** or **Only add the files**.

**Email inbox** lists requisitions waiting there. Choose what to do with each and click **Process**.

Both buttons stay while you look at a frozen year, because each REQ goes into the year of its own date. A REQ dated in a frozen year is refused.

Click a REQ number to see its items and files, and to add notes. Items are read from the PDF automatically, so check them against it.

- **Exclude** stops a REQ counting. **Include** brings it back.
- **Split by vendor** makes one copy of the REQ for each vendor. The original is greyed and marked (split).
- A REQ linked to a PO cannot be excluded, split or deleted. Change or remove the link on **Reconcile** first.
- Opening a file needs a staff role (facility staff, facility manager or administrator). Others see the file names only.

## Transactions {#spending-transactions}
Click **Import SAP export (.xlsx)** and choose the file (25 MB at most). It must have a sheet whose name contains "transaction". Only rows posted in the selected year are taken, and rows already imported are skipped. The message afterwards says how many of each.

For each row choose the **Costing item** and the **Service** (MX or EM). The choice is saved at once. A negative value is a credit (money back). **Exclude** stops a row counting.

## Rules {#spending-rules}
A rule says: when a field (name, company, PO or cost element) matches a text, set the costing item, the service, or both.

1. Click **+ Add rule** and save it.
2. Click **Apply rules**. Importing does not apply them by itself.

Rules run in their **Order** number; if several match, the later one wins. Capital letters make no difference. Reconciled transactions are never changed.

## Reconcile {#spending-reconcile}
- **Open POs:** the button is off until every transaction of the PO has a costing item and a service. Click **Reconcile**, pick the requisition (or none), add a note and confirm. A number in square brackets before a requisition shows how well it matches, from its amount and date; check it yourself.
- **Transactions without a PO:** tick the ones that belong together, then click **Reconcile selected**.
- **Reconciled:** click a PO to see its transactions. **Change REQ** links a different requisition. **Undo** opens the transactions again.

One PO has one requisition. One requisition can serve several POs.

Ticks and choices that are not yet confirmed are lost if you leave this sub-tab.

## Summary {#spending-summary}
Totals for the year: reconciled and not yet reconciled amounts, unclassified transactions, requisitions, and EM and MX spend against the Costing Model's budgets. Excluded rows count nowhere. EM and MX spend count reconciled transactions only.
