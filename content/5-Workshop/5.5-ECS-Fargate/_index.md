---
title: "Deploy AI Inference with Amazon ECS and AWS Fargate"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/5-workshop/5.5-configure-cloudfront/"]
---

### 1. Verify the release

1. Identify model `segformer-b0-e1-20261201`. Distinguish the private model bundle from the two Lambda ZIPs in 5.3.
2. Locate the approved worker image in ECR. Match its digest to the deployment configuration and inspect the scan for that digest. A tag alone cannot identify the release reliably.
3. Compare the task definition in `integration/worker.tf` with the table. Check the execution role for image pulls and logging, and the task role for data access.

![The marstriage-ai/dev/inference ECR repository lists the 385.56 MB SegFormer-B0 E1 RC8 image.](../../images/5-Workshop/console/ecr-images.jpg)

*The marstriage-ai/dev/inference ECR repository lists the 385.56 MB SegFormer-B0 E1 RC8 image.*

| Setting | Reference value |
|---|---|
| Runtime | AWS Fargate · Linux/ARM64 |
| CPU | 2048 units (2 vCPU) |
| RAM | 4096 MiB (4 GiB) |
| Network | awsvpc |

![E1 worker revision 1 uses Fargate, Linux/ARM64, awsvpc networking, 2 vCPUs and 4 GiB of memory.](../../images/5-Workshop/console/ecs-definition.jpg)

*E1 worker revision 1 uses Fargate, Linux/ARM64, awsvpc networking, 2 vCPUs and 4 GiB of memory.*

![The worker Image field pins a SHA-256 digest. Open the RC8 details in ECR to compare the full digest.](../../images/5-Workshop/console/worker-image.jpg)

*The worker Image field pins a SHA-256 digest. Open the RC8 details in ECR to compare the full digest.*

### 2. Follow one task

1. Check worker subnet connectivity to ECR, S3, SQS, DynamoDB and CloudWatch Logs. If the task stops before starting, inspect its stop reason and image pull permissions.
2. In E1.73 On-demand, let the dispatcher call `RunTask`. Avoid launching an extra copy manually. Follow ECS from PENDING through RUNNING to STOPPED.
3. Compare container exit code, application state and S3 results. The worker reads the ID from SQS, loads the image, runs inference and saves outputs. Confirm success only when the record says `SUCCEEDED` and the files match as in 5.7.

The 12-minute budget starts before `RunTask`. If the task is still running at 630 seconds, the system requests a stop to allow time for shutdown. Check the actual stop time. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.

**E1.72 background references**

- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
- [services/research_v1/inference/queue_worker.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/queue_worker.py)
