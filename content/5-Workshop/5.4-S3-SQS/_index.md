---
title: "Configure Amazon S3 and Amazon SQS"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/5-workshop/5.4-host-frontend-s3/"]
---

### 1. From image upload to UPLOADED

1. Find the data bucket and versioning configuration in `s3.tf`. During an approved session, inspect the S3 object version after upload.
2. Choose a test image. The browser uses the assigned URL to PUT the image at its S3 key. Record size, version and SHA-256 in the internal run record.
3. The API checks the S3 version, size, format, SHA-256 and encryption. A DynamoDB transaction pins the version, sets `ARMED` and increments the daily count. The API invokes the dispatcher asynchronously. It waits for the observer heartbeat and transitions to `SPENT` before publishing to SQS and requesting Fargate execution.

In S3, open `inputs/jobs/<job_id>/image.jpg`. Under `predictions/`, find the folder beginning with the same job ID. For E1.73, look for an ID starting with `e173`. The two examples below come from the earlier E1.72 run.

![E1.72 stored one 312.2 KB input named image.jpg.](../../images/5-Workshop/console/s3-input.jpg)

*E1.72 stored one 312.2 KB input named image.jpg.*

![S3 counts 14 objects including 13 output files and the completed.json record used to verify them.](../../images/5-Workshop/console/s3-results.jpg)

*S3 counts 14 objects including 13 output files and the completed.json record used to verify them.*

### 2. Trace the SQS message

1. Trace `dispatch` in `demand_runtime.py`. Match the SQS job ID to the admitted request.

   ```json
   {"schema_version": 1, "job_id": "example-job"}
   ```

2. In `sqs.tf`, check the 20-second receive wait, 900-second visibility timeout and `maxReceiveCount = 5`. Locate the dead-letter queue (DLQ) for messages exceeding that limit.
3. Observe waiting and in-flight counts. Avoid manually consuming or deleting live messages for this exercise. On failure, check the attempt count in DynamoDB before considering a retry.

![The last two rows show the E1 queue and its DLQ. Both show zero available and zero in-flight messages.](../../images/5-Workshop/console/sqs-list.jpg)

*The last two rows show the E1 queue and its DLQ. Both show zero available and zero in-flight messages.*

![The E1 queue has a DLQ enabled, four-day retention, a 15-minute visibility timeout and a 20-second receive wait.](../../images/5-Workshop/console/sqs-e1.jpg)

*The E1 queue has a DLQ enabled, four-day retention, a 15-minute visibility timeout and a 20-second receive wait.*

**Self-check:** identify where the image (S3), state (DynamoDB) and queued job ID (SQS) are held.

**E1.72 background references**

- [infra/aws-e1/s3.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/s3.tf)
- [infra/aws-e1/sqs.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/sqs.tf)
- [services/research_v1/dispatcher/dispatcher_e1.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/dispatcher/dispatcher_e1.py)
