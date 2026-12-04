---
title: "CloudWatch Logs: Choose Retention Before the Archive Chooses You"
date: 2026-12-22T09:17:00+01:00
publishDate: 2026-12-22T09:17:00+01:00
tags: ["aws", "cloudwatch", "logging", "cloud", "operations"]
description: "Inventory CloudWatch log groups, distinguish retention from ingestion volume, and set a reviewed policy without deleting evidence your team still needs."
draft: false
---

A temporary test service starts writing logs. Months later the service is gone, but its log group remains. Multiply that by environments, accounts, and regions, and log storage becomes an accidental archive.

A useful retention policy starts with why the logs exist, who needs them, and how long that need lasts. Applying the same arbitrary expiry to everything can remove evidence just as easily as it can remove clutter.

{{< figure src="featured.svg" alt="A timeline of log entries fades beyond a marked retention boundary, with debugging, investigation, and archive needs shown as separate considerations." >}}

## Know the scope of the policy

CloudWatch log groups contain streams and share retention settings. Without an applicable retention policy, CloudWatch Logs stores log data indefinitely by default.

Account-level retention policies can override group-level settings, so a group field must be interpreted alongside any policy applying to that group. Before changing retention, identify the account, region, owner, and source of truth for the configuration.

AWS describes retention behaviour and account-level precedence in its [log group guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html).

## Inventory before changing anything

Using your authorised CLI profile, confirm the account and list the relevant groups in a deliberate region:

```bash
aws sts get-caller-identity --profile production

aws logs describe-log-groups \
  --profile production \
  --region eu-central-1 \
  --query 'logGroups[].{Group:logGroupName,Days:retentionInDays,Policy:retentionPolicyName,Bytes:storedBytes}' \
  --output json
```

Replace the profile and region with your actual values. These commands inspect configuration; they do not change it.

Keep automatic pagination enabled if you want the complete result set. A result from one region is not an account-wide or organisation-wide inventory. Repeat through your normal multi-account reporting process where needed.

A missing retention value needs investigation rather than an immediate bulk update. Confirm the effective configuration and the service owner's requirements. The [describe-log-groups reference](https://docs.aws.amazon.com/cli/latest/reference/logs/describe-log-groups.html) explains the returned fields.

## Separate storage history from incoming volume

Shortening retention addresses how long eligible events remain. It does not stop a noisy application from producing the same volume tomorrow.

Review ingestion separately. Repeated stack traces, verbose production debugging, and oversized payloads can indicate application or logging problems. Fix those at the source without removing the information needed to diagnose failures.

Similarly, stored bytes alone do not explain an entire CloudWatch bill. Query activity and other usage dimensions may matter. Use the actual usage categories for the account before estimating the effect of a policy change.

## Agree a purpose for each class of logs

Create a short record for each meaningful group or group family:

| Field | Decision to capture |
| --- | --- |
| Owner | Who approves changes to these records? |
| Purpose | Debugging, incident investigation, audit, or another defined need |
| Retention | The approved period and its rationale |
| Archive | Whether another controlled copy is required and tested |
| Access | Who can read, export, and change retention |

Do not derive legal or contractual retention from a generic technical guide. Confirm those requirements with the responsible people. Also minimise sensitive data in logs rather than assuming a shorter retention window solves unnecessary collection.

If logs are exported elsewhere, verify that the export actually contains the required records and can be retrieved before relying on it as an archive.

## Make one reviewed change

For a group with an approved 30-day group-level policy, the command would be:

```bash
# Changes retention: older events become eligible for deletion.
aws logs put-retention-policy \
  --log-group-name /example/production/app \
  --retention-in-days 30 \
  --profile production \
  --region eu-central-1
```

This is an example of a state-changing operation, not a recommendation to use 30 days everywhere. Select the intended group and confirm the impact on existing historical records before running it.

Where an account-level policy applies, this group-level command does not override it. AWS documents that precedence in the [put-retention-policy reference](https://docs.aws.amazon.com/cli/latest/reference/logs/put-retention-policy.html).

Manage the approved setting through infrastructure code where possible, so a future deployment does not recreate indefinite retention accidentally. An emergency console edit should be reconciled with that source of truth.

## Verify after the processing window

Read back the effective configuration and inspect the records you expect to keep. Expiration is asynchronous; old events do not necessarily disappear immediately after a setting changes. AWS notes that deletion commonly takes up to 72 hours after expiry and can take longer.

Increasing retention later cannot be relied on to recover events that have already expired. Treat a reduction as a data-retention decision with an owner, rather than a reversible display setting.

Review newly created groups regularly and check for configuration drift. The same discipline behind [Linux log management]({{< ref "logging-logrotate" >}}) applies in the cloud: know why each log exists, bound its lifecycle, and keep enough evidence to operate the service.
