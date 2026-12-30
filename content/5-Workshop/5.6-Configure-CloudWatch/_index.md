---
title: "Configure Amazon CloudWatch Monitoring"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### 1. Find the job

1. Record the job ID and UTC window. Use one alias across all shared records.
2. In Sydney, open CloudWatch Logs and select the API, dispatcher and worker groups. Find `/ecs/<prefix>/worker` in Terraform. Worker and Deadline logs are retained for 7 days. Dispatcher and Review API logs are retained for 14 days.
3. In Logs Insights, replace `JOB_ID_HERE` with the internal ID, select the session interval and run the query.

```text
fields @timestamp, @logStream, @message
| filter strcontains(@message, "JOB_ID_HERE")
| sort @timestamp asc
| limit 100
```

![CloudWatch retains E1 worker and Deadline logs for one week and Dispatcher and Review API logs for two weeks.](../../images/5-Workshop/console/log-groups.jpg)

*CloudWatch retains E1 worker and Deadline logs for one week and Dispatcher and Review API logs for two weeks.*

![The worker group lists seven streams. Open the row with the last event at 09:16:51 UTC to inspect its messages.](../../images/5-Workshop/console/worker-streams.jpg)

*The worker group lists seven streams. Open the row with the last event at 09:16:51 UTC to inspect its messages.*

![At 09:16:51 UTC on 30 December 2026 (16:16:51 in Vietnam), the worker logged “Job succeeded” and finished the batch with one message received.](../../images/5-Workshop/console/worker-events.jpg)

*At 09:16:51 UTC on 30 December 2026 (16:16:51 in Vietnam), the worker logged “Job succeeded” and finished the batch with one message received.*

### 2. Interpret metrics

1. If logs are missing, check time zone, retention and the ECS task stream. Some events only record a request ID.
2. Compare Lambda Errors, Throttles and Duration with oldest message age and DLQ depth. For a growing queue, inspect the dispatcher and ECS stop reasons.
3. Subtract `createdAt` and `startedAt` separately from `stoppedAt`. Both intervals include work beyond inference.

![The dispatcher recorded 5 invocations averaging 71.461 seconds and zero errors in the displayed interval.](../../images/5-Workshop/console/dispatcher.jpg)

*The dispatcher recorded 5 invocations averaging 71.461 seconds and zero errors in the displayed interval.*

![Deadline recorded 179 invocations averaging 430 ms with zero errors. These are monitoring calls, not a count of images processed.](../../images/5-Workshop/console/deadline.jpg)

*Deadline recorded 179 invocations averaging 430 ms with zero errors. These are monitoring calls, not a count of images processed.*

**E1.73 On-demand.** Compare API, dispatcher, observer and worker logs over the same interval. The observer runs every minute when On-demand is enabled. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.

**E1.72** · The ECS task took **72.946 seconds** from creation to stop, including **31.679 seconds** from start to stop.

**E1.72 background references**

- [infra/aws-e1/logging.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/logging.tf)
- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
