---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

#### Overview

Follow one Mars terrain image through **MARSTRIAGE-AI**. Inspect a segmentation mask, locate uncertain predictions and edit a region locally.

**Choose a path**

- **Prepared model workstation:** follow 5.2 and 5.7 to run CPU inference and export an edit without an AWS account.
- **Source code only:** inspect the configuration in 5.3–5.6 and work through the E1.73 results in 5.7–5.8. Use the prebuilt offline demo if supplied.
- **AWS On-demand:** sign in with Cognito on the configured E1.73 interface, submit one image and follow section 5.7.

**E1.73 On-demand** processes one image per request and one job at a time. The environment shares ten admissions per day, resetting at midnight in Vietnam (UTC+7). Admission after S3 validation consumes a slot in the daily quota even if inference later fails.

On 30 December 2026, the **E1.73 On-demand** job in Sydney reached `SUCCEEDED`. All 13 files in `E1.73-results.zip` matched the SHA-256 digests in `completed.json`. E1.72 is retained as an earlier test milestone.

#### Contents

1. [Introduction](5.1-introduction/)
2. [Environment and Resource Preparation](5.2-environment-and-resource-preparation/)
3. [Deploy the Backend with AWS Lambda and API Gateway](5.3-lambda-api-gateway/)
4. [Configure Amazon S3 and Amazon SQS](5.4-s3-sqs/)
5. [Deploy AI Inference with Amazon ECS and AWS Fargate](5.5-ecs-fargate/)
6. [Configure Amazon CloudWatch Monitoring](5.6-configure-cloudwatch/)
7. [System Integration and Testing](5.7-system-integration-and-testing/)
8. [Cleanup and Cost Management](5.8-cleanup-and-cost-management/)
