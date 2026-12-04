---
title: Allocations
audience: staff
updated: 04/12/2026
---

Sets each group's GPU quota from the allocations recorded in Finance. Only administrators and developers see this tab.

## How the quota is worked out {#allocations-quota}
A group's account gets as many GPUs as the total of its allocation lines active today. The first and last day of a line both count.

## What to do {#allocations-sync}
1. Check that each group has the right account. Choose another one, or **Ignore this group**, in its list.
2. Press **Preview** to see what would change. Nothing is changed.
3. Press **Sync now** to make the changes. They are made at once.
4. For a daily sync, tick the box, choose the hour and press **Save**.

Press **+** beside a group to see its lines.

## If something goes wrong {#allocations-problems}
- **No Slurm account** or **Account missing in Slurm**: choose an account for the group.
- **Bad allocation data** or **dates assumed**: correct the lines in Finance.
- "Could not read the allocations": nothing is changed while this lasts.
