---
title: "Introduction"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

In a photograph of Mars, a dark patch beside a rock might be a shadow or a change in the soil. If a model labels both the rock and the patch as one object, how would a reviewer spot the mistake?

In this workshop, you’ll follow **one terrain image through MarsTriage AI**. You’ll see how the model divides the image into regions, how AWS processes the request and how to check the prediction before accepting or correcting a label.

## 5.1.1 From photograph to terrain map {#part-5-1-1}

A single scene can contain soil, bedrock, sand and large rocks. To locate each terrain type, MarsTriage AI uses **semantic segmentation**. The SegFormer-B0 E1 model assigns one of four classes to every pixel on a 256 × 256 grid. Overlaying the color-coded classes on the photograph reveals where predicted boundaries follow the terrain and where they need a closer look.

![Compare a color mask against the original](../../images/5-Workshop/demo/aws-mask.jpg)

*Pick a rock that casts a shadow. Compare the colored outline with the rock’s edge in the photograph. Does the prediction stop at the edge or include the shadow?*

## 5.1.2 Two ways to work with the same image {#part-5-1-2}

- **Local** — On a workstation with the model installed, run inference on the CPU, correct a small region and export the original and revised masks separately. The offline demo lets you explore a prepared example.
- **AWS On-demand** — Sign in, submit the image and follow its job ID until all 13 files arrive. Use that ID to locate the S3 input version, the DynamoDB record and the worker’s CloudWatch logs.

Before comparing the runs, check the crop and padding. If the inputs are misaligned, the same coordinates may point to different terrain.

## 5.1.3 Reading predictions and uncertainty {#part-5-1-3}

The model learned from labeled AI4MARS imagery. Read three layers together when reviewing a prediction.

| Output | What to look for |
|---|---|
| **Mask** | Which class won? ID 0 means soil, 1 bedrock, 2 sand and 3 big rock. |
| **Confidence** | How high is the calibrated probability of the winning class? |
| **Entropy** | Is the probability concentrated in one class or spread across several? |

Return to the rock’s edge. If entropy is high along the boundary, zoom in there. Then inspect a high-confidence region for errors the model may have missed. Record why you made each correction so another reviewer can check your decision.

## 5.1.4 AWS architecture and data flow {#part-5-1-4}

Start at **Web browser** on the left. Blue arrows trace image and result transfers. Black arrows connect authentication, orchestration and status updates. The dashed lines across the top show how monitoring operates independently of the browser.

![Nine steps from Cognito sign-in to ECS inference and S3 results](../../images/5-Workshop/guides/end-to-end-workflow.png)

*E1.73 on AWS. S3 stores the image and results, SQS carries job IDs, and DynamoDB tracks job state, the active reservation and the daily quota.*

### AWS environment overview

The E1 development environment runs in **Asia Pacific (Sydney)** (`ap-southeast-2`). In the AWS console, prepend `marstriage-ai-e1-dev-` to the short Lambda, DynamoDB, SQS, task definition and IAM role names below. For example, the full dispatcher name is `marstriage-ai-e1-dev-dispatcher`.

| AWS resource | Name / configuration | Purpose |
|---|---|---|
| **Amazon Cognito** | User Pool · OAuth 2.0 + PKCE | Authenticates the reviewer before submission. |
| **Amazon API Gateway** | HTTP API · JWT · `/web/jobs` | Validates tokens and routes requests to the Review API. |
| **AWS Lambda** | `review-api` | Checks ownership, issues upload URLs and validates the uploaded image. |
| **Amazon S3** | `inputs/jobs/` · `predictions/` | Stores the versioned input, 13 output files and the completion manifest. |
| **Amazon DynamoDB** | `jobs` · `job_id` | Tracks each job and its input version. A separate control table manages the execution slot and daily quota. |
| **AWS Lambda** | `dispatcher` | Checks the reservation, queues the job ID and starts a Fargate task. |
| **Amazon SQS** | `inference-jobs` · Standard + DLQ | Delivers job IDs to the worker and moves repeatedly unprocessed messages to the dead-letter queue. |
| **Amazon ECR** | `marstriage-ai/dev/inference` | Stores the RC8 worker image pinned by digest in the task definition. |
| **Amazon ECS on AWS Fargate** | `queue-worker:1` · ARM64 · 2 vCPU · 4 GiB | Runs SegFormer-B0 on the selected image and writes results to S3. |
| **Amazon EventBridge** | `rate(1 minute)` | Invokes the observer every minute while On-demand is active. |
| **AWS Lambda** | `deadline` | Sends a heartbeat and requests a stop if the task is still running at 630 seconds. |
| **AWS IAM** | `worker-execution` · `worker-task` | Separates image pull and logging permissions from access to data and queues. |
| **Amazon CloudWatch Logs** | `/ecs/marstriage-ai-e1-dev/worker` | Retains worker logs for seven days so reviewers can trace a job. |

## 5.1.5 Nine steps from sign-in to results {#part-5-1-5}

### Steps 1–3 · Sign in and upload

1. **Amazon Cognito** authenticates the user through OAuth 2.0 with PKCE. The browser receives a token for API calls.
2. **API Gateway** validates the JWT. The Lambda-backed Review API checks access, creates a job record in DynamoDB and returns a temporary upload URL.
3. **The browser** uploads the image directly to S3 using that URL. Once processing finishes, results travel back from S3 to the browser.

### Steps 4–6 · Validate the upload and queue the job

4. **Review API** calls `HeadObject` to check the version, size, media type, checksum and encryption. On admission, one DynamoDB transaction pins the image version, reserves the execution slot and increments the daily count.
5. **Review API** invokes the dispatcher asynchronously. The dispatcher verifies the reservation and waits for a matching observer heartbeat.
6. **The dispatcher** sends the job ID to SQS. The worker uses this ID to look up the exact image version.

### Steps 7–9 · Run the model and save results

7. **The dispatcher** calls `RunTask` to launch an ECS task on Fargate.
8. **The worker** polls SQS and checks its claim in DynamoDB to avoid repeating completed work.
9. **The worker** reads the pinned S3 version, runs SegFormer-B0, writes 13 outputs and the `completed.json` manifest, and updates job status. The browser checks progress through the API and retrieves the files over the path shown in step 3.

**Why can the system still be busy after results appear?** The worker can record `SUCCEEDED` before the container exits. The dispatcher releases the slot only after confirming that the matching ECS task has reached `STOPPED`. While On-demand is active, EventBridge invokes the observer Lambda every minute to monitor the deadline independently.

**E1.73 On-demand** processes one image per request and one job at a time. The environment shares ten admissions per day, resetting at midnight in Vietnam (UTC+7). Admission after S3 validation consumes a slot in the daily quota even if inference later fails. The 12-minute budget starts before `RunTask`. If the task is still running at 630 seconds, the system requests a stop to allow time for shutdown. Check the actual stop time.

<details>
<summary>Show simplified architecture and processing diagrams</summary>

![AWS architecture](../../images/5-Workshop/guides/01-en.svg)

![One image, one job](../../images/5-Workshop/guides/02-en.svg)

</details>

## 5.1.6 What you should be able to verify {#part-5-1-6}

After the exercise, use one job ID to answer three questions. Which image version did the worker read? Do all 13 files match the manifest? Has the ECS task stopped? Finally, choose a boundary on the mask and explain why you kept or corrected it.

Allow about 20 minutes for the example or 45–60 minutes to trace a run in a prepared environment. Review the [cost estimate](../5.8-cleanup-and-cost-management/) before running on AWS.

**Next · [5.2 Prepare the environment and resources](../5.2-environment-and-resource-preparation/)**

**E1.72 background references**

- [README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/README.md)
- [services/research_v1/inference/bundle/MODEL_CARD.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/bundle/MODEL_CARD.md)
