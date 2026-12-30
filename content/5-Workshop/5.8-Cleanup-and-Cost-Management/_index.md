---
title: "Cleanup and Cost Management"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## 5.8.1 Monitor AWS costs

1. To compare Cost Explorer with AWS Budgets, match the period, scope and cost basis. Check the active filters before comparing totals. For a separate view of project costs in Sydney, filter by region and by project tag if cost allocation tags are enabled.
2. Separate Fargate from S3, ECR, DynamoDB, CloudWatch and network charges. Record unallocated shared costs. Include dispatcher Lambda time and the per-minute observer schedule while On-demand is enabled.
3. Compare 2 vCPU and 4 GiB with the timings in 5.6. List billed amounts, Proposal estimates and the account budget separately.

![Both monthly budgets show USD 2.77 used out of USD 100 and a USD 2.90 forecast. The screenshot does not isolate MARSTRIAGE-AI costs.](../../images/5-Workshop/console/budget.jpg)

*Both monthly budgets show USD 2.77 used out of USD 100 and a USD 2.90 forecast. The screenshot does not isolate MARSTRIAGE-AI costs.*

![Daily costs in Cost Explorer from 30 November to 30 December 2026](../../images/5-Workshop/console/cost-daily.jpg)

*Daily costs in Cost Explorer from 30 November to 30 December 2026. The chart combines services (`Group by = None`) with four filters applied. The displayed total of `-$0.00` does not establish that the project incurred no costs. To review individual services for December to date, select 1–30 December 2026, keep Daily, and choose Group by → Dimension → Service and Filters → Region → Asia Pacific (Sydney).*

## 5.8.2 Manage and clean up resources

1. Export history before closing Local. Press Control+C in the app Terminal.
2. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.
3. Check ECS, visible, in-flight and delayed SQS counts and the DLQ. If the state is unclear, notify the operator and preserve the execution record.
4. Inventory retained S3 versions, ECR images, DynamoDB tables and logs. Remove only authorized temporary resources. Schedule a cost recheck.

![At 20:41 on 30 December 2026 (UTC+7), the E1 cluster was Active with zero running and zero pending tasks.](../../images/5-Workshop/console/ecs-check.jpg)

*At 20:41 on 30 December 2026 (UTC+7), the E1 cluster was Active with zero running and zero pending tasks.*

Compare the [SQS screenshot in section 5.4](../5.4-s3-sqs/). These snapshots capture different moments and cannot establish that charges have stopped.

**Service suspension.** To suspend service, the operator blocks new admissions first and keeps the dispatcher and observer available until all tasks have stopped. The table below contains only historical E1.72 data.

| After E1.72 · 30 Dec 2026 02:45 UTC | Value |
|---|---:|
| ECS RUNNING / PENDING | 0 / 0 |
| SQS visible / in flight / delayed | 0 / 0 / 0 |

SQS counts are approximate snapshots. Zero counts do not establish that all resources were deleted or that billing stopped.

**E1.72 background references**

- [infra/aws-e1/integration/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/README.md)
