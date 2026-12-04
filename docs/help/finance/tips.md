---
title: Finance tips
audience: all
updated: 04/12/2026
---

## common
- year: The financial year runs from 1 August to 31 July. Everything on the tabs below belongs to the year selected here.
- year.add: Adding a year is not built yet.
- year.freeze: A frozen year can be read but not changed. Only facility managers and administrators can freeze or unfreeze it.
- date: Day, month, year (dd/mm/yyyy). Type it or use the calendar.
- sort: Sort this column up or down. Click the active button again for the usual order.

## grants
- gpu.group: The research group that gets the GPUs.
- gpu.quantity: How many GPUs this line gives the group.
- gpu.start: First day of the allocation. This day counts.
- gpu.end: Last day of the allocation. This day counts. Leave empty for open-ended.
- gpu.total: GPUs in every line running today, from all years, compared with the number in the cluster.
- costing_year: The year whose services and rates the grant was costed with.
- length: Length of the grant in whole years, 1 to 20.
- rate_type: Direct covers salary and non-salary costs. FEC (full economic cost) also covers depreciation and estates.
- services: Quantity of each service for one year of the grant.
- active_period: First and last financial year of the grant, each named by the calendar year it starts in.

## costing_model
- quantity: How much of the unit the facility offers in the year. Every rate is a cost divided by this. Whole number.
- unit: What one unit is, for example hours or plates.
- vat: Whether quote lines for this service carry VAT to start with.
- category: Non-salary items in the category Consumables are the ones counted as consumables.
- allocation: Share of this cost for each service, in percent. 100 at most; for a room exactly 100.
- life_years: Years over which the purchase cost is spread.
- direct_rate: Salary plus non-salary cost, divided by the yearly quantity.
- fec_rate: Salary, non-salary, depreciation and estates, divided by the yearly quantity.

## quotes
- profile: The letterhead and bank details printed on the quote.
- pi: Choosing a PI fills in the client name and email.
- rate: FEC or Direct. Changing it takes the year's price for that rate.
- unit_price: Filled in from the year's rates. You can change it.
- vat_rate: VAT percentage, applied only to the lines with VAT ticked.
- status: Only a draft can be edited or deleted. A quote cannot return to draft.

## spending
- rules.order: Rules run from the lowest number up. When several match, the later one wins.
- rules.field: Which part of the transaction the rule looks at.
- requisitions.vendor_count: Number of vendors on the requisition.
- requisitions.exclude: An excluded requisition does not count and cannot be picked when reconciling.
- transactions.item: The non-salary costing item this spend belongs to.
- transactions.service: MX or EM.
- transactions.value: A positive value is money spent; a negative value is money back.
- reconcile.score: Higher means the requisition's amount and date fit the PO better. Check it yourself.

## usage
- tips_per_plate: How many tips make one plate. 104 unless changed.
- login: The user name the robot's usage data carries.
- tips: Number of tips used, as a whole number.
- plates: Tips divided by tips per plate.
- rate: Excluding salaries, Direct cost (salaries included) or UKRI PhD (no charge).
- unit_price: Cost of one plate at the chosen rate, from this year's Costing Model service MX.
- pct_of_group: This row's share of the group's plates.
- ipr: Downloads the group's purchasing requisition as a Word file, dated today.

## recovery
- quantity: How much of the service this PhD project used this year.
- pct: Quantity used by PhD projects compared with the yearly quantity. It can be above 100.
