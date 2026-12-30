---
title: "Week 3 Worklog"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Period:** 26/10/2026 – 30/10/2026


### Week 3 Objectives:

- Trace how an EC2 instance can reach S3 from a VPC and compare that path with access from an on-premises network.
- Identify the Terraform resources and access policies behind each path.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| Mon | **EC2 to S3:** <br>&emsp; - Draw the path from an EC2 subnet to S3 through a gateway endpoint. Identify the route table associated with the subnet. | 26/10/2026 | 26/10/2026 | [S3 gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) <br> [EC2 video](https://youtu.be/eaicwmnSdCs) |
| Tue | **S3 interface endpoint:** <br>&emsp; - Compare the gateway route with an on-premises client using private DNS and an interface endpoint over a VPN. | 27/10/2026 | 27/10/2026 | [S3 PrivateLink](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html) |
| Wed | **S3 access checks:** <br>&emsp; - Draft two test cases: reading a permitted sample and requesting an object outside the allowed prefix. Check the IAM, endpoint and bucket policies for each case. | 28/10/2026 | 28/10/2026 | [Endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) <br> [S3 gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) |
| Thu | **Terraform fundamentals:** <br>&emsp; - Study Terraform concepts, providers, resources and HCL configuration | 29/10/2026 | 29/10/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Terraform course repository](https://github.com/sidpalas/devops-directive-terraform-course) |
| Fri | **Terraform plan review:** <br>&emsp; - Identify the route table, endpoint and policy changes to expect in a lab plan. Separate local validation from changes to AWS resources. | 30/10/2026 | 30/10/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Terraform course repository](https://github.com/sidpalas/devops-directive-terraform-course) |

### Week 3 Achievements:

Reading Terraform helped me trace the subnet route table and understand how traffic reaches S3 through a gateway endpoint.

- I could explain why a gateway endpoint works for a client in the VPC but not directly for an on-premises client.
- I learned to check routing and permissions separately when an S3 read fails.
- I distinguished a Terraform configuration check from a deployment.

### Learning video

**Complete Terraform Course — From Beginner to Pro (DevOps Directive)** — Terraform introduction, setup and basics.

{{< youtube 7xngnjfIlK4 >}}
