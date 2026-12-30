---
title: "Week 5 Worklog"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Period:** 09/11/2026 – 13/11/2026


### Week 5 Objectives:

- Understand how model inference influences AWS infrastructure requirements.
- Develop familiarity with secure storage, runtime configuration and service integration.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| Mon | **Segmentation and preprocessing:** <br>&emsp; - Review the project’s segmentation goal and the four terrain classes <br>&emsp; - consider why preprocessing must be consistent | 09/11/2026 | 09/11/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| Tue | **Model runtime requirements:** <br>&emsp; - Study the difference between model training and inference <br>&emsp; - identify CPU, memory and artifact requirements | 10/11/2026 | 10/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| Wed | **Secure S3 storage:** <br>&emsp; - Explore secure S3 storage for inputs, model versions and prediction results | 11/11/2026 | 11/11/2026 | [Video 3](https://youtu.be/OGYEXGy8ca4) |
| Thu | **DynamoDB job state:** <br>&emsp; - Review DynamoDB job-state concepts, versioning and the separation of binary artifacts from metadata | 12/11/2026 | 12/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 3](https://youtu.be/OGYEXGy8ca4) |
| Fri | **Terraform resource design:** <br>&emsp; - Study Terraform configuration organization, resource dependencies and outputs <br>&emsp; - relate them to proposed AWS resources | 13/11/2026 | 13/11/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Terraform course repository](https://github.com/sidpalas/devops-directive-terraform-course) |

### Week 5 Achievements:

I learned why MARSTRIAGE-AI separates images in S3 from job records in DynamoDB. The dashboard only needs a job ID to check progress.

- Connected model inference needs with cloud compute and storage requirements.
- Understood why job state and large image artifacts are stored separately.
- Developed a proposed infrastructure design to support the team’s next integration milestone.

### Learning video

**AWS Explained: The Most Important AWS Services To Know (Be A Better Dev)** — Storage, databases and application architecture.

{{< youtube OGYEXGy8ca4 >}}
