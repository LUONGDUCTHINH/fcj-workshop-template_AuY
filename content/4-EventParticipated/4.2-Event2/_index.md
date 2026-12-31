---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Cloud Ops: Enterprise in Action

**12 December 2026 · Starts at 09:00 · Level 26, Bitexco Financial Tower, Ho Chi Minh City**

### When a release goes wrong

Khiem, Luc, Khang and Hao encouraged me to think through a release from the perspective of the engineer on call. If errors spike as soon as a feature goes live, how can the team limit the impact while investigating?

| Stage | What I would prepare |
|---|---|
| Before release | Review dependency risks and check resource limits. |
| During rollout | Use a feature flag to control exposure and watch for new errors. |
| During recovery | Follow a rehearsed procedure and verify service health before choosing steps to automate. |

### Reading a network diagram during an outage

VPC Peering gives two VPCs a direct connection. As the network grows, keeping track of each pair gets harder. AWS Transit Gateway provides a central place to manage those connections. The discussion of Availability Zone failures gave me a useful way to read a network diagram. Which paths would still carry traffic if one zone went offline?

### Checking the image queue

For MarsTriage AI, I would look up the same job ID in two places. CloudWatch logs show how far the worker got, while DynamoDB holds the status available to the dashboard. Even if the SQS queue is empty, I would still check the output files in S3 before reporting success.

![Five attendees at Cloud Ops](../../images/4-EventParticipated/cloudops-group.png)
