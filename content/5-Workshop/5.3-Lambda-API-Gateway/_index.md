---
title: "Deploy the Backend with AWS Lambda and API Gateway"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/5-workshop/5.3-deploy-backend-ec2/"]
---

**Jump to section** [5.3.1](#part-5-3-1) · [5.3.2](#part-5-3-2) · [5.3.3](#part-5-3-3) · [5.3.4](#part-5-3-4) · [5.3.5](#part-5-3-5) · [5.3.6](#part-5-3-6)

## 5.3.1 What should stay in the HTTP request? {#part-5-3-1}

Imagine a user submitting a 6 MiB image and refreshing the page while the model starts. Keeping the connection open couples the user experience to container startup. Instead, the API returns an identifier. Each later read retrieves the latest saved state. The file travels directly to S3, so the Lambda invocation handling the request does not have to relay every pixel.

API Gateway matches a method and path, verifies a token and invokes Lambda. Lambda executes the selected handler. An EC2 web server could implement the same contract, but the team would manage its runtime, capacity and updates between requests. E1 delegates those duties for the API while retaining control of the inference image.

## 5.3.2 Cognito and the owner check {#part-5-3-2}

![Authentication and API](../../images/5-Workshop/guides/03-en.svg)

*Figure 3. A valid token still needs an owner check. Red marks denial. The signed URL applies to the upload only.*

1. In Cognito, locate the **User Pool** for this environment. It identifies the user directory and token issuer. Open the **App Client** used by the browser and compare its callback URL with the actual origin, port and path. A different port can interrupt the return from sign-in.
2. With PKCE the browser creates a verifier, sends a derived challenge and later presents the verifier when exchanging the authorization code. The application keeps tokens in memory. Use the interface to sign in and keep the tab open during the exercise.
3. Compare the JWT authorizer's issuer and audience with the pool and client. The application then checks the authenticated owner against the configured digest. A valid account can still receive `403`. Knowing an ID alone grants no access to its results.

## 5.3.3 Deploy and verify the three handlers {#part-5-3-3}

1. In Lambda, filter by `marstriage-ai-e1-dev-`. Identify the API (`review-api`), dispatcher (`dispatcher`) and observer (`deadline`).
2. In `lambda.tf`, compare each ZIP, digest, role and function configuration with the approved release. Locate the job and review tables in the DynamoDB configuration.
3. Repeat the checks in 5.2 after any configuration change. The operator reviews the E1 Terraform plan before deployment. Stop if the plan replaces data tables or affects E0.

| Function | Configuration to compare | Evidence after execution |
|---|---|---|
| Review API | 512 MiB, 30 s. Reads identity, checks S3 metadata and requests dispatch. | A job ID and a pinned input version. |
| Dispatcher | 256 MiB, 900 s in active E1.73. Sends the ID and starts the task. | A matching ECS task and a final control phase. |
| Deadline | 128 MiB, 180 s per invocation. Checks the execution independently on a schedule. | A heartbeat tied to the current reservation. |

Read `lambda.tf` together with `activation/main.tf`. The base configuration alone can show a different timeout or concurrency. Compare the handler names and package digests produced by `ondemand/package.py`, then review changes to execution roles, environment variables and concurrency. Have the operator deploy the reviewed configuration. Confirm the live values under **Configuration** before accepting a request.

The API can invoke the dispatcher without holding permission to run ECS itself. The dispatcher needs the dedicated task definition, cluster and permitted roles. Keep these boundaries when investigating a denial. Check which function produced the error before changing a policy.

### Lab · Compare a release without invoking it

The command below reads selected fields only. Compare each row with the previous table. If the dispatcher shows 60 seconds, check whether you are looking at the inactive base configuration. Verify the activation state before attempting an image submission.

```sh
for suffix in review-api dispatcher deadline; do
  aws lambda get-function-configuration \
    --region ap-southeast-2 \
    --function-name "marstriage-ai-e1-dev-$suffix" \
    --query '[FunctionName,Handler,MemorySize,Timeout,LastUpdateStatus]' \
    --output table
done
```

Read `services/research_v1/ondemand/package.py` before interpreting package digests. It validates the original ZIPs and appends the appropriate demand module. Updating a Python file in a checkout does not change a running function. The release must contain the updated module and select its handler. If the source looks correct but a request returns HOLD, compare the deployed handler and activation settings first.

## 5.3.4 Configure the HTTP API and trace a submission {#part-5-3-4}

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

| Step | What to inspect in the browser Network panel |
|---|---|
| Create | The response has `UPLOAD_PENDING`, a job ID and a temporary PUT instruction. No worker should be required yet. |
| PUT to S3 | Check the destination key, MIME and byte count. The upload goes to a different host from the API. |
| Complete | The API responds with `UPLOADED` and `input_version_id` after admission. |
| Poll | Each response should identify the same job, checksum and version. A poll reads progress without creating new work. |
| Results | After success, compare the returned file set with section 5.7. |

In API Gateway, follow **Routes → Integration** for each method. Check the target Lambda and deployed stage. Compare the allowed origin with the exact browser origin. If the API calls work but the browser blocks the S3 PUT, inspect the bucket's CORS rules separately. Look at the OPTIONS response before diagnosing Lambda.

## 5.3.5 DynamoDB and conditional updates {#part-5-3-5}

![Job state and execution slot](../../images/5-Workshop/guides/04-en.svg)

*Figure 4. The upper rows track the job. The last row tracks a separate slot, released only after a verified stop. A retry requires another eligible delivery.*

In **Explore items**, select the jobs table and look up `job_id`, its partition key. Read `status`, `input_key`, `input_version_id` and `attempt_count` when present. A direct key lookup fits repeated status reads. Keep the review history separate so that modifying a label preserves the original inference.

The control table uses `name`. Admission updates the pending job, reserves the single slot and increments the daily counter together. Suppose two browsers received signed URLs while the system was free. Both may upload, but the conditional transaction can grant only one active slot. The other browser must read the response before taking any further action.

### What happens at midnight?

Consider an upload URL issued at 23:59 in Vietnam. The browser finishes its PUT a few seconds later, but the transaction accepting the image runs at 00:01. The new calendar day receives the charge against its ten admissions. Use the time of admission when reconciling the counter. Neither sign-in time nor the last line in the container log determines that date.

A second boundary occurs between the database transaction and asynchronous invocation. If the API loses confirmation at that point, the user may see an error after the counter has changed. Read the job by its existing ID and inspect the slot before deciding whether another request is appropriate.

## 5.3.6 Inspect a response and diagnose errors {#part-5-3-6}

The following example shows the shape of a request and the later completion response. The size, ID and abbreviated values are illustrative. Let the application compute the checksum from the actual file.

```http
POST /web/jobs
Content-Type: application/json

{"request_id":"e1730123456789abcdef0123456789ab","content_type":"image/jpeg","size_bytes":320000,"sha256":"…"}

POST /web/jobs/e1730123456789abcdef0123456789ab/complete-upload
Content-Type: application/json

{}

HTTP/1.1 200 OK
{"job_id":"e1730123456789abcdef0123456789ab","status":"UPLOADED","input_version_id":"…"}
```

For a read-only test in Postman, reproduce the GET for your existing job using the configured OAuth session. Compare status and version with the browser. To check authentication separately, use an unauthenticated GET in the test environment. Expect a rejection without job data.

| Response | Decision |
|---|---|
| 400 | Check the ID format, `e173` followed by 28 lowercase hexadecimal characters. |
| 401 / 403 | Check sign-in, then the owner and the host returning the denial. |
| 409 | Distinguish invalid upload, duplicate submission and an occupied slot using the response message. |
| 429 | Check the shared daily allowance and the admission date in UTC+7. |
| 503 | Distinguish HOLD from unconfirmed dispatch. Check the existing job before attempting a new submission. |

**E1.72 background references**

- [services/research_v1/packaging/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/packaging/README.md)
- [infra/aws-e1/lambda.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/lambda.tf)
- [infra/aws-e1/integration/web.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/web.tf)
