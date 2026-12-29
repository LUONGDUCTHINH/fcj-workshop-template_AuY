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

MarsTriage AI is a proposed group project combining computer vision, AWS infrastructure and trustworthy AI. It aims to analyze Mars rover images using semantic segmentation, quantify prediction uncertainty and flag difficult cases for human review. A dashboard will display terrain predictions, uncertainty maps, review recommendations and processing evidence.

The initial study will use approximately 1,000–2,000 images from NASA’s AI4MARS dataset. The team can already run inference and review predictions locally. The S3, SQS and ECS workflow below is the proposed AWS design. An end-to-end cloud test is still pending.

### 2. Problem Statement

#### What's the Problem?

Terrain segmentation models can identify soil, bedrock, sand and large rocks, but challenging images, occlusions and changes in visual conditions may lead to unstable predictions. A system that shows only the final segmentation can hide uncertainty and encourage overconfidence.

#### The Solution

MarsTriage AI will generate a segmentation mask, an uncertainty map and an explainable recommendation to accept the prediction or request human review. Review records will remain separate from the dataset's original ground-truth labels.

The main research question is: **Can uncertainty-aware review reduce errors among automatically accepted predictions without sending too many images for human review?**

#### Benefits and Return on Investment

The proposed workflow can help reviewers prioritize difficult images, improve traceability and measure the trade-off between prediction quality and review workload. It also provides practical experience with AWS-based computer vision and reproducible engineering. Financial ROI is not quantified in the initial proposal; it will depend on observed processing costs and review effort.

### 3. Solution Architecture

A reviewer can submit a Mars rover image, close the page and return later to see the prediction. The browser uses the API to create and track the job, but it sends the image directly to Amazon S3. An Amazon ECS worker in a private subnet runs the model independently of the browser session.

**Proposed AWS architecture**

![AWS solution for MarsTriage AI. API Gateway and Lambda manage jobs in DynamoDB. An S3 upload enters SQS, and an ECS worker in a private subnet writes results to S3.](../images/2-Proposal/mars-triage-aws-architecture.webp)

[Open the full-size architecture diagram](../images/2-Proposal/mars-triage-aws-architecture.webp)

*Top: job requests and status. Middle: image upload, queue and inference. Bottom: container delivery and monitoring.*

#### End-to-End Workflow

1. **Create a job.** The dashboard calls `POST /jobs` through Amazon API Gateway. AWS Lambda checks the caller’s access, creates a `PENDING_UPLOAD` record in Amazon DynamoDB and returns a job ID and a short-lived upload URL.
2. **Upload the image.** The browser uploads the image directly to the assigned key in the input S3 bucket. An object creation notification sends the bucket, key and object version to Amazon SQS. Only input uploads can start processing.
3. **Run inference.** A worker running on Amazon Elastic Container Service (ECS) polls SQS, checks that the upload matches the job and conditionally sets its status to `PROCESSING`. It reads the image from S3, validates it and runs the terrain segmentation model. A duplicate notification for a completed job does not trigger another prediction.
4. **Save the result.** The worker writes the mask, overlay and uncertainty map to the results bucket. It records the file locations, model version and uncertainty score in DynamoDB, then deletes the SQS message. If the score meets or exceeds the threshold chosen on the validation set, the job moves to `REVIEW_REQUIRED`. Otherwise, it moves to `SUCCEEDED`.
5. **Review the prediction.** The dashboard calls `GET /jobs/{id}`. Lambda verifies ownership and returns the status and signed result links when the files are ready. A reviewer can inspect uncertain regions and save a correction separately from the original prediction and dataset labels.

**Failure handling.** The proposed design uses one SQS work queue and a separate dead-letter queue for repeated failures. The worker marks invalid files as `FAILED` and removes their messages. Temporary errors allow another attempt after the visibility timeout. If the message reaches the dead-letter queue, a recovery process marks the unfinished job as `FAILED` and alerts the team.

#### AWS Services Used

| Component | Role in the proposed solution |
|---|---|
| Amazon API Gateway and AWS Lambda | Handle job requests, check access and issue short-lived S3 links. |
| Amazon DynamoDB | Track the owner, job status, model version, result locations and review decisions. |
| Amazon S3 | Keep uploaded images and generated results in separate private buckets. |
| Amazon SQS | Buffer upload notifications so a burst of images can wait for available workers. |
| Amazon ECS and Amazon VPC | Run the inference container in a private subnet without a public IP address. |
| GitHub Actions and Amazon ECR | Build a container image from a reviewed commit and store it in ECR so ECS can pull the approved version. |
| Amazon CloudWatch | Collect worker logs and alert the team when jobs stall or fail repeatedly. |

#### Component Design and AWS Well-Architected Considerations

- **Access:** Lambda checks job ownership before issuing a link. The worker can read input images and write results but cannot make either bucket public.
- **Reliability:** use the job ID and object version to identify each upload. A worker claims the job with a conditional DynamoDB update. If it stops before saving results, another worker can take over once the claim expires.
- **Networking:** keep the worker in the private subnet. Provide outbound access to storage, queues, the container registry and logging through VPC endpoints or a NAT gateway.
- **Compute and cost:** Amazon ECS manages the worker. For the first benchmark, use AWS Fargate as in the [project design](https://github.com/LUONGDUCTHINH/marstriage-ai#system-architecture). Amazon EC2 is an alternative for hosting ECS tasks, not a second inference stage.
- **Operations:** link each job ID to its container version and logs. Track queue age, processing time, failure rate and the share of images sent for review.

**Architecture references:** [S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html) · [SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) · [ECS compute options](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-configuration.html).

### 4. Technical Implementation

#### Implementation Phases

1. Audit the NASA AI4MARS dataset, check licensing and select a labeled subset.
2. Prepare image/mask pairs and separate training, validation and held-out test data.
3. Train a segmentation baseline, evaluate it and calibrate review thresholds on the validation set.
4. Connect the job API to DynamoDB, configure S3 upload notifications for SQS and run the ECS worker against a test image.
5. Build the dashboard and establish CI checks, container packaging and deployment instructions.
6. Test a valid image, an invalid file, a duplicate notification and a worker interruption. Record timings, capture the dashboard and CloudWatch logs, and document cleanup.

#### Technical Requirements

- **Data:** approximately 1,000–2,000 initial images; prioritize one rover and well-labeled samples. Ignore unlabeled pixels appropriately during evaluation.
- **Model:** semantic segmentation baseline, pixel-level uncertainty and a review gate. AI4MARS does not provide a ready-made human-review label.
- **Evaluation:** per-class IoU, mIoU, precision/recall and confusion matrix; rejection rate, calibration and residual errors among accepted predictions. Keep the test set independent of threshold selection.
- **Cloud & security:** private S3, presigned upload, IAM least privilege, no hard-coded credentials and monitored job execution.
- **DevOps:** GitHub Actions for lint, pytest and Docker build; version container images by commit SHA in ECR. The planned CD process uses approval, smoke tests and rollback; Terraform or AWS CDK and OIDC-based IAM access are proposed.
- **MVP scope:** dataset audit, segmentation, uncertainty scoring, AWS inference, dashboard, CloudWatch, CI, ECR image and demo. Full human-review queue, risk–coverage analysis, extended calibration, automated CD and Bedrock are stretch goals.
- **Out of scope:** real rover navigation, real-time video, continuous retraining, production SLA and immediate support for all rovers.

### 5. Timeline & Milestones

The original proposal planned the following milestones:

| Planned period (2026) | Deliverable |
|---|---|
| 6–12 November | Dataset audit, proposal, architecture and AWS scope. |
| 13–22 November | Segmentation baseline, evaluation and uncertainty scoring. |
| 23 November–2 December | S3 uploads, SQS notifications, ECS inference, ECR and CloudWatch monitoring. |
| 3–9 December | Dashboard, CI/CD, smoke tests, benchmarks and cost review. |
| 10–15 December | Demo, screenshots, workshop guide, cleanup and report. |

These are planned dates from the initial proposal, not verified completion dates.

### 6. Budget Estimation

The original proposal did not supply a confirmed region, traffic estimate or AWS Pricing Calculator total. The team will establish a maximum budget and calculate costs for the selected configuration before deployment.

| Cost category | Planned estimation basis |
|---|---|
| S3 | Image and result storage, requests and data transfer. |
| API Gateway and Lambda | API volume, function memory and execution duration. |
| SQS | Messages sent, received, retried and deleted, including empty polls and dead-letter queue requests. |
| VPC | VPC endpoints or NAT and data processing, if required. |
| ECS worker | Estimate Fargate vCPU and memory over the full task lifetime, including idle time. If using EC2 instead, count instance hours and storage. |
| DynamoDB | Job and review records, read/write requests and storage. |
| ECR and CloudWatch | Image storage, logs, metrics and retention. |
| Bedrock (optional) | Model requests or tokens only if enabled. |
| **Estimated monthly total** | **Pending AWS Pricing Calculator estimate.** |

Use on-demand inference, limited dataset uploads, retention policies and budget monitoring to control costs. Actual costs will be recorded during testing; an estimate is not a billing result.

[AWS Pricing Calculator](https://calculator.aws/)

### 7. Risk Assessment

| Risk | Mitigation |
|---|---|
| Limited data quality or invalid labels | Audit the dataset, retain clean splits and ignore unlabeled pixels. |
| Overconfident predictions | Calibrate the review threshold and compare accepted errors against held-out data. |
| Excess human-review workload | Measure rejection rate and the quality–coverage trade-off. |
| Duplicate notifications or interrupted inference | Check the job ID and object version, retry temporary failures and alert on messages in the dead-letter queue. |
| Unauthorized data access | Restrict IAM permissions, keep S3 private and avoid long-lived credentials. |
| Cost overruns | Confirm the budget, monitor service usage and clean up unused resources. |
| Time and scope creep | Prioritize the MVP; defer optional Bedrock, advanced evaluation and expanded review features. |

**Contingency:** if AWS testing remains on hold, demonstrate the local CPU workflow and report its measurements separately. Verify the queue, private networking and result retrieval in AWS before reporting a successful cloud run.

### 8. Expected Outcomes

#### Technical Improvements

- A reproducible segmentation baseline evaluated on an independent test set.
- An uncertainty-aware recommendation for automatic acceptance or human review.
- An AWS demonstration that traces one job ID from upload to the dashboard, with the result files, DynamoDB status and CloudWatch logs as evidence.
- A documented deployment, validation and cleanup procedure with CI and versioned containers.

#### Long-term Value

The project will establish a foundation for investigating model reliability, comparing review strategies and expanding to additional rover imagery. It will also produce reusable cloud engineering and workshop materials. The proposed system is a research demonstration, not a rover-navigation or safety-certified system.

**Dataset source:** [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars). The original proposal notes approximately 35,000 images and 326,000 crowd-sourced labels; verify the chosen release and license before use.
