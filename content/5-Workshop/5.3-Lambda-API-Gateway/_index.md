---
title: "Deploy the Backend with AWS Lambda and API Gateway"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/5-workshop/5.3-deploy-backend-ec2/"]
---

### 1. Check the three Lambda functions

1. In Lambda, filter by `marstriage-ai-e1-dev-`. Identify the API (`review-api`), dispatcher (`dispatcher`) and observer (`deadline`).
2. In `lambda.tf`, compare each ZIP, digest, role and function configuration with the approved release. Locate the job and review tables in the DynamoDB configuration.
3. Repeat the checks in 5.2 after any configuration change. The operator reviews the E1 Terraform plan before deployment. Stop if the plan replaces data tables or affects E0.

### 2. Trace a request

1. Open `integration/web.tf`. Locate the HTTP API, Lambda integration and JWT authorizer. Match issuer and audience to Cognito and check CORS against the frontend origin.
2. Locate the four On-demand routes below in the API configuration. Review routes belong to a separate part of the E1 design.
3. Sign in with Cognito PKCE. On submission, the browser generates a fresh ID starting with `e173`. Check the response for a temporary upload URL.

```text
POST /web/jobs
POST /web/jobs/{job_id}/complete-upload
GET  /web/jobs/{job_id}
GET  /web/jobs/{job_id}/results
```

Upload to S3 between the two POST requests. For authentication failures, check session validity and permissions before retrying. Keep tokens and signed URLs out of reports.

![JWT-protected API routes](../../images/5-Workshop/api-authorization.png)

**E1.72 background references**

- [services/research_v1/packaging/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/packaging/README.md)
- [infra/aws-e1/lambda.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/lambda.tf)
- [infra/aws-e1/integration/web.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/web.tf)
