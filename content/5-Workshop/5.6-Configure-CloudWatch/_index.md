---
title: "Configure Amazon CloudWatch Monitoring"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

**Jump to section** [5.6.1](#part-5-6-1) · [5.6.2](#part-5-6-2) · [5.6.3](#part-5-6-3) · [5.6.4](#part-5-6-4) · [5.6.5](#part-5-6-5) · [5.6.6](#part-5-6-6) · [5.6.7](#part-5-6-7)

## 5.6.1 Pick the right evidence {#part-5-6-1}

A metric shows how often something happened in an interval. A log records a particular event. An alarm evaluates a condition over one or more time windows. Start with the time and symptom, then narrow down to a single request. Save the time zone with each screenshot.

![Trace a missing result](../../images/5-Workshop/guides/08-en.svg)

*Figure 8. This is an investigation order. Stop at the first missing record and check the time window before repeating a request.*

## 5.6.2 Select log groups and streams {#part-5-6-2}

1. Record the job ID and UTC window. Use one alias across all shared records.
2. In Sydney, open CloudWatch Logs and select the API, dispatcher and worker groups. Find `/ecs/<prefix>/worker` in Terraform. Worker and Deadline logs are retained for 7 days. Dispatcher and Review API logs are retained for 14 days.

![CloudWatch retains E1 worker and Deadline logs for one week and Dispatcher and Review API logs for two weeks.](../../images/5-Workshop/console/log-groups.jpg)

*CloudWatch retains E1 worker and Deadline logs for one week and Dispatcher and Review API logs for two weeks.*

![The worker group lists seven streams. Open the row with the last event at 09:16:51 UTC to inspect its messages.](../../images/5-Workshop/console/worker-streams.jpg)

*The worker group lists seven streams. Open the row with the last event at 09:16:51 UTC to inspect its messages.*

![At 09:16:51 UTC on 30 December 2026 (16:16:51 in Vietnam), the worker logged “Job succeeded” and finished the batch with one message received.](../../images/5-Workshop/console/worker-events.jpg)

*At 09:16:51 UTC on 30 December 2026 (16:16:51 in Vietnam), the worker logged “Job succeeded” and finished the batch with one message received.*

## 5.6.3 Query success and failure separately {#part-5-6-3}

In Logs Insights, replace `JOB_ID_HERE` with the internal ID, select the session interval and run the query.

```text
fields @timestamp, @logStream, @message
| filter strcontains(@message, "JOB_ID_HERE")
| sort @timestamp asc
| limit 100
```

A strict ID filter can hide a container startup failure or a batch summary. Open the matching stream without the filter to inspect adjacent lines. For an overview, select the worker group and run the following query over a short interval. Counts are log lines and may include retries.

```text
fields @timestamp, @logStream, @message
| filter @message like /Job succeeded|ERROR|Exception|Job failed/
| stats count(*) as events by @logStream, bin(5m)
```

## 5.6.4 Interpret Lambda metrics {#part-5-6-4}

1. If logs are missing, check time zone, retention and the ECS task stream. Some events only record a request ID.
2. Compare Lambda Errors, Throttles and Duration with oldest message age and DLQ depth. For a growing queue, inspect the dispatcher and ECS stop reasons.
3. Subtract `createdAt` and `startedAt` separately from `stoppedAt`. Both intervals include work beyond inference.

![The dispatcher recorded 5 invocations averaging 71.461 seconds and zero errors in the displayed interval.](../../images/5-Workshop/console/dispatcher.jpg)

*The dispatcher recorded 5 invocations averaging 71.461 seconds and zero errors in the displayed interval.*

![Deadline recorded 179 invocations averaging 430 ms with zero errors. These are monitoring calls, not a count of images processed.](../../images/5-Workshop/console/deadline.jpg)

*Deadline recorded 179 invocations averaging 430 ms with zero errors. These are monitoring calls, not a count of images processed.*

**E1.73 On-demand.** Compare API, dispatcher, observer and worker logs over the same interval. The observer runs every minute when On-demand is enabled. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.

**E1.72** · The ECS task took **72.946 seconds** from creation to stop, including **31.679 seconds** from start to stop.

## 5.6.5 Interpret the observed runs {#part-5-6-5}

| Lambda | Invocations | Mean duration | Errors | Throttles | Success |
|---|---:|---:|---:|---:|---:|
| Dispatcher | 5 | 71.461 s | 0 | 0 | 100% |
| Deadline | 179 | 430 ms | 0 | 0 | 100% |

The screenshots cover different windows. Deadline runs on a schedule, so it can execute even when there is no image. Dispatcher can spend much of its time waiting for ECS. Neither average measures model latency. A successful Lambda invocation can still return a business-level rejection such as a busy slot.

## 5.6.6 Plan alarms {#part-5-6-6}

Suggested exercise in **CloudWatch → Alarms → Create alarm**. Select the exact resource dimension, statistic and evaluation period. Preview the history before choosing a threshold. The examples below are design proposals. The screenshots do not establish that these policies are installed.

- Lambda `Errors` and `Throttles` — inspect sums per function. Start with an alert on one error during a monitored demo window.
- Main queue — compare the age of the oldest message with normal dispatch time. For the DLQ, investigate any visible message.
- Deadline — publish a separate signal for an unconfirmed stop and test the notification path with a controlled event. Record who checks the matching task.

## 5.6.7 Work through a real log excerpt {#part-5-6-7}

At 09:16:45.861 UTC the RC8 guard passed. Success and batch completion appeared at 09:16:51.859 UTC. The two log points are 5.998 seconds apart. That interval excludes the preceding resource allocation and subsequent shutdown. If the final line were missing, inspect the stream, task exit reason and job status before deciding to run again.

**Incident exercise.** A user sees a result while the next submission is rejected as busy. Record the successful worker event. Find the ECS stop timestamp for that job and the final slot transition. If the result was available before shutdown, a brief period of overlap is consistent with the control logic. If the task stopped but the slot is still SPENT, preserve both records for reconciliation.

For the handover, include the UTC interval, job alias, last successful step, first missing signal and the next read-only check. Avoid including access tokens, signed URLs or raw personal identifiers in exported screenshots.

**E1.72 background references**

- [infra/aws-e1/logging.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/logging.tf)
- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
