---
title: "System Integration and Testing"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

![Proposed image-processing workflow](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

[View full size](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

*The work queue is Amazon SQS. Amazon S3 stores the input image and results.*

### 1. Frontend and API Connectivity

<!-- Identify the mode, input, expected response and observed job ID. Keep signed links private. -->

### 2. Prediction and Human Review

<!-- Compare expected and observed mask, overlay and uncertainty map. Add correction and export evidence for the same input. -->

### 3. CloudWatch Log Verification

<!-- Correlate one job across DynamoDB, S3 and logs. Use consistent aliases. Record pass or fail only after an authorized trial. -->

<!-- Checklist 5.7 in document order (private references, redact before use): 01:image6. -->
