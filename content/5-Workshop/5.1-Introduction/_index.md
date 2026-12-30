---
title: "Introduction"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### From image to review decision

1. Pick a region where soil, bedrock, sand or big rock is difficult to distinguish. These are the four AI4MARS terrain classes.
2. Inspect the 256 × 256 color mask produced by SegFormer-B0 E1. Each color represents a class. Check boundaries against the overlay.
3. Compare the region with the entropy map. High entropy indicates uncertainty between classes. Inspect the image as well, since a confident prediction can be wrong.
4. In Local mode, save the correction separately for comparison. The review score helps prioritize images for inspection.

![AWS job flow](../../images/2-Proposal/job-flow-en.svg)

**Trace the diagram.** Follow two paths. The browser uploads image bytes to S3. The API records state in DynamoDB, and the dispatcher queues a job ID through SQS and starts a Fargate worker. Use one anonymized job ID throughout the exercise.

**E1.73 On-demand** processes one image per request and one job at a time. The environment shares ten admissions per day, resetting at midnight in Vietnam (UTC+7). Admission after S3 validation consumes a slot in the daily quota even if inference later fails. The 12-minute budget starts before `RunTask`. If the task is still running at 630 seconds, the system requests a stop to allow time for shutdown. Check the actual stop time.

**E1.72 background references**

- [README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/README.md)
- [services/research_v1/inference/bundle/MODEL_CARD.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/bundle/MODEL_CARD.md)
