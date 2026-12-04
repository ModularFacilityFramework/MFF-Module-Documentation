---
title: Users
audience: staff
updated: 04/12/2026
---

Who can use the cluster, in which account, and with what limits. Only administrators and developers see this tab.

## Add a person {#users-add}
1. Under **MFF users with no Slurm user**, press **Add to Slurm**. Or press **Add user...**.
2. Choose the account and the number of GPUs.
3. Press **Add user**. The change is made at once.

## Change a person {#users-change}
- **Add to account**: put them in another account.
- **Default**: choose the account used when a job names none.
- **Limits**: set limits and QOS (quality of service) for them in one account. Saved at once.
- **Block** stops them sending new jobs. **Unblock** allows it again. Both show the change first for you to apply.

## Limits {#users-limits}
- **Group TRES** limits resources across all running jobs together, for example the number of GPUs. **Max TRES per job** limits one job.
- A TRES box holds the complete list: an entry you remove is cleared.
- An empty number box means no limit.
- The lowest of a person's own limit and their account's limit is the one that counts.

## If something goes wrong {#users-problems}
- A message stays in the form if a change is refused. Correct it and save again.
- "Could not read MFF users": the comparison with MFF users is unavailable for now.
