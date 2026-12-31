---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# The Software Factory: What It Means for the Next Generation

**19 December 2026 · 09:00–12:00 · AWS office, Bitexco Financial Tower, Ho Chi Minh City**

### Following a change from request to release

At a workshop hosted by DurrowJones and AWS FCAJ, DurrowJones CEO Anurag (Anu) Chawla and AI Engineering Lead Nguyen Hoai Nhan introduced the *software factory* model. I found it easiest to follow by tracing one small change through the development process.

1. **Define the task.** The engineer describes the expected behavior, selects relevant code and sets boundaries for the agent.
2. **Coordinate the work.** When several agents collaborate, each handoff should include the result and the assumptions behind it.
3. **Verify the change.** A reviewer checks the diff, examines test results and considers the maintenance cost before approving a release.
4. **Follow up.** Feedback after deployment can expose cases the test suite missed.

### An acceptance test for MarsTriage AI

Suppose I ask an agent to change how the dashboard displays an image job. I would give it two cases. While the worker is running, the user should see that results are pending. If the worker stops before writing all the files, the dashboard should avoid reporting the job as complete.

Writing those cases forces me to understand the relationship between the worker, storage and the dashboard. That is the skill I want to keep developing as I use AI to write code.

![The Software Factory workshop](../../images/4-EventParticipated/event-3.png)
