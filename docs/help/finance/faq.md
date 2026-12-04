---
title: Finance questions
audience: all
updated: 04/12/2026
---

## Why can I not see a tab? {#missing-tab}
Access is given tab by tab. Ask an administrator.

## Why are the Add, Edit or Delete buttons missing? {#missing-buttons}
Either your role does not allow the change (see [who can do what](finance/overview#who)), or the selected year is frozen. A frozen year has a padlock.

## It says the financial year is frozen {#frozen}
Nothing in that year can be changed, including by a change made from another year that would touch it. Ask a facility manager or administrator if it needs to be unfrozen.

## How do I add a new financial year? {#new-year}
That is not built yet. The **+** button only says it is coming.

## I closed a form and lost what I typed {#lost-form}
**Cancel** and **x** throw the form away. Leaving the page or reloading keeps most forms. Chosen files, and ticks and choices on the Reconcile sub-tab and in the email inbox, are not kept when you leave them.

## Usage shows no prices {#no-mx}
The year's Costing Model has no service called **MX**. Add it, with its quantity and costs.

## Someone is in the wrong group on Usage {#wrong-group}
The group comes from the person's group in MFF; ask an administrator to correct it. If they did the work for another group, use **Move** instead.

## Someone has disappeared from a Usage table {#hidden-row}
All their tips were moved to other groups. Move them back and the row returns.

## Why can I not reconcile a PO? {#cannot-reconcile}
At least one of its transactions has no costing item or no service. Set them on the Transactions sub-tab, or with rules.

## The SAP import took fewer rows than the file has {#import-skipped}
Rows posted outside the selected year, rows already imported and rows that could not be read are skipped. The message after the import counts each.

## A requisition will not import {#req-import}
- "create that financial year first": the REQ is dated in a year that does not exist yet. Ask a facility manager.
- "Could not read a REQ number" or "date of request": check that you chose the requisition PDF itself, not an attachment.
- "REQ already imported": choose **Replace existing** or **Only add the files**.

## Why did my quote not change when the rates did? {#quote-prices}
A saved quote keeps its prices. While it is a draft you can edit a line's price, or switch its rate between FEC and Direct to take the current one.

## Why can I not edit a quote? {#quote-locked}
Only drafts can be edited or deleted. Write a new quote instead.

## Why can I not delete a service? {#service-delete}
PhD entries or grants use it, or it is the only service of the year.

## A total differs by a penny from the rows {#rounding}
Totals are added from the exact figures and rounded once.

## Can I import my own spreadsheet? {#import}
Only the SAP transaction export and requisition PDFs can be imported. Everything else is typed in.
