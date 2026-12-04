---
title: Tips
audience: all
updated: 04/12/2026
---

## common
- sort: Use the two arrow buttons on a column to sort it up or down.
- refresh: Fetches the latest figures. The page does not update by itself.
- group_tres (staff): Limit across all running jobs together, for example gres/gpu=4. The box is the complete list.
- max_tres (staff): Limit for one job.
- max_jobs (staff): Most jobs running at once. Empty means no limit.
- max_submit_jobs (staff): Most jobs submitted at once. Empty means no limit.
- group_jobs (staff): Most jobs running at once for everyone covered by this limit. Empty means no limit.
- qos (staff): Qualities of service that may be used.
- default_qos (staff): The quality of service used when a job names none.

## monitor
- idle: Nodes with nothing running on them.
- allocated: Nodes that are fully or partly in use.
- down: Nodes that cannot take new jobs.
- pending: Jobs waiting for resources or for their turn.
- state: Green is free, blue is in use, red has a problem.
- cpus: CPUs in use out of the total.
- gpus: GPUs in use out of the total.
- memory: Memory given to jobs out of the total, in MB.
- reason: Why a node is out of service, when known.

## partitions
- max_wall_time: The longest a job may run, in minutes.
- max_nodes: The most nodes one job may use.
- oversubscribe: Whether jobs may share the same CPUs.
- priority_tier: A higher tier is served first.

## stats
- occupancy: Average share of the partition's CPUs in use by its jobs.
- avg_running: Average number of jobs running in the period.
- avg_pending: Average number of jobs waiting in the period.

## users
- user_name (staff): The same name the person uses to log in.
- account (staff): The cluster account the person is added to.
- mff (staff): Whether the cluster user also has an MFF user, and its status.
- limits (staff): Each account the user is in, with any limits set there.
- admin_level (staff): The user's administration level on the cluster.
- gpu_quota (staff): GPUs the user's running jobs may use together.
- default_account (staff): Used when a job does not name an account.
- block (staff): Stops new job submissions.

## accounts
- account_name (staff): The name of the new account.
- parent (staff): The account this one sits under. Its limits apply too.
- description (staff): One word, without spaces.

## allocations
- account (staff): The cluster account that gets this group's quota. Automatic uses the account of the same name.
- status (staff): Whether the group has a usable account and readable allocation lines.
- today (staff): GPUs from the allocation lines active today.
- now (staff): The GPU limit the account has at the moment.
- next_change (staff): The next date on which the quota changes.
- auto_sync (staff): Updates quotas every day at the chosen hour, server time.

## runtime
- max_time (staff): For example INFINITE, 60, 12:00:00 or 7-00:00:00.
- drain_reason (staff): A short note on why the node is taken out of service.

## config
- result (staff): applied, rolled_back, rollback_failed or interrupted.
- apply_mode (staff): Automatic restarts only what the change needs.

## audit
- target (staff): The user, account, node or file that was changed.

## page-access
- page (staff): The tab whose visibility you are setting.

## job-profiles
- model (staff): The GPU model name, exactly as the cluster uses it.
- memory_gb (staff): Memory of one GPU, in GB.
- gpu_count (staff): The number of GPUs this profile is for.
- partition (staff): The partition such a job is sent to.
- cpus_per_task (staff): CPUs given to the job.
- mem (staff): Memory given to the job, for example 32G.
- gres (staff): The GPU request given to the job.
- time (staff): The longest the job may run.
