---
title: "Configure Amazon S3 and Amazon SQS"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/5-workshop/5.4-host-frontend-s3/"]
---

**Jump to section** [5.4.1](#part-5-4-1) · [5.4.2](#part-5-4-2) · [5.4.3](#part-5-4-3) · [5.4.4](#part-5-4-4) · [5.4.5](#part-5-4-5) · [5.4.6](#part-5-4-6)

## 5.4.1 Separate object storage from job state {#part-5-4-1}

Start with a single JPEG and write down three identifiers. The **job ID** joins events across services. The **object key** names the file. The **version ID** selects the exact bytes used by the worker. If a later object appears under the same key, reading only the latest version could invalidate a comparison with the archived mask.

In the S3 console, open the E1 bucket. Under **Properties**, check versioning and default encryption. Under **Permissions**, confirm that Block Public Access is enabled. In **Objects**, enable version display. A JPEG ends in `image.jpg` and a PNG in `image.png`. A prefix groups keys for browsing. It does not establish that all files for a run are present.

## 5.4.2 Follow the signed upload {#part-5-4-2}

The signed URL delegates one temporary operation to the browser. In `frontend/e1-offline/local/aws_bridge.js`, the client expects a PUT valid for 600 seconds. The browser supplies the file length, while the client verifies the required headers before sending. An image editor that re-encodes a JPEG between selection and upload changes the bytes even if the picture looks identical.

| Field | What it protects against |
|---|---|
| `Content-Type`, `Content-Length` | A different media type or a truncated file. |
| `If-None-Match: *` | A PUT replacing an existing current object at the destination. |
| `x-amz-checksum-sha256` | A change in the uploaded bytes. S3 receives the digest encoded in Base64. |
| `x-amz-server-side-encryption` | A mismatch with the required `AES256` setting. |

1. Find the data bucket and versioning configuration in `s3.tf`. During an approved session, inspect the S3 object version after upload.
2. Choose a test image. The browser uses the assigned URL to PUT the image at its S3 key. Record size, version and SHA-256 in the internal run record.
3. The API checks the S3 version, size, format, SHA-256 and encryption. A DynamoDB transaction pins the version, sets `ARMED` and increments the daily count. The API invokes the dispatcher asynchronously. The dispatcher waits for the observer heartbeat and transitions to `SPENT` before publishing to SQS and requesting Fargate execution.

In S3, open `inputs/jobs/<job_id>/image.jpg`. Under `predictions/`, find the folder beginning with the same job ID. For E1.73, look for an ID starting with `e173`. The two examples below come from the earlier E1.72 run.

![E1.72 stored one 312.2 KB input named image.jpg.](../../images/5-Workshop/console/s3-input.jpg)

*E1.72 stored one 312.2 KB input named image.jpg.*

![S3 counts 14 objects including 13 output files and the completed.json record used to verify them.](../../images/5-Workshop/console/s3-results.jpg)

*S3 counts 14 objects including 13 output files and the completed.json record used to verify them.*

**Read-only verification.** Supply the bucket, key and version from the same authorized job. Compare the following output to `demand_api.complete`. Convert checksums to the same encoding before comparing. An ETag is not a substitute for the stored SHA-256.

```sh
aws s3api head-object --bucket "$BUCKET" --key "$INPUT_KEY" --version-id "$VERSION_ID" --checksum-mode ENABLED --query '[VersionId,ContentLength,ContentType,ChecksumSHA256,ServerSideEncryption]'
```

## 5.4.3 Why use a Standard queue? {#part-5-4-3}

SQS lets a producer finish publishing before the consumer is ready. The dispatcher sends a small JSON envelope. A Fargate task later receives the ID, obtains the authoritative job record and reads the pinned input. This avoids putting image bytes into the queue. The application identifies work by ID and can handle repeated delivery without relying on ordering.

![SQS message lifecycle](../../images/5-Workshop/guides/05-en.svg)

*Figure 5. A failed attempt can make a message visible again. Redrive depends on receive count. Success is recorded before deletion.*

1. Trace `dispatch` in `demand_runtime.py`. Match the SQS job ID to the admitted request.

   ```json
   {"schema_version": 1, "job_id": "e1730123456789abcdef0123456789ab"}
   ```

2. In `sqs.tf`, check the 20-second receive wait, 900-second visibility timeout and `maxReceiveCount = 5`. Locate the dead-letter queue (DLQ) for messages exceeding that limit.
3. Observe waiting and in-flight counts. Avoid manually consuming or deleting live messages for this exercise. On failure, check the attempt count in DynamoDB before considering a retry.

![The last two rows show the E1 queue and its DLQ. Both show zero available and zero in-flight messages.](../../images/5-Workshop/console/sqs-list.jpg)

*The last two rows show the E1 queue and its DLQ. Both show zero available and zero in-flight messages.*

![The E1 queue has a DLQ enabled, four-day retention, a 15-minute visibility timeout and a 20-second receive wait.](../../images/5-Workshop/console/sqs-e1.jpg)

*The E1 queue has a DLQ enabled, four-day retention, a 15-minute visibility timeout and a 20-second receive wait.*

**Self-check:** identify where the image (S3), state (DynamoDB) and queued job ID (SQS) are held.

## 5.4.4 Read the configuration as a timeline {#part-5-4-4}

| Setting | Effect on this exercise |
|---|---|
| Standard | A job may reappear. Check its saved state before performing inference. |
| Long polling · 20 s | A receive call can return early when work arrives. This wait does not delay an available job by 20 seconds. |
| Visibility · 900 s | After receipt the message is temporarily hidden. The worker also sets a 900-second lease when claiming work. |
| Retention · 4 days | Limits how long the main queue keeps a message. It does not control the lifetime of S3 files. |
| SSE-SQS | SQS manages encryption at rest. The task role still needs access to the queue. |
| DLQ · 14 days | A separate queue holds messages moved by the redrive policy for diagnosis. |

## 5.4.5 Distinguish delivery from inference attempts {#part-5-4-5}

Open `services/research_v1/inference/queue_worker.py` beside `infra/aws-e1/sqs.tf`. The worker caps its own attempts at **3**. The queue uses **5** as its receive threshold. A receive may find a completed record or fail to acquire a claim. Neither case represents a new model execution. A job marked FAILED therefore need not appear immediately in the DLQ.

**Example A.** An inference exception occurs after a claim. The worker records `RETRY_PENDING` or `FAILED` based on the attempt counter and requests a visibility change to 60 seconds on that error path. Becoming visible again does not start a new Fargate task. Check the controller before planning recovery.

**Example B.** The worker saves `SUCCEEDED` but deletion of the message fails. On redelivery, the success check lets the consumer acknowledge the message without computing a second mask. Compare the result version and log entries before counting this as two jobs.

## 5.4.6 Verify one complete exchange {#part-5-4-6}

1. Before an isolated exercise, record the main queue's available, delayed and in-flight counts and the DLQ depth. Use the Monitoring view. Polling manually would change what the worker observes.
2. For the same job, record the pinned S3 input, worker log time and output prefix. Short jobs may finish between metric samples. An empty queue alone cannot demonstrate success.
3. Find `completed.json` alongside the 13 result files. Match names and digests before opening a preview. If a file is missing, preserve the manifest, mark the set incomplete and inspect worker logs before another submission.

### Lab · Read queue attributes without receiving a message

Set `QUEUE_URL` to the E1 queue URL shown in the console. Keep the response private if it contains account identifiers. Record the three approximate counts with a timestamp. Repeat after the worker exits and compare both samples with its log stream.

```sh
aws sqs get-queue-attributes --region ap-southeast-2 \
  --queue-url "$QUEUE_URL" \
  --attribute-names VisibilityTimeout MessageRetentionPeriod \
    ReceiveMessageWaitTimeSeconds ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed \
  --query Attributes
```

If available is zero and not-visible is one, a consumer may still hold a message. If both are zero but the delayed count is positive, work can become visible later. If all are zero while a job is still UPLOADED, inspect dispatch and the matching queue name. Check the DLQ separately using its own URL.

**E1.72 background references**

- [infra/aws-e1/s3.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/s3.tf)
- [infra/aws-e1/sqs.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/sqs.tf)
- [services/research_v1/dispatcher/dispatcher_e1.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/dispatcher/dispatcher_e1.py)
