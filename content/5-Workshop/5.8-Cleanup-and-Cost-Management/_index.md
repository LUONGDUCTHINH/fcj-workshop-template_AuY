---
title: "Cleanup and Cost Management"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

**Jump to section** [5.8.1](#part-5-8-1) · [5.8.2](#part-5-8-2) · [5.8.3](#part-5-8-3) · [5.8.4](#part-5-8-4) · [5.8.5](#part-5-8-5) · [5.8.6](#part-5-8-6) · [5.8.7](#part-5-8-7)

## 5.8.1 Define the cost boundary {#part-5-8-1}

1. To compare Cost Explorer with AWS Budgets, match the period, scope and cost basis. Check the active filters before comparing totals. For a separate view of project costs in Sydney, filter by region and by project tag if cost allocation tags are enabled.
2. Separate Fargate from S3, ECR, DynamoDB, CloudWatch and network charges. Record unallocated shared costs. Include dispatcher Lambda time and the per-minute observer schedule while On-demand is enabled.
3. Compare 2 vCPU and 4 GiB with the timings in 5.6. List billed amounts, Proposal estimates and the account budget separately.

The cost of a single image and the cost of keeping a development environment available answer different questions. Record a start and end time for the run, then record what survives after shutdown. Stored images, previous S3 versions, logs and scheduled invocations can remain after the active task count drops to zero.

## 5.8.2 Estimate a run from measured quantities {#part-5-8-2}

| Service | Quantity to collect |
|---|---|
| Fargate | Multiply billable hours by two vCPU rates and four GiB rates for Linux ARM64 in Sydney. |
| Lambda | For each handler, multiply duration in seconds by allocated GiB, then include request charges. |
| S3, ECR | Track retained GB-months, versions and applicable request charges. |
| API Gateway, SQS, DynamoDB | Count API calls including polling, queue operations and database reads and writes. |
| CloudWatch, network | Check log ingestion, retention, transfer paths and any provisioned networking resources. |

For practice, assume 90 billable seconds for one task. This yields 0.05 vCPU-hours and 0.10 GiB-hours. Enter those quantities and current Sydney rates in [AWS Pricing Calculator](https://calculator.aws/). The 90 seconds are hypothetical. Reconcile actual usage with billing records before publishing a monetary estimate.

## 5.8.3 Read Cost Explorer {#part-5-8-3}

Open **Billing and Cost Management → Cost Explorer**. Clear inherited filters, select the run dates and group daily costs by service. First save the account-wide view. Add Sydney and the activated project tag in a second view. Check whether credits or shared resources explain differences between the two views.

![Daily costs in Cost Explorer from 30 November to 30 December 2026](../../images/5-Workshop/console/cost-daily.jpg)

*Daily costs in Cost Explorer from 30 November to 30 December 2026. The chart combines services (`Group by = None`) with four filters applied. The displayed total of `-$0.00` does not establish that the project incurred no costs. To review individual services for December to date, select 1–30 December 2026, keep Daily, and choose Group by → Dimension → Service and Filters → Region → Asia Pacific (Sydney).*

## 5.8.4 Configure AWS Budgets {#part-5-8-4}

Under **Budgets → Create budget**, choose a monthly cost budget and review scope, amount and recipients. Example alerts at 50%, 80% and 100% provide time to investigate. Check both actual and forecast notifications. An alert on its own does not stop tasks. Review existing budgets before creating another.

![Both monthly budgets show USD 2.77 used out of USD 100 and a USD 2.90 forecast. The screenshot does not isolate MARSTRIAGE-AI costs.](../../images/5-Workshop/console/budget.jpg)

*Both monthly budgets show USD 2.77 used out of USD 100 and a USD 2.90 forecast. The screenshot does not isolate MARSTRIAGE-AI costs.*

## 5.8.5 Reduce avoidable spend {#part-5-8-5}

Keep On-demand bounded and measure cold-start time before increasing concurrency. Compare ARM64 with another platform only on equivalent workloads. Review log retention after exporting evidence. Consider lifecycle rules for noncurrent S3 versions and unused ECR images while protecting the digests and versions needed for reproducibility.

## 5.8.6 Clean up in dependency order {#part-5-8-6}

1. Export history before closing Local. Press Control+C in the app Terminal.
2. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.
3. Check ECS, visible, in-flight and delayed SQS counts and the DLQ. If the state is unclear, notify the operator and preserve the execution record.
4. Inventory retained S3 versions, ECR images, DynamoDB tables and logs. Remove only authorized temporary resources. Schedule a cost recheck.

For retirement of a dedicated environment, inventory triggers and API access first. Check active tasks before removing the mechanisms that supervise them. Reconcile queue contents, back up required tables and files, then review temporary images, logs and network resources with the owner. Preserve shared dependencies.

`terraform destroy` targets resources managed by the selected state. Inspect the workspace and a destroy plan before any removal. Both queues declare `prevent_destroy`. Treat a blocked plan as a reason to review ownership. The workshop requires no deletion.

## 5.8.7 Final verification {#part-5-8-7}

![At 20:41 on 30 December 2026 (UTC+7), the E1 cluster was Active with zero running and zero pending tasks.](../../images/5-Workshop/console/ecs-check.jpg)

*At 20:41 on 30 December 2026 (UTC+7), the E1 cluster was Active with zero running and zero pending tasks.*

Compare the [SQS screenshot in section 5.4](../5.4-s3-sqs/). These snapshots capture different moments and cannot establish that charges have stopped.

**Service suspension.** To suspend service, the operator blocks new admissions first and keeps the dispatcher and observer available until all tasks have stopped. The table below contains only historical E1.72 data.

| After E1.72 · 30 Dec 2026 02:45 UTC | Value |
|---|---:|
| ECS RUNNING / PENDING | 0 / 0 |
| SQS visible / in flight / delayed | 0 / 0 / 0 |

SQS counts are approximate snapshots. Zero counts do not establish that all resources were deleted or that billing stopped.

Save the last task status, queue counts including DLQ, retained-resource list and follow-up billing date. Assign an owner to each unresolved item. A zero backlog and a verified result are separate checks.

**What to hand over.** Keep one record with the billing window, region, account scope, tag coverage and cost basis. Give each retained resource a reason and a review date. For example, keep the exact ECR manifest while the team needs to reproduce the demo, and revisit it when the release changes. Keep project estimates separate from the account forecast.

**E1.72 background references**

- [infra/aws-e1/integration/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/README.md)
