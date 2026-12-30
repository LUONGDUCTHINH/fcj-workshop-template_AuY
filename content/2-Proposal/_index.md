---
title: "Proposal"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# MarsTriage AI
## Uncertainty-Aware Mars Terrain Segmentation on AWS

![Mars terrain illustration](../images/2-Proposal/mars-triage-terrain.jpg)

*Image credit: NASA/JPL-Caltech — Martian Terrain as Viewed in AI4Mars.*

### 1. Executive Summary

A reviewer with time for only 20 of every 100 rover images needs to know **which images to inspect first**. MarsTriage AI proposes a dashboard that classifies terrain, highlights uncertain areas and puts likely errors near the front of the review queue. Reviewers can compare the prediction with the original image and save a correction without overwriting the model’s output.

The team ran inference on a local CPU, corrected predicted regions and exported the original mask, edits and review history. On 690 development images, the review rule selected 145 and captured 44.53% of the high-error images. The next step is to measure what reviewers actually correct and what each completed job costs. On 30 December 2026, the **E1.73 On-demand** job in Sydney reached `SUCCEEDED`. All 13 files in `E1.73-results.zip` matched the SHA-256 digests in `completed.json`.

### 2. Problem Statement

#### What's the Problem?

A segmentation mask assigns a class to every pixel. In a rover image, a patch of bedrock can look like a large rock. A cleanly drawn boundary gives the reviewer little indication of where the model was unsure, and even a confident prediction can be wrong. Reviewing every image takes time, but accepting every unflagged image leaves errors unnoticed.

#### The Solution

The model predicts four classes from NASA’s AI4MARS dataset: soil, bedrock, sand and big rock. The dashboard shows the mask beside an overlay and an uncertainty map. A reviewer can inspect a flagged region, change its label and export the correction. Each correction keeps a reference to the source image, original prediction and model version.

**Research question:** at the same review workload, how many more errors do reviewers correct when they use uncertainty scores instead of selecting images at random?

#### Benefits and Return on Investment

The team will compare two equal-sized review queues on held-out images. Reviewers will record time spent and errors before and after correction. The project will report corrected pixels per reviewer-hour and AWS cost per completed job. A financial return would require measured time savings, a labor rate and an operating bill. The current evidence supports a review-prioritization experiment, not a claim of savings.

### 3. Solution Architecture

The browser uses a small API request to create a job. It transfers the image directly to S3, so a slow inference task does not keep an HTTP request open. During an E1 session, keep the tab open until the results appear.

**E1.73 On-demand** processes one image per request and one job at a time. The environment shares ten admissions per day, resetting at midnight in Vietnam (UTC+7). Admission after S3 validation consumes a slot in the daily quota even if inference later fails.

**Proposed AWS architecture**

![AWS architecture: API Gateway and Lambda track jobs in DynamoDB. An ECS worker consumes SQS messages and stores results in S3.](../images/2-Proposal/job-flow-en.svg)

[Open the full-size architecture diagram](../images/2-Proposal/job-flow-en.svg)

The browser uploads images directly to S3. The top row tracks jobs, while SQS passes job IDs to the Fargate worker.

#### End-to-End Workflow

1. **Create a job.** After Cognito sign-in, the browser generates a new `e173` ID on submission. The API checks capacity and issues a temporary upload URL.
2. **Upload and dispatch.** The browser uploads the image to S3. The API checks the S3 version, size, format, SHA-256 and encryption. A DynamoDB transaction pins the version, sets `ARMED` and increments the daily count. The API invokes the dispatcher asynchronously. It waits for the observer heartbeat and transitions to `SPENT` before publishing to SQS and requesting Fargate execution.
3. **Process the image.** An ECS worker on AWS Fargate receives the notice, checks the job and input version, claims the job and reads the image from S3. It runs the model and calculates the review score.
4. **Save the outputs.** The worker writes the mask, overlay and uncertainty map to the results prefix in S3. It records the file locations, model version, score and status in DynamoDB before acknowledging the message.
5. **Retrieve and review.** The dashboard asks the API for status. After checking ownership, Lambda issues temporary download links. The Local application supports editing and saving a correction separately.

The 12-minute budget starts before `RunTask`. If the task is still running at 630 seconds, the system requests a stop to allow time for shutdown. Check the actual stop time. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.

The S3 screenshots show the prefixes `inputs/` and `predictions/` in one bucket. The diagram groups both under Amazon S3.

#### AWS Services Used

| Component | Responsibility |
|---|---|
| Cognito, API Gateway and Lambda | Authenticate reviewers, check job ownership and issue signed links. |
| DynamoDB | Store status, input version, result locations and review history by job ID. |
| Amazon S3 | Store private inputs and results separately. Keep corrections distinct from predictions. |
| Amazon SQS | Hold job notices until a worker is available and isolate repeated failures in a dead-letter queue. |
| Amazon ECS, Fargate and VPC | Run the inference container in a private subnet with outbound access to the required services. |
| GitHub Actions and Amazon ECR | Test the code, build the container and identify the approved image by digest. |
| CloudWatch | Correlate logs by job ID and track queue age, errors and processing time. |

#### Component Design and AWS Well-Architected Considerations

- **Access:** block public access to the S3 bucket. Limit the worker role to the required objects, queue and job records. Verify that a second user cannot retrieve another user’s results.
- **Recovery:** claim a job with a conditional DynamoDB update. If a worker stops, allow a replacement to take over after the claim expires. A repeated notice must not overwrite a completed result.
- **Operations:** record the image digest and model version with each run. Alert on stalled jobs and investigate failed messages before retrying them. Keep the previous worker version available for rollback.

### 4. Technical Implementation

#### Implementation Phases

1. **Prepare the data.** Split images by rover site and drive. Check for duplicate images across splits and ignore unlabeled pixels when scoring predictions.
2. **Select the model.** Compare candidates on validation data. Report mean intersection over union (mIoU), which averages the overlap between predicted and reference regions across classes. Report the big-rock score separately.
3. **Set the review rule.** Average the highest 10% of normalized, uncalibrated pixel entropy values in each model output, including padded areas. Flag a score of at least `0.5229944672944172`. Keep this rule separate from temperature-scaled confidence and freeze it before evaluation.
4. **Verify locally.** Run the CPU model and compare the mask, overlay and uncertainty files with the saved reference. Save a correction and confirm that the original prediction remains unchanged.
5. **Additional tests.** After E1.73, plan tests for invalid files, duplicate messages and worker interruption in an approved environment.

#### Technical Requirements

The candidate is **SegFormer-B0 E1** with a 256 × 256 input. The E1 configuration packages the model and dependencies in a versioned ARM64 container. Use Terraform to review infrastructure changes in Sydney (`ap-southeast-2`). Keep private model files and secrets out of Git. Confirm network access from the worker to the queue, storage, registry and logs before accepting a run.

**E1.72 evidence.** The completion record shows `SUCCEEDED` after one attempt. The container exited with code 0. The ECS task took **72.946 seconds** from creation to stop, including **31.679 seconds** from start to stop. Both intervals include work beyond inference.

On 30 December 2026, the **E1.73 On-demand** job in Sydney reached `SUCCEEDED`. All 13 files in `E1.73-results.zip` matched the SHA-256 digests in `completed.json`. [Verify the E1.73 archive in section 5.7](../5-workshop/5.7-system-integration-and-testing/)

### 5. Timeline & Milestones

The MARSTRIAGE-AI timeline follows the 12 weeks of FCAJ from **14 October to 31 December 2026**. Select a weekly topic to open its worklog. GitHub links document when the team merged changes.

| Week | Dates | Learning focus | Progress and plans |
|---|---|---|---|
| 1 | 14/10/2026 – 16/10/2026 | [Introduction to FCAJ and AWS Cloud](../1-worklog/1.1-week1/) | Identify compute, storage and networking needs for an image processing application. |
| 2 | 19/10/2026 – 23/10/2026 | [EC2, IAM and VPC Basics](../1-worklog/1.2-week2/) | Distinguish IAM permissions from network connectivity in a VPC. |
| 3 | 26/10/2026 – 30/10/2026 | [Private S3 Access and Terraform Basics](../1-worklog/1.3-week3/) | Read Terraform configuration and trace private S3 access through a gateway endpoint. |
| 4 | 02/11/2026 – 06/11/2026 | [Project Foundation and AI4MARS](../1-worklog/1.4-week4/) | Define the Mars terrain segmentation task and pair AI4MARS images with their label masks. |
| 5 | 09/11/2026 – 13/11/2026 | [Cloud Architecture and Model Requirements](../1-worklog/1.5-week5/) | Specify model inputs and outputs, with images in S3 and job status in DynamoDB. |
| 6 | 16/11/2026 – 20/11/2026 | [EC2, Fargate and Queued Inference](../1-worklog/1.6-week6/) | Compare EC2 with Fargate and examine how SQS holds jobs until a worker is available. |
| 7 | 23/11/2026 – 27/11/2026 | [E0 AWS Pipeline and Web Integration](../1-worklog/1.7-week7/) | Trace an E0 job ID from the interface through the API, Job Dispatcher and SQS to the output files. |
| 8 | 30/11/2026 – 04/12/2026 | [Frontend Delivery with S3 and CloudFront](../1-worklog/1.8-week8/) | On 30 Nov, the team merged the web demo ([#4](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/4)). The exercise explored S3 and CloudFront as a delivery option. |
| 9 | 07/12/2026 – 11/12/2026 | [CloudWatch Monitoring and Integration Checks](../1-worklog/1.9-week9/) | Compare queue and processing times in the CloudWatch exercise. On 8 Dec, the team integrated the E1 research candidate, added Linux ARM64 CPU support and hardened the container ([#7](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/7)–[#9](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/9)). |
| 10 | 14/12/2026 – 18/12/2026 | [Integration Testing, Costs and Cleanup](../1-worklog/1.10-week10/) | Testing, cost review and cleanup were planned. On 14–17 Dec, the team merged a container patch, DynamoDB and IAM configuration for E1 reviews, PNG validation and Lambda packaging ([#10](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/10)–[#13](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/13)). |
| 11 | 21/12/2026 – 25/12/2026 | [E1 Demo Preparation and AWS Infrastructure Review](../1-worklog/1.11-week11/) | Planned work includes reviewing Terraform, preparing test images and outlining a local editing demo. Completion is unconfirmed. |
| 12 | 28/12/2026 – 31/12/2026 | [E1 Application, Human Review and AWS Integration](../1-worklog/1.12-week12/) | On 28 Dec, the team completed the local E1 application and human review workflow ([#15](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/15)). On 29 Dec, it added image previews and CPU inference ([#16](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/16)). On 30 Dec, it integrated code for Cognito sign-in, Fargate inference and same-tab results ([#17](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/17)). E1.72 succeeded with 13 verified files. The team then verified 13 files from a new E1.73 On-demand job. **Handover is planned for 31 Dec.** |

**Two milestones.** E1.72 was the earlier controlled run. E1.73 used the same image and SegFormer-B0 E1 model under a distinct job ID. E1.72 timings apply only to that earlier run.

The ML team owns the model and evaluation. The AWS deployer owns the runtime configuration and cloud evidence. The frontend team verifies the browser workflow. The project lead reviews the results before authorizing a cloud trial.

### 6. Budget Estimation

The project’s [cost simulation](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#local-performance-and-cost) assumes **1,000 jobs a day for 30 days**, 30 days of retention and one Fargate task per job with 2 vCPUs and 4 GiB of memory. It models Sydney using illustrative rates. The table shows how much the estimate changes when a task takes longer to start, run and stop.

| Task lifetime | Task-hours per month | Modeled monthly subtotal (USD) |
|---|---:|---:|
| 60 seconds | 500 | $54.10 |
| 120 seconds | 1,000 | $103.10 |
| 300 seconds | 2,500 | $250.10 |

At 120 seconds, 30,000 jobs consume 1,000 task-hours. The subtotal includes compute and selected storage, request, queue, API, database, function and log ingestion charges. It excludes network infrastructure, data transfer, registry storage, authentication, idle polling and long-term logs, among other costs. These are estimates, not a bill or a verified regional quote.

Before a cloud trial, confirm regional rates in the [AWS Pricing Calculator](https://calculator.aws/), verify budget alert recipients and limit the number of test jobs. Use actual task lifetimes and billing data to calculate cost per successful job, including retries.

When On-demand is enabled, account for dispatcher Lambda duration and the observer running every minute, including idle periods.

### 7. Risk Assessment

| Risk | How the team will detect and address it |
|---|---|
| Confident errors escape review | Audit a random sample of unflagged images and report errors by terrain class. |
| Duplicate or missing outputs | Replay a notice and interrupt a test worker. Check for one complete result set per input version. |
| Results exposed to the wrong user | Test access from a second account. Reject unauthorized requests before issuing links. |
| Cloud results differ from the local baseline | Compare the same input, model digest and output files. Investigate differences before accepting the run. |
| Costs continue after testing | Check running tasks, retained versions, logs and network resources against the resource inventory. Verify charges after cleanup. |

When presenting the demo, distinguish saved AWS results, local predictions and any new run. Use a fresh job ID for each new session.

### 8. Expected Outcomes

#### Technical Improvements

**Model baseline.** E1 scored 83.11% validation mIoU, just above E0 at 83.04%. On the primary test split (`test_min3`), E1 achieved 76.97%, compared with 83.35% for DeepLabV3+. E1’s big-rock IoU was 22.88%. The proposal retains E1 for the review experiment because it won the validation comparison, while reporting the stronger test baseline.

**Review workload.** The development experiment flagged 145 of 690 images (21.01%). The queue captured 44.53% of images with at least 5% incorrect labeled pixels and 80.92% of pixels wrongly classified as big rock. More than half of the high-error images remained outside the queue. These measurements show which errors reviewers would see, not how many they corrected.

**Acceptance scope.** E1.73 On-demand confirms one AWS inference job with 13 outputs. Editing was performed separately in Local mode. Before scaling up, the team needs to assess recovery, actual costs and review effectiveness across multiple images.

#### Long-term Value

The original mask, correction and reference labels allow the team to measure whether a review policy improves the result at a fixed time budget. Future experiments can compare thresholds or replace the model without losing the review history. This prototype supports research on rover imagery, not autonomous navigation.

**Sources:** [Project and evaluation results](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#research-results) · [S3 event destinations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html) · [Model card](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/services/research_v1/inference/bundle/MODEL_CARD.md) · [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars).
