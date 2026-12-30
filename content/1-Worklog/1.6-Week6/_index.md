---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Period:** 16/11/2026 – 20/11/2026


### Week 6 Objectives:

- Understand container-based inference and asynchronous job processing.
- Study how AWS services coordinate an inference job without blocking the client.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| Mon | **Container images and ECR:** <br>&emsp; - Study container images and the role of ECR as an image repository | 16/11/2026 | 16/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 2](https://youtu.be/JIbIYCM48to) |
| Tue | **EC2 or Fargate?:** <br>&emsp; - Compare managing an EC2 host with running a CPU inference task on ECS Fargate. Identify where each option defines CPU, memory and network access. | 17/11/2026 | 17/11/2026 | [EC2 video](https://youtu.be/eaicwmnSdCs) <br> [ECS compute](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_types.html) |
| Wed | **SQS queue and retries:** <br>&emsp; - Study SQS message queues, visibility timeouts, retries and dead-letter queues | 18/11/2026 | 18/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 3](https://youtu.be/OGYEXGy8ca4) |
| Thu | **Asynchronous job workflow:** <br>&emsp; - Map the planned job flow from image upload and queue dispatch to ECS processing and S3 results | 19/11/2026 | 19/11/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| Fri | **Terraform and IAM boundaries:** <br>&emsp; - Review Terraform organization and IAM role separation for storage, queue and compute resources | 20/11/2026 | 20/11/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Terraform course repository](https://github.com/sidpalas/devops-directive-terraform-course) |

### Week 6 Achievements:

Comparing EC2 with Fargate made me consider the gaps between uploads. SQS can hold jobs while a worker is unavailable.

- I could explain who manages the host on EC2 and on Fargate, and how an ECS task uses an image from ECR.
- Mapped the proposed asynchronous job lifecycle and failure-handling considerations.
- Established a foundation for interpreting the E0 integration in the following week.

### Learning video

**AWS Explained: The Most Important AWS Services To Know (Be A Better Dev)** — Compute, containers and application coordination.

{{< youtube OGYEXGy8ca4 >}}
