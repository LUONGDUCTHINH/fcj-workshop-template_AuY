---
title: "Week 12 Worklog"
date: 2026-12-28
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Period:** 28/12/2026 – 31/12/2026

**Status:** Code integrated and E1.72 and E1.73 On-demand results verified on 30 December. Handover planned for 31 December.

### Week 12 Objectives:

- Trace image analysis and review in the local application.
- Trace an On-demand submission from sign-in to output verification and ECS status checks.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| Mon | **Human review** <br> The team completed the local E1 application. Reviewers can compare an image with its segmentation mask, edit a region and export both masks and the review history. | 28/12/2026 | 28/12/2026 | [PR #15](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/15) |
| Tue | **CPU analysis** <br> The team added image previews and CPU inference on localhost. The demo distinguishes local analysis from the AWS workflow that requires access checks. | 29/12/2026 | 29/12/2026 | [PR #16](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/16) |
| Wed | **AWS integration** <br> The team integrated code for Cognito sign-in, Fargate inference and a results viewer that opens in the same browser tab. The Sydney E1.72 job succeeded in one attempt. All 13 SHA-256 digests matched. With E1.73 On-demand, the team checked a new job and verified all 13 files. | 30/12/2026 | 30/12/2026 | [PR #17](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/17) · [Workshop 5.7](../../5-workshop/5.7-system-integration-and-testing/) |
| Thu | **Demo handover** <br> Plan to assemble launch instructions, sample outputs and a list of outstanding AWS checks for handover. | 31/12/2026 | Planned: 31/12/2026 | [PR #17](https://github.com/LUONGDUCTHINH/marstriage-ai/pull/17) |

### Week 12 Achievements:

E1 helped me understand why the original and corrected masks need separate files. When revisiting a region, reviewers can tell which labels came from the model and which they changed.

**E1.72** · The ECS task took **72.946 seconds** from creation to stop, including **31.679 seconds** from start to stop. I learned to distinguish task lifetime from model inference time and to verify each file before handover.

On 30 December 2026, the **E1.73 On-demand** job in Sydney reached `SUCCEEDED`. All 13 files in `E1.73-results.zip` matched the SHA-256 digests in `completed.json`. I learned to distinguish the shared daily quota of ten jobs from the 12-minute budget per job. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.

### Further reading

- [MARSTRIAGE-AI](https://github.com/LUONGDUCTHINH/marstriage-ai/)
