---
title: "Week 4 Worklog"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Period:** 02/11/2026 – 06/11/2026


### Week 4 Objectives:

- Establish the project scope and understand its research objectives.
- Relate reproducible data and repository organization to later cloud deployment.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| Mon | **Terraform state and configuration:** <br>&emsp; - Review Terraform state, variables and outputs <br>&emsp; - consider how to separate development configuration from source code | 02/11/2026 | 02/11/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) |
| Tue | **Project scope and architecture:** <br>&emsp; - Plan the project around terrain segmentation, uncertainty and human review <br>&emsp; - discuss service responsibilities | 03/11/2026 | 03/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| Wed | **Project foundation and AI4MARS:** <br>&emsp; - Review the initial project foundation and pinned AI4MARS data loader committed on 11 November | 04/11/2026 | 04/11/2026 | [Project foundation](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/69ead1b7dcf894f88905be07dfef9cfc7c76af81) <br> [Pinned AI4MARS loader](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/ba490880390752e7060b55bbfac5c921c3481aab) |
| Thu | **Terrain classes and data:** <br>&emsp; - Study the four terrain categories, input imagery and the importance of consistent dataset versions | 05/11/2026 | 05/11/2026 | [Pinned AI4MARS loader](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/ba490880390752e7060b55bbfac5c921c3481aab) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| Fri | **Repository and requirements:** <br>&emsp; - Review the repository layout and identify initial infrastructure, model and API requirements | 06/11/2026 | 06/11/2026 | [Video 3](https://youtu.be/OGYEXGy8ca4) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Week 4 Achievements:

AI4MARS showed me why each source image needs a matching label mask. On S3, I would use a shared image ID to retrieve the pair.

- The team established the GitHub project foundation and added the pinned AI4MARS loader on 11 November.
- Understood the distinction between input imagery, segmentation masks and model metadata.
- Connected reproducibility and configuration management with the proposed cloud architecture.

### Learning video

**Complete Terraform Course — From Beginner to Pro (DevOps Directive)** — State, variables and outputs.

{{< youtube 7xngnjfIlK4 >}}
