# Editorial plan — December 2026 to March 2027

Five completed English articles are queued for publication on Tuesdays and Fridays. Twenty further articles have dated editorial briefs below. Those twenty are planned topics, not completed posts or active publication entries.

All times are **09:17 Europe/Berlin (CET, UTC+01:00 for these dates)**. The actual live time follows completion of the GitHub Actions build and GitHub Pages deployment.

## Completed articles in the publication queue

| Date | Article | Reader benefit | Relevant connection |
| --- | --- | --- | --- |
| Tue, 8 December 2026 | [Found on the NAS, but Can You Open It? Understanding Offline File Search](content/posts/mac-nas-offline-search/index.md) | Distinguish an indexed filename from connectivity and current access | FileSpot and the existing launch article |
| Fri, 11 December 2026 | [Your n8n Workflow Works. What Happens When an API Fails?](content/posts/n8n-failure-handling/index.md) | Plan partial completion, bounded retries, and operator ownership | Process automation at techz.at |
| Tue, 15 December 2026 | [Ansible Secrets: Protect the Value Beyond the Vault File](content/posts/ansible-secrets/index.md) | Follow credentials through Git, execution, logs, deployed files, and rotation | Existing Ansible rollout guidance |
| Fri, 18 December 2026 | [Moving a Docker Compose App to a New Server Without Losing Its Data](content/posts/docker-compose-server-migration/index.md) | Plan a consistent final copy and a clear rollback boundary | Restore testing and infrastructure automation at techz.at |
| Tue, 22 December 2026 | [CloudWatch Logs: Choose Retention Before the Archive Chooses You](content/posts/cloudwatch-log-retention/index.md) | Inventory log groups and choose a purposeful retention policy | AWS and Linux log-management articles |

## Next twenty articles — editorial briefs

Status for all twenty: **planned; text and images still to be produced**. Target dates continue the agreed Tuesday/Friday cadence immediately after the completed queue. This includes 25 December and 1 January; holiday slots are retained in the plan.

| # | Target date | Working title | Scope and reader outcome | Contextual link or next step | Visual direction |
| --- | --- | --- | --- | --- | --- |
| 1 | Fri, 25 December 2026 | The One-Page Runbook: What Someone Needs When You Are Unavailable | A concrete service runbook: purpose, ownership, access, safe checks, recovery, escalation. Include a fictional worked example rather than a personal incident claim. | Existing server-takeover article; techz.at infrastructure handovers where relevant | Annotated notebook page with short handwritten margin notes |
| 2 | Tue, 29 December 2026 | Before You Patch a Linux Server: Preflight and Recovery Checks | Plan a maintenance window, confirm recovery access and backups, inspect service dependencies, and validate after the update or reboot. Avoid distribution-independent package commands that conceal different behaviour. | Existing systemd and restore-testing articles; techz.at planned maintenance | Minimal maintenance ticket with a reboot checkpoint |
| 3 | Fri, 1 January 2027 | A Practical Infrastructure Review for a Small Team | Review ownership, supported systems, recovery evidence, expiry dates, and open risks. Produce a prioritised work list with named owners. No invented year-in-review results. | Existing small-fleet monitoring article; techz.at assessment service after checking its current scope | Desk calendar beside a small annotated infrastructure map |
| 4 | Tue, 5 January 2027 | Docker Health Checks: What They Prove and What They Miss | Distinguish process state, readiness, external reachability, and real user actions. Demonstrate a misleading green check and an application-specific replacement; explain standalone Compose restart behaviour precisely. | Existing Compose production and monitoring articles | Three small status instruments showing different layers of health |
| 5 | Fri, 8 January 2027 | Backing Up Self-Hosted n8n: Workflows, Data, and Encryption Keys | Inventory database, encryption key, binary storage, configuration, and version dependencies. Explain why a workflow export alone is incomplete; rehearse recovery on an isolated instance. | Existing n8n failure-handling and restore articles; techz.at process automation | Exploded packing illustration with separately labelled recovery components |
| 6 | Tue, 12 January 2027 | Troubleshooting Linux DNS: Follow the Query Before Changing the Server | Separate application resolution, local resolver configuration, caching, network path, and upstream replies. Use a controlled example and show why one successful DNS query may not validate the application path. | Existing Linux command and journalctl guides | Packet-style query journey across a horizontal network sketch |
| 7 | Fri, 15 January 2027 | File Naming Still Matters When Search Is Fast | Show practical filename examples with project, date, and version context. Explain how naming, source labels, and filters complement filename search without claiming content search or automatic organisation. | FileSpot launch and offline-search articles; getfilespot.com | Editorial sheet of before-and-after fictional filenames, with no UI mockup |
| 8 | Tue, 19 January 2027 | Private EC2 Access With Session Manager: Dependencies to Check First | Map instance agent, IAM permissions, endpoint reachability, operator access, and recovery access. Cover session audit limitations by session type after checking AWS documentation. | Existing AWS beginner guide; techz.at infrastructure work where appropriate | Cutaway VPC drawing with a highlighted management path |
| 9 | Fri, 22 January 2027 | Ansible Variable Precedence: Find the Value Before Changing It | Trace a surprising value through a small inventory and playbook example. Distinguish group/host sources, role defaults, and overrides; avoid printing secrets during diagnosis. | Existing Ansible production, rollout, and secrets articles | Layered transparent cards with the winning value highlighted |
| 10 | Tue, 26 January 2027 | Your Backup Lives on the Same NAS: Map the Failure Domain | Compare rollback convenience with recovery from device loss, account compromise, or site failure. Use a failure-scenario matrix and identify which copies actually survive each scenario. | Existing ZFS and restore-testing articles; techz.at backup operations | Storage devices arranged on separate islands, with one failure boundary |
| 11 | Fri, 29 January 2027 | Moving Files Between Systems: Design for Duplicate Deliveries | A hypothetical document workflow with a stable item identity, duplicate detection, partial completion, and a visible exception queue. Explain concurrency and destination guarantees before promising idempotency. | Existing n8n failure-handling article; techz.at process automation | Parcel conveyor with a duplicate parcel routed into a review lane |
| 12 | Tue, 2 February 2027 | Linux Memory Pressure: Look Beyond the Free Memory Number | Read cache, available memory, swap behaviour, process/cgroup limits, and OOM evidence together. Use clearly labelled sample output, not measurements presented as a real client case. | Existing Linux command and journalctl articles | Labelled memory cross-section with a separate pressure gauge |
| 13 | Fri, 5 February 2027 | S3 Versioning, Replication, and Backup: Which Failure Does Each Cover? | Compare overwrite recovery, independent copies, credential boundaries, deletion behaviour, and recovery testing. Verify replication and retention details against current AWS documentation before writing examples. | Existing S3 storage-growth and restore-testing articles | Scenario matrix with small storage-object illustrations |
| 14 | Tue, 9 February 2027 | Behind a Reverse Proxy: Which Client IP Should Your App Trust? | Trace client-address headers through a known proxy chain. Explain trusted-hop boundaries and a controlled spoofed-header test without giving a universal trust-all configuration. | Existing HAProxy and TLS articles | Envelope illustration showing original and forwarded address labels |
| 15 | Fri, 12 February 2027 | How to Send a Useful FileSpot Bug Report Without Sharing Private Files | A practical support checklist: app/macOS version, source type, expected result, reproduction steps, and synthetic filenames. Confirm the current support channel; do not imply telemetry, diagnostics, or features that do not exist. | FileSpot support and launch article; getfilespot.com | Redacted support-note composition with fictional file examples |
| 16 | Tue, 16 February 2027 | Ansible Drift: Why Does the Second Run Still Report Changes? | Distinguish legitimate external drift from timestamps, unstable templates, and command tasks without a meaningful change condition. Diagnose a reproducible small example rather than hiding changes globally. | Existing controlled-rollout and Ansible production articles | Two overlaid configuration sheets with a moving timestamp circled |
| 17 | Fri, 19 February 2027 | An IT Handover That Survives a Change of Provider | Focus on business ownership of hosting, domains, repositories, credentials, runbooks, and recovery access. Include an acceptance checklist; avoid legal or contractual promises. | Existing server-takeover article; techz.at handover approach | Open handover folder with labelled keys and ownership notes |
| 18 | Tue, 23 February 2027 | The Backup Job Exited Zero. Did Every Expected Source Finish? | Build a per-source completion view: expected sources, last successful completion, age limits, partial failures, and restore-test evidence. Provide a small fictional report, not a second generic monitoring-stack tutorial. | Existing restore-testing and small-fleet monitoring articles | Arrival board showing one missing backup source among completed jobs |
| 19 | Fri, 26 February 2027 | Docker Tags, Digests, and a Rollback You Can Reproduce | Identify the deployed artifact, preserve access to previous releases, distinguish mutable tags from digests, and separate image rollback from data/schema rollback. | Existing Compose production and server-migration articles | Release-label illustration with a mutable tag and a fixed fingerprint |
| 20 | Tue, 2 March 2027 | Self-Hosted or Managed? Compare the Operating Work First | A decision worksheet covering ownership, updates, recovery, monitoring, integrations, and support windows. Use workload-specific trade-offs; no blanket claim that one model is cheaper or safer. | Existing Compose and n8n articles; techz.at scoping conversation | Balanced workbench illustration with different operating tasks on each side |

### Editorial checks before producing each article

- Keep articles in English and make the scope narrower than the existing overview posts. Reuse an existing post as context rather than repeating its full tutorial.
- Check technical claims and commands against primary documentation and the versions actually used. Use fictional examples unless Emre supplies a real experience that may be published.
- Link to techz.at or FileSpot only where the service or product answers the reader's next question. Avoid repeating a brand name merely to add links.
- Verify FileSpot features, pricing, requirements, and screenshots again at writing time. Do not invent roadmap items, reviews, user counts, or launch results.
- Vary illustration style and composition across the series; use actual app screenshots when they explain a real feature. Keep image captions and alt text factual.
- Produce and review the full text and image, run Hugo checks, then add a future `publishDate` and commit to the publication queue. A row in this plan alone cannot be published by Hugo.

### Technical references for the upcoming briefs

These are research starting points, to be rechecked when the article is written:

- [Docker Compose startup ordering](https://docs.docker.com/compose/how-tos/startup-order) for health and dependency behaviour.
- [n8n backup and restore documentation source](https://github.com/n8n-io/n8n-docs/blob/main/docs/deploy/host-n8n/keep-n8n-running/backup-and-restore.md) for recovery components.
- [Ansible inventory](https://docs.ansible.com/projects/ansible/latest/user_guide/intro_inventory.html) and [handlers](https://docs.ansible.com/projects/ansible/latest/user_guide/playbooks_handlers.html) for configuration scope and change execution.
- [AWS Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) and [private endpoints](https://docs.aws.amazon.com/en_en/systems-manager/latest/userguide/session-manager-getting-started-privatelink.html) for access dependencies.
- [FileSpot](https://getfilespot.com/en/) for current product facts and support information.

## Publishing mechanism

- Every queued article has `draft: false` and matching, explicit `date` and `publishDate` timestamps.
- The production configuration excludes future content. Unpublished articles stay out of site pages, RSS, search JSON, and the sitemap until due. Their source files are still visible in this public Git repository.
- `.github/workflows/hugo.yml` rebuilds and deploys `main` on Tuesdays and Fridays at 09:17 in `Europe/Berlin`. The schedule uses GitHub's timezone support so it follows local daylight-saving changes.
- A push or manual workflow run also rebuilds the site, but respects publication timestamps.
- GitHub schedules can be delayed or dropped. A later successful build includes any posts that are then due. If a scheduled deployment fails, inspect Actions and manually run **Deploy Hugo site to Pages** after correcting the issue.
- GitHub disables public-repository schedules after 60 days of inactivity. The five completed articles finish within that interval. The twenty additional target dates extend beyond it: before turning those briefs into a fully automated queue, confirm a plan for normal repository activity and check the workflow remains enabled. Do not assume scheduled runs alone keep it active.
- The schedule rebuilds existing content; it does not author additional posts. After 22 December, further publication requires completing and committing articles from the planned briefs. The twenty rows above do not themselves create timed posts.

## Editing the queue

Change both `date` and `publishDate` to reschedule an article, then push the change before its current release time. Set `draft: true` to withdraw a queued article. For preview only, run `./hugo-old.sh server -D -F`; do not add `-F` to the deployment workflow.

Background documentation: [Hugo publish dates](https://gohugo.io/methods/page/publishdate/) and [GitHub scheduled workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).
