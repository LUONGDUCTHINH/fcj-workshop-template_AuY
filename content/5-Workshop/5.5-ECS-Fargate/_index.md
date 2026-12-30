---
title: "Deploy AI Inference with Amazon ECS and AWS Fargate"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/5-workshop/5.5-configure-cloudfront/"]
---

**Jump to section** [5.5.1](#part-5-5-1) · [5.5.2](#part-5-5-2) · [5.5.3](#part-5-5-3) · [5.5.4](#part-5-5-4) · [5.5.5](#part-5-5-5) · [5.5.6](#part-5-5-6) · [5.5.7](#part-5-5-7) · [5.5.8](#part-5-5-8) · [5.5.9](#part-5-5-9) · [5.5.10](#part-5-5-10)

## 5.5.1 Package the inference environment {#part-5-5-1}

A successful prediction on a laptop depends on more than the model weights. The decoder, preprocessing code, tensor library and class palette all affect the result. A container puts those components alongside the worker entry point. A recorded image digest gives the operator a way to identify exactly what was requested during a run.

## 5.5.2 Choose a compute model {#part-5-5-2}

| Option | When it fits | Trade-off for E1 |
|---|---|---|
| EC2 | Continuous work or control of the host and hardware. | Manage patches, idle capacity and instance lifecycle. |
| Lambda | Short API handlers and event coordination. | Re-evaluate package size, initialization and runtime limits before moving inference here. |
| ECS on Fargate | A CPU container that exits after a bounded batch. | Startup and image downloads add latency to each cold run. |
| SageMaker | Managed model deployment and inference workflows. | Evaluate endpoint mode, integration effort and cost against observed traffic. |

With a single active slot and intermittent use, E1 can accept startup latency in exchange for stopping compute between jobs. For a continuous workload, measure queue delay and repeated initialization first. This architecture alone does not establish which option costs least.

## 5.5.3 Reproduce the RC8 build {#part-5-5-3}

Read `offline/rc8/Dockerfile` from top to bottom. The base image pins Python 3.13 slim by digest. The build checks ARM64, installs local wheels with hash verification and runs `pip check`. It copies the model bundle, deployment metadata, `aws_job.py` and `queue_worker.py`. The entry point starts the consumer as UID 10001. Offline model loading prevents a runtime download from silently changing the model.

Use the prepared machine described in `offline/rc8/README.md`. It needs the cached base, RC7, private weights, the locked ARM64 wheels and validation fixtures. The build script prepares the context including generated files. Running Docker directly against a fresh clone omits those inputs. If the candidate already exists, begin with validation.

```sh
.venv/bin/python -IB offline/rc8/build.py
sh offline/rc8/validate.sh
.venv/bin/python -IB offline/check_ci.py
```

Record the validation directory and inspect its scan using `offline/rc8/scan.sh`. A passing local run establishes behavior on that machine. The ECR record and deployed task definition are separate evidence.

## 5.5.4 Publish and identify the ECR image {#part-5-5-4}

In **ECR → Private repositories**, locate `marstriage-ai/dev/inference` in Sydney. For a new environment, provision the private repository once through the infrastructure workflow, then review tag settings and scan configuration. The following is a release example for an operator with an approved image and a fresh tag. For this walkthrough use the existing digest.

```sh
REPO=marstriage-ai/dev/inference
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin "$REGISTRY"
docker tag "$APPROVED_IMAGE" "$REGISTRY/$REPO:$RELEASE_TAG"
docker push "$REGISTRY/$REPO:$RELEASE_TAG"
aws ecr describe-images --repository-name "$REPO" --image-ids imageTag="$RELEASE_TAG" --query 'imageDetails[0].imageDigest'
```

`REGISTRY` is the account's Sydney ECR host. Check whether the digest identifies a multi-platform index or a Linux ARM64 manifest. An index can point to several manifests. Follow the ARM64 entry and compare the appropriate digest to the pinned task image. Copy the full identifier when comparing and avoid selecting the most recently pushed tag by habit.

1. Identify model `segformer-b0-e1-20261201`. Distinguish the private model bundle from the Lambda packages in 5.3.
2. Locate the approved worker image in ECR. Match its digest to the deployment configuration and inspect the scan for that digest. A tag alone cannot identify the release reliably.

![The marstriage-ai/dev/inference ECR repository lists the 385.56 MB SegFormer-B0 E1 RC8 image.](../../images/5-Workshop/console/ecr-images.jpg)

*The marstriage-ai/dev/inference ECR repository lists the 385.56 MB SegFormer-B0 E1 RC8 image.*

## 5.5.5 Read the cluster correctly {#part-5-5-5}

A cluster groups workloads. A task definition is a versioned recipe. A task is one execution of a revision. A service maintains a desired number of tasks and can replace one that exits. For a worker designed to exit after one message, automatic replacement would introduce extra launches. E1 uses standalone tasks started by the dispatcher.

Open **Clusters → marstriage-ai-e1-dev → Tasks** and check both running and stopped work in the relevant window. An empty Services tab is consistent with this design. For a past run, use CloudWatch and saved task metadata if ECS no longer lists it.

## 5.5.6 Inspect task definition revision 1 {#part-5-5-6}

Compare the task definition in `integration/worker.tf` with the table. Check the execution role for image pulls and logging, and the task role for data access.

| Setting | Reference value |
|---|---|
| Runtime | AWS Fargate · Linux/ARM64 |
| CPU | 2048 units (2 vCPU) |
| RAM | 4096 MiB (4 GiB) |
| Network | awsvpc |

![E1 worker revision 1 uses Fargate, Linux/ARM64, awsvpc networking, 2 vCPUs and 4 GiB of memory.](../../images/5-Workshop/console/ecs-definition.jpg)

*E1 worker revision 1 uses Fargate, Linux/ARM64, awsvpc networking, 2 vCPUs and 4 GiB of memory.*

![The worker Image field pins a SHA-256 digest. Open the RC8 details in ECR to compare the full digest.](../../images/5-Workshop/console/worker-image.jpg)

*The worker Image field pins a SHA-256 digest. Open the RC8 details in ECR to compare the full digest.*

The CPU and memory figures apply to the task. The worker's container CPU field can show zero while it shares the task allocation. RC8 sets two threads for OpenMP and MKL, matching the two-vCPU configuration. Measure peak memory before reducing 4 GiB. The compressed size of the image cannot predict tensor memory at runtime.

| Variable | Verify before launch |
|---|---|
| `QUEUE_URL` | Matches the E1 inference queue in Sydney. |
| `JOBS_TABLE` | The worker and API use the same job records. |
| `MAX_MESSAGES=1` | The batch handles at most one message during this execution. |
| `EXPECTED_ACCOUNT_ID` | The account matches the intended development environment. |
| `AWS_EC2_METADATA_DISABLED=true` | The SDK skips EC2 instance metadata lookup. The task role supplies application permissions. |

## 5.5.7 Follow the network and role boundaries {#part-5-5-7}

In `awsvpc` mode, inspect the task network interface, its VPC, subnet routing and security groups. Verify DNS and the outbound path to each dependency through the actual routes or endpoints. An S3 upload from a laptop does not prove that the subnet can reach ECR. The polling worker needs no public inbound web port for this job.

Before the process starts, the **execution role** supports image pull and log initialization. After startup, the **task role** supports SQS, S3 and DynamoDB calls. Compare the RC8 startup line with `uid=10001`, `NoNewPrivs=1`, `caps=0` and `root=ro`. These describe the running process. They do not establish whether its AWS permissions are correct.

## 5.5.8 Inspect each inference stage {#part-5-5-8}

![SegFormer inference](../../images/5-Workshop/guides/07-en.svg)

*Figure 7. The overlay shows the predicted class. The review score uses the most uncertain pixels of the uncalibrated entropy map.*

1. Receive the job ID and conditionally claim its record. Compare the recorded version with the S3 input. A duplicate delivery for completed work takes a shorter path.
2. Read `bundle/predict.py`. The model pipeline converts to RGB, scales the image proportionally and pads the frame to 256 × 256. Distinguish padding here from any crop made in the UI before submission.
3. The model produces scores per class. Select the leading class at each pixel for the ID mask. Use the palette to display those IDs. Inspect the uncertainty arrays separately because converting to a single class discards the gap between the two leading scores.
4. Store the results and check the completion record. After saving job success, acknowledge the message. Compare the batch summary with the expected message count, then verify the final task state.

### Worked example · Why two maps can disagree

Read `terrain_weights` and `uncertainty_weight` in `bundle/pipeline.json`. For Soil, Bedrock, Sand and Big rock the weights are 0.25, 0.35, 0.65 and 1.00. Multiply each weight by its calibrated class probability and sum the products. This gives an expected terrain value. The concern layer combines 75% of that value with 25% of normalized calibrated entropy.

For example, consider equal probability on soil and sand, with zero on the other classes. The weighted value is 0.45 and normalized entropy is 0.50. The combined score is 0.4625. An unambiguous big-rock pixel would have zero entropy but a combined score of 0.75. The higher value in the second case comes from terrain weighting, even though the class is more certain.

## 5.5.9 Trace an On-demand run {#part-5-5-9}

![Fargate task lifecycle](../../images/5-Workshop/guides/06-en.svg)

*Figure 6. At 630 seconds the controller requests a stop if needed. STOPPED must refer to this exact task before the slot is closed.*

While `ARMED`, the dispatcher waits for a heartbeat matching both the job ID and expiry. An unused reservation expires after 115 seconds. The conditional change to `SPENT` prevents a second invocation from spending the same reservation. Once spent, an ambiguous outcome needs reconciliation even after the deadline.

1. Check worker subnet connectivity to ECR, S3, SQS, DynamoDB and CloudWatch Logs. If the task stops before starting, inspect its stop reason and image pull permissions.
2. In E1.73 On-demand, let the dispatcher call `RunTask`. Avoid launching an extra copy manually. Follow ECS from PENDING through RUNNING to STOPPED.
3. Compare container exit code, application state and S3 results. The worker reads the ID from SQS, loads the image, runs inference and saves outputs. Confirm success only when the record says `SUCCEEDED` and the files match as in 5.7.

The 12-minute budget starts before `RunTask`. If the task is still running at 630 seconds, the system requests a stop to allow time for shutdown. Check the actual stop time. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.

## 5.5.10 Diagnose by the last successful step {#part-5-5-10}

| Observation | Evidence to collect |
|---|---|
| No task after upload | Compare admission, heartbeat and dispatcher logs before looking for model errors. |
| Image pull failed | Check ARM64 manifest, pinned digest, execution role and network path to ECR and S3. |
| Suspected memory exhaustion | Capture the container reason, exit code and available memory metrics. An exit code alone is inconclusive. |
| Zero messages received | Verify queue URL, region, visible messages and whether another consumer already holds the message. |
| S3 write denied | Match the failed key and requested action to the task role and bucket policy. Preserve any partial output for diagnosis. |

### Lab · Reconstruct the last task

Use the exact task ARN from the dispatch record. A cluster can contain several short runs within minutes. Choosing the latest row by time alone can pair the wrong exit code with your job.

```sh
aws ecs describe-tasks --region ap-southeast-2 \
  --cluster marstriage-ai-e1-dev --tasks "$TASK_ARN" \
  --query '{tasks:tasks[].{revision:taskDefinitionArn,state:lastStatus,created:createdAt,started:startedAt,stopped:stoppedAt,reason:stoppedReason,exit:containers[].exitCode},failures:failures}'
```

Start with `failures`. An empty task list does not demonstrate a normal stop. If a task is returned, match the revision and examine the timestamps in order. A missing start time directs attention to provisioning. If the process started and exited with zero, still check the batch count. A worker can finish without receiving the intended message.

**E1.72 background references**

- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
- [services/research_v1/inference/queue_worker.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/queue_worker.py)
