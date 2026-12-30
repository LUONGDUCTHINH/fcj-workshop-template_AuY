---
title: "Sharing and Feedback"
date: 2026-12-30
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

> During my **First Cloud AI Journey (FCAJ)** internship from **14 October to 31 December 2026**, I studied AWS Cloud and worked with my team on **MARSTRIAGE-AI**. What stayed with me was how a simple question about where to store an image led to decisions about access, processing and review.

### Overall Evaluation

**1. Working Environment**  
I liked being able to study independently and then bring questions to the team. When I was learning about S3, looking at a Mars terrain image and its output files together made it easier to understand how to organize the data.

**2. Support from Mentor / Team Admin**  
I appreciated how my mentor encouraged me to investigate a question first. The materials shared by the admin team helped me retrace my steps and explain what I had tried and where I was stuck.

**3. Relevance of Work to Academic Major**  
The project brought together programming, databases and networking. Following how a user retrieves a result by job ID helped me understand why the team proposed storing images in S3 and tracking job status in DynamoDB.

**4. Learning & Skill Development Opportunities**  
My biggest gain was learning to check architecture diagrams against code. Tracing the Job Dispatcher showed me that an SQS message only needs the job ID and the message schema version. The image stays in S3.

**5. Company Culture & Team Spirit**  
I enjoyed reviewing segmentation results together and discussing what reviewers need to see on screen. Hearing from teammates working on the model and the interface helped me understand why original predictions and corrections should be kept separately.

**6. Internship Policies / Benefits**  
For me, the most useful benefits were access to learning materials and AWS community sessions. I could revisit the IAM and VPC lessons when specific questions came up during the project.

---

### Additional Questions
- What did you find **most satisfying** during your internship?

  My favorite moment was viewing a segmentation result locally, comparing it with the source image and seeing how a reviewer could correct a region. That made the value of keeping an edit history clear to me.

- What do you think the company **should improve** for future interns?

  I would like FCAJ to provide a checklist before each lab covering required AWS permissions, estimated costs and resources to delete afterward.

- If recommending to a friend, would you **suggest they intern here**? Why or why not?

  Yes. I would recommend FCAJ to friends who want to learn AWS through a team project, especially those curious about how AI predictions reach users.


---

### Suggestions & Expectations
- Do you have any suggestions to improve the internship experience?

  I suggest a midterm architecture review. Each team could walk through one job, trace the data flow and get mentor feedback on how to handle a failure at one step.

- Would you like to continue this program in the future?

  Yes. If I could continue, I would like to use CloudWatch to compare time spent waiting in SQS with inference time on Fargate once the team has approval to test on AWS.

- Any other comments (free sharing):

  I’m grateful to my mentor, the FCAJ team and my MARSTRIAGE-AI teammates. I hope future teams also get a chance to share which design decisions they revisited after testing and why.
