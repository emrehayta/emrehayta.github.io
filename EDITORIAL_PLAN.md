# Editorial queue — December 2026

Five completed English articles are queued for publication on Tuesdays and Fridays. All times are **09:17 Europe/Berlin (CET, UTC+01:00 for these dates)**. The actual live time follows completion of the GitHub Actions build and GitHub Pages deployment.

| Date | Article | Reader benefit | Relevant connection |
| --- | --- | --- | --- |
| Tue, 8 December 2026 | [Found on the NAS, but Can You Open It? Understanding Offline File Search](content/posts/mac-nas-offline-search/index.md) | Distinguish an indexed filename from connectivity and current access | FileSpot and the existing launch article |
| Fri, 11 December 2026 | [Your n8n Workflow Works. What Happens When an API Fails?](content/posts/n8n-failure-handling/index.md) | Plan partial completion, bounded retries, and operator ownership | Process automation at techz.at |
| Tue, 15 December 2026 | [Ansible Secrets: Protect the Value Beyond the Vault File](content/posts/ansible-secrets/index.md) | Follow credentials through Git, execution, logs, deployed files, and rotation | Existing Ansible rollout guidance |
| Fri, 18 December 2026 | [Moving a Docker Compose App to a New Server Without Losing Its Data](content/posts/docker-compose-server-migration/index.md) | Plan a consistent final copy and a clear rollback boundary | Restore testing and infrastructure automation at techz.at |
| Tue, 22 December 2026 | [CloudWatch Logs: Choose Retention Before the Archive Chooses You](content/posts/cloudwatch-log-retention/index.md) | Inventory log groups and choose a purposeful retention policy | AWS and Linux log-management articles |

## Publishing mechanism

- Every queued article has `draft: false` and matching, explicit `date` and `publishDate` timestamps.
- The production configuration excludes future content. Unpublished articles stay out of site pages, RSS, search JSON, and the sitemap until due. Their source files are still visible in this public Git repository.
- `.github/workflows/hugo.yml` rebuilds and deploys `main` on Tuesdays and Fridays at 09:17 in `Europe/Berlin`. The schedule uses GitHub's timezone support so it follows local daylight-saving changes.
- A push or manual workflow run also rebuilds the site, but respects publication timestamps.
- GitHub schedules can be delayed or dropped. A later successful build includes any posts that are then due. If a scheduled deployment fails, inspect Actions and manually run **Deploy Hugo site to Pages** after correcting the issue.
- GitHub disables public-repository schedules after 60 days of inactivity. This queue finishes within that interval; review the schedule before extending it much further.
- The schedule rebuilds existing content; it does not author additional posts. After 22 December, keep it for the next queue or remove `schedule` if no further timed posts are planned.

## Editing the queue

Change both `date` and `publishDate` to reschedule an article, then push the change before its current release time. Set `draft: true` to withdraw a queued article. For preview only, run `./hugo-old.sh server -D -F`; do not add `-F` to the deployment workflow.

Background documentation: [Hugo publish dates](https://gohugo.io/methods/page/publishdate/) and [GitHub scheduled workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).
