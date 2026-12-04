---
title: Finance, tab by tab
audience: all
updated: 04/12/2026
---

One section for each tab inside Finance. Choose the financial year first (see [Finance](finance/overview#years)).

## Grants {#grants}

GPU allocations, a list of PhD students who use EM IT, and the tracking of grants.

### GPU allocations {#grants-gpu}
One line says that a group has a number of GPUs from a start date to an end date. Both days count. No end date means open-ended. A group can have several lines. The lines running today decide how many GPUs the group gets on the cluster.

To add one (managers only):
1. Click **+ Add GPU allocation**.
2. Choose the **Group** and, if you wish, the **PI**.
3. Give the number of GPUs and the **Start date**. Leave **End date** empty for open-ended.
4. Click **Save**.

The line belongs to the year that was selected when you added it.

- **⚠ set dates** marks an old line that never had dates. It is read as the whole financial year until someone edits it.
- **Total allocated today** adds every line running today, from all years, and compares it with the number of GPUs in the cluster. It shows how many are free, or that the cluster is **oversubscribed**.
- **cluster size unknown** means the number of GPUs could not be read from the cluster's job system. The total allocated is still right.

### PhD student allocations (EM IT) {#grants-phd}
You cannot edit this list. It shows the PhD students who have a quantity of the service called **EM IT** on the [Recovery](finance/finance#recovery) tab this year.

### Grant tracking {#grants-tracking}
A grant moves through three lists: **Costed**, **Active** and **Archived**.

1. Click **+ Add grant**.
2. Fill in at least the **Funder**, the **Costing year**, the **Length** (1 to 20 years) and the **Rate type** (Direct or FEC).
3. Give the quantity of each service costed, per year of the grant.
4. Click **Save**. The grant appears under **Costed**.
5. Click **Activate** when it starts, or **Archive** when it is over or not wanted. **Restore** brings an archived grant back to Active.

**Active period** begins with the financial year after the costing year and lasts the length of the grant. It names the first and last of those years by the calendar year in which each starts.

The lists show grants costed in the selected year, or active in it. Tick **Show grants of every year** to see them all.

## Commercial {#commercial}

This tab is not built yet.

## Costing Model {#costing-model}

The year's services and costs. From them the rates are worked out; you do not type rates here.

### Before you start {#costing-before}
Add the services first. Costs are shared out between services.

### Services {#costing-services}
For each service give its name, the **quantity per year** the facility offers (a whole number), the **unit** (for example hours or plates) and the VAT status. Every rate is a cost divided by this quantity.

**Up** and **Down** change the saved order. They are off while a column sort is on.

A service cannot be deleted while PhD entries or grants use it, and a year must keep at least one service.

### Salary, Non-Salary and Depreciation {#costing-items}
Click **+ Add**, fill in the cost, then share it between the services in percent. The shares can add up to 100 % at most; the rest stays unallocated.

- **Non-Salary:** the category **Consumables** is the one the Recovery tab and the Spending summary treat as consumables.
- **Depreciation:** give the purchase cost, the life in years and the purchase date. The yearly figure is cost divided by life. It counts in a year if the equipment is within its life during any part of that year.

### Estates {#costing-estates}
1. Add a **space type** with its cost per m² per year.
2. Add a **room** with its surface and space type.
3. Share the room between services. For a room the shares must add up to exactly 100 %.

A space type cannot be deleted while a room uses it.

### Charge-out rate {#costing-charge}
- **Direct rate** = (salary + non-salary) divided by the quantity.
- **FEC rate** (full economic cost) = (salary + non-salary + depreciation + estates) divided by the quantity.

Totals are added before rounding, so a total can differ by a penny from the sum of the rounded rows.

## Quotes {#quotes}

### Before you start {#quotes-before}
- The selected year needs services in its Costing Model, or you can only write free-text lines.
- Add a **facility profile** (the letterhead) before printing.

### Write a quote {#quotes-write}
1. Click **+ New quote**.
2. Choose the **Facility profile** and the dates.
3. Choose a **PI** to fill in the client's name and email, or type the client's details.
4. Add lines. **+ Add a service line** takes the year's rate; choose **FEC** or **Direct**. **+ Free-text line** is for anything else. You can change the unit price.
5. Tick **VAT** on the lines that carry it and check the **VAT rate**.
6. Click **Save draft**. The quote gets its number, such as Q-2026-01.

A saved quote keeps its prices even if the Costing Model changes later.

### Status, printing and changes {#quotes-status}
A quote is **draft**, **sent**, **pending**, **paid** or **cancelled**. Only a draft can be edited or deleted. Once you move it out of draft it cannot go back. A quote with no lines cannot leave draft.

Changing the status only records it: nothing is sent to anyone.

Click **Print / PDF** to open the printable quote, then print it or choose "save as PDF" in the print window. It shows the status, so set the status before printing the copy you send. If nothing opens, allow pop-up windows for this site.

### Facility profiles {#quotes-profiles}
A profile is the letterhead and bank details printed on a quote. Profile name, facility name, address line 1, city and postcode are required. The profile marked **Default** is used when a quote names none. Quotes that used a deleted profile stay, without a letterhead.

## Spending {#spending}

Five sub-tabs: **Rules**, **Requisitions**, **Transactions**, **Reconcile** and **Summary**.

The usual order of work is:
1. Import requisitions (REQs).
2. Import the SAP transactions.
3. Classify them, by rules or by hand.
4. Reconcile each purchase order (PO) with its REQ.

Costing items on this tab are the **Non-Salary** items of the year's Costing Model.

### Requisitions {#spending-requisitions}
**Import PDF:** choose the requisition PDF and any attachments (up to 10 files, 30 MB each), then click **Import**. The REQ goes into the financial year of its date of request. If that REQ is already there you can **Replace existing** or **Only add the files**.

**Email inbox** lists requisitions waiting there. Choose what to do with each and click **Process**.

Click a REQ number to see its items and files, and to add notes. Items are read from the PDF automatically, so check them against it.

- **Exclude** stops a REQ counting. **Include** brings it back.
- **Split by vendor** makes one copy of the REQ for each vendor. The original is greyed and marked (split).
- A REQ linked to a PO cannot be excluded, split or deleted. Change or remove the link on **Reconcile** first.
- Opening a file needs a staff role.

### Transactions {#spending-transactions}
Click **Import SAP export (.xlsx)** and choose the file (25 MB at most). It must have a sheet whose name contains "transaction". Only rows posted in the selected year are taken, and rows already imported are skipped. The message afterwards says how many of each.

For each row choose the **Costing item** and the **Service** (MX or EM). The choice is saved at once. A negative value is a credit (money back). **Exclude** stops a row counting.

### Rules {#spending-rules}
A rule says: when a field (name, company, PO or cost element) matches a text, set the costing item, the service, or both.

1. Click **+ Add rule** and save it.
2. Click **Apply rules**. Importing does not apply them by itself.

Rules run in their **Order** number; if several match, the later one wins. Capital letters make no difference. Reconciled transactions are never changed.

### Reconcile {#spending-reconcile}
- **Open POs:** the button is off until every transaction of the PO has a costing item and a service. Click **Reconcile**, pick the requisition (or none), add a note and confirm. A number in square brackets before a requisition shows how well it matches, from its amount and date; check it yourself.
- **Transactions without a PO:** tick the ones that belong together, then click **Reconcile selected**.
- **Reconciled:** click a PO to see its transactions. **Change REQ** links a different requisition. **Undo** opens the transactions again.

One PO has one requisition. One requisition can serve several POs.

Ticks and choices that are not yet confirmed are lost if you leave this sub-tab.

### Summary {#spending-summary}
Totals for the year: reconciled and not yet reconciled amounts, unclassified transactions, requisitions, and EM and MX spend against the Costing Model's budgets. Excluded rows count nowhere. EM and MX spend count reconciled transactions only.

## Usage {#usage}

MX plates used by each person this year, grouped by research group, with their cost.

### Before you start {#usage-before}
The year's Costing Model needs a service called **MX**. Without it there are no prices.

### How the figures work {#usage-figures}
- You enter **tips**. Plates = tips divided by **Tips per plate** (104 unless changed).
- Each row has a **Rate**: **Excluding salaries** (the usual one), **Direct cost** (salaries included) or **UKRI PhD** (no charge; the plates still count).
- Total = plates multiplied by the cost per plate of that rate.
- A person's group is the group they have in MFF. It is not typed here.

### Add or change rows (managers) {#usage-rows}
1. Click **+ Add row**.
2. Choose the **User**, check the **Usage login** (the user name in the robot's data) and give the number of tips.
3. Click **Save**.

Each person's login has one row of their own in a year. **Edit** and **Delete** are on every row. To change **Tips per plate**, type the number and click **Save**.

**Upload raw data** is not available yet.

### Move tips to another group (managers) {#usage-move}
Use this when someone did plates for another group.
1. Click **Move** on the row.
2. Choose the group, the number of tips (or plates, or **All**) and the rate.
3. Click **Move**.

The moved part appears in the other group's table, marked "for" that group. To undo, **Move** it back to the person's own group. **Delete** on a moved row removes those tips altogether. Every move is listed under **Move history** at the bottom.

### Generate IPR {#usage-ipr}
**Generate IPR** in a group's title bar downloads the group's Internal Purchasing Requisition as a Word file, dated today, with one line for each row of the group's table and a total. **Date required**, **Account to be Charged** and **Cost Element** are left blank for you. Check the form before sending it. People with no group have no button.

## Recovery {#recovery}

UKRI PhD projects pay back part of the facility's cost through the services they use.

### Enter PhD use {#recovery-entries}
1. On **UKRI PhD entries**, click **+ Add PhD entry**. The year needs services first.
2. Choose the student and supervisors, give the title and funder.
3. Give the quantity of each service used.
4. Click **Save**.

### Read the results {#recovery-results}
- **Non-Salary recovery:** money recovered = quantity used x the service's non-salary cost for one unit.
- **Salary recovery:** the same with salary cost, per service and per staff member.
- Above 100 % means PhD projects used more of a service than the facility planned to offer that year.

## Reports & Stats {#reports}

Pie charts for the selected year. Click a slice to see what it is made of (Grants by funder has no further level).

- Spend by service, by cost category and by supplier: reconciled transactions only, with credits taken off. The supplier chart shows the top 15.
- Full cost (FEC) by service, from the Costing Model.
- PhD recovery by funder.
- Quotes by status, by value.
- Grants by funder, by number of grants costed in the year.
