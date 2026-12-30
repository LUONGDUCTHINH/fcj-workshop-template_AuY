---
title: "Week 2 Worklog"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Period:** 19/10/2026 – 23/10/2026


### Week 2 Objectives:

- Identify the settings needed to prepare an EC2 instance for a workshop.
- Distinguish network access from the permissions an application needs to read an S3 object.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| Mon | **EC2 launch settings:** <br>&emsp; - Follow the EC2 example and list the AMI, instance type and storage choices for a small lab. | 19/10/2026 | 19/10/2026 | [EC2 video](https://youtu.be/eaicwmnSdCs) <br> [EC2 lab](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) |
| Tue | **Region and subnet:** <br>&emsp; - Locate the Region, Availability Zone and subnet settings in the launch wizard. Sketch where the instance sits in the VPC. | 20/10/2026 | 20/10/2026 | [EC2 lab](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) <br> [VPC basics](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) |
| Wed | **IAM role for EC2:** <br>&emsp; - Identify which permissions a lab instance needs to read a sample image without storing access keys on the host. | 21/10/2026 | 21/10/2026 | [Roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) |
| Thu | **Security groups:** <br>&emsp; - Compare the inbound rule for an approved client with the outbound HTTPS traffic needed to reach S3. | 22/10/2026 | 22/10/2026 | [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) <br> [EC2 video](https://youtu.be/eaicwmnSdCs) |
| Fri | **Lab costs and cleanup:** <br>&emsp; - Review the difference between stopping and terminating a lab instance. List any volumes and public IP addresses to check afterward. | 23/10/2026 | 23/10/2026 | [EC2 lab](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) <br> [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |

### Week 2 Achievements:

I learned to ask two questions when an EC2 instance cannot reach a resource. Does the VPC provide a network path? Does the instance role allow the operation?

- I could explain why allowing HTTPS traffic does not grant permission to read a private S3 object.
- I identified the instance, storage and network settings to check before and after an EC2 exercise.

### Learning video

**AWS Certified Cloud Practitioner Certification Course 2026 (freeCodeCamp.org)** — Global infrastructure, identity, networking and responsibility.

{{< youtube 7HKot-brXFE >}}

**Amazon EC2** — Instance setup, access and cleanup.

{{< youtube eaicwmnSdCs >}}
