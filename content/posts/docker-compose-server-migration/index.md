---
title: "Moving a Docker Compose App to a New Server Without Losing Its Data"
date: 2026-12-18T09:17:00+01:00
publishDate: 2026-12-18T09:17:00+01:00
tags: ["docker", "linux", "migration", "backup", "operations"]
description: "Plan a single-host Compose migration around persistent data, a rehearsal, a final write freeze, and a clear point where rollback changes meaning."
draft: false
---

Copying `compose.yaml` to a new server moves the deployment description. It does not move the database, uploaded files, secret material, or the traffic that reaches the old host.

For a small single-host application, a planned maintenance window is often easier to reason about than an improvised attempt at a live migration. The aim is to move a known state, validate it, and avoid two writable copies drifting apart.

{{< figure src="featured.svg" alt="Two servers are connected by a migration bridge. A write-freeze gate separates the final copy from validation and traffic cutover." >}}

## Inventory what must move

Before provisioning the replacement, list:

- The Compose files and the environment settings actually used in production.
- The exact image references and access to their registry.
- Named volumes, bind mounts, and any externally managed storage.
- Database backup and restore requirements.
- Secret files, certificates, and the approved way to recover them.
- Reverse proxy, DNS, firewall, scheduled jobs, and external dependencies.

Inspect container mounts rather than guessing from volume names. Compose project names can affect generated resource names, so confirm that the destination will use the intended volumes instead of silently creating empty ones.

Docker's [volume documentation](https://docs.docker.com/engine/storage/volumes/) covers persistent volumes and backup patterns. Keep database consistency requirements separate from a generic file-copy example.

## Rehearse on an isolated destination

Deploy the intended release on the new host using a recent backup. Keep outgoing email, webhooks, background workers, and other side effects disabled until deliberately configured for the rehearsal.

Verify the actual restore: sign in, open a record, download an attachment, and check that the database and uploaded files belong to a compatible point in time. Confirm ownership and permissions after moving files between hosts.

The rehearsal gives you an estimate for the maintenance window and exposes missing dependencies before the final copy. The [restore drill]({{< ref "backup-restore-testing" >}}) provides a fuller acceptance checklist.

Test the intended TLS hostname and routing path without changing public traffic yet. A successful request to an IP address does not validate hostname-based routing and certificates.

## Choose a final consistency point

For the actual move, define how writes stop. Maintenance mode, paused workers, or stopped application services may be appropriate depending on the system. Include integrations and background jobs, not just browser traffic.

Once writes are quiesced, take the final application-consistent database backup and transfer the final file state. A live copy of database storage is not automatically consistent; use the database's supported procedure.

Keep the original data and a recoverable backup intact. Avoid cleanup commands that remove volumes as part of migration instructions.

Some systems can support replication and a shorter cutover. That requires an application-specific design and verification of replication state, rather than assuming any Compose stack can be moved without downtime.

## Validate before accepting new writes

On the destination, confirm the effective configuration and inspect service state:

```bash
docker compose config --quiet
docker compose ps
docker compose logs --tail=100
```

Run these from the intended deployment directory. Logs may contain sensitive information, so review them before sharing.

Check a real user workflow, the selected image release, database connectivity, uploads, scheduled work, and the external path. Coordinate the transfer of background-worker ownership so both hosts do not process the same jobs unintentionally.

Only then switch traffic through the mechanism your environment uses. DNS changes may take time to reach clients because of caching; plan what the old endpoint will do during that interval. Keep a single authoritative writable application state throughout the transition.

## Mark the rollback boundary

Before the new host accepts writes, returning to the frozen original may be relatively simple if its state is still valid. After new writes arrive, the original is behind.

Changing DNS back at that point can discard access to new records or split users between different states. A later rollback needs a plan for the writes accepted on the destination, including reconciliation or a supported reverse migration.

Write down who can make that decision and what evidence they need. The rollback plan should name the data state, not just the previous IP address.

## Finish the handover

Confirm that backups, monitoring, log retention, and notifications now cover the new host. Remove duplicate schedules deliberately, revoke obsolete access, and retain the old system for the agreed recovery period before decommissioning it.

Record the final image references, storage layout, cutover time, and validation results. Update the runbook so the next migration starts from the new reality.

The [Compose production article]({{< ref "docker-compose-production" >}}) covers the operating baseline. If you need help planning this kind of change, [techz.at's infrastructure automation service](https://techz.at/ansible-automation.html) is where I describe my work on reproducible Linux environments and handovers.
