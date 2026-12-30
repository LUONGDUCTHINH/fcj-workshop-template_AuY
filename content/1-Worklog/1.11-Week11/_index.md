---
title: "Week 11 Worklog"
date: 2026-12-21
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Period:** 21/12/2026 – 25/12/2026

**Status:** Planned activities and expected outcomes, not confirmed completed.

### Week 11 Objectives:

- Study how E1 stores review data and validates input images.
- Prepare a local test scenario before reviewing AWS integration.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| Mon | **E1 infrastructure** <br> Read the Terraform configuration to identify resources dedicated to E1 and the IAM role used to access review data. | 21/12/2026 | Planned: 21/12/2026 | [PR #11](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/11) |
| Tue | **Review data** <br> Sketch how a job ID links the input image, original prediction and reviewer correction. | 22/12/2026 | Planned: 22/12/2026 | [PR #11](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/11) |
| Wed | **Input validation** <br> Review PNG validation and prepare two test cases using a valid image and a corrupted file. | 23/12/2026 | Planned: 23/12/2026 | [PR #12](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/12) |
| Thu | **Lambda packaging** <br> Study how to pin dependencies and check a Lambda package for ARM64. | 24/12/2026 | Planned: 24/12/2026 | [PR #13](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/13) |
| Fri | **Demo plan** <br> List the local demo steps from image selection through editing a region and exporting results. Separate the steps that require AWS access. | 25/12/2026 | Planned: 25/12/2026 | [PR #13](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/13) |

### Week 11 Achievements (expected):

I plan to prepare test images, a diagram linking the output files and a demo checklist. The main acceptance criterion is that a reviewer can edit a region while preserving the original prediction.

### Further reading

- [MARSTRIAGE-AI](https://github.com/LUONGDUCTHINH/marstriage-ai/)
