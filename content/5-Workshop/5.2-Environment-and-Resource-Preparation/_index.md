---
title: "Environment and Resource Preparation"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

**Jump to section** [5.2.1](#part-5-2-1) · [5.2.2](#part-5-2-2) · [5.2.3](#part-5-2-3) · [5.2.4](#part-5-2-4) · [5.2.5](#part-5-2-5) · [5.2.6](#part-5-2-6) · [5.2.7](#part-5-2-7)

## 5.2.1 Choose your environment {#part-5-2-1}

For source inspection, use Git and a text editor. Local inference requires the prepared Python environment and private weights. Container reproduction also requires Docker with Linux ARM64 support and the offline packages in 5.5. For cloud inspection, use the assigned AWS profile. Experience with HTTP, Python and IAM helps when following the logs.

## 5.2.2 Install and check tools {#part-5-2-2}

On macOS with Homebrew, install missing tools with `brew install git awscli python`. Install Docker Desktop and start its engine. Use the Terraform version pinned by the project. The Python launcher serves the static UI directly. Install Node.js only for a separate build that specifies it.

```sh
git --version
python3 --version
docker version
terraform version
aws --version
```

## 5.2.3 Read the source tree {#part-5-2-3}

```sh
git clone https://github.com/LUONGDUCTHINH/marstriage-ai.git
cd marstriage-ai
git rev-parse --short HEAD
ls services/research_v1 frontend/e1-offline infra/aws-e1
```

Use an existing checkout if available. Read the web client in `frontend`, the admission policy in `ondemand`, the consumer in `inference` and the infrastructure in `infra`. Check the two E1.73 paths below before proceeding. A clone of an earlier revision supports only the corresponding exercises.

## 5.2.4 Confirm account and region {#part-5-2-4}

```sh
export AWS_REGION=ap-southeast-2
aws configure list
aws sts get-caller-identity --query Arn
```

Check the active profile against the assigned development account privately. Sydney is where the E1 resources in these examples live. If no tables appear, check the profile and region before requesting additional permissions. Use a read-only role for observation.

**Prepare a run record.** Use a separate row for each environment. Keep account identifiers in your own notes and use short aliases in a shared report. Check the release before copying settings between workstations.

| Field | Local | AWS On-demand |
|---|---|---|
| Release | Git revision and bundle version | API package and ECS revision |
| Input | File size, dimensions and digest | Same digest plus the S3 version |
| Output | Original mask and correction history | Job status, archive and manifest |
| Completion | Export saved before closing | Result verified and task stop checked |

If the command line shows a different role from the console, compare the profile used by each tool. Changing the console region does not change the region of an already running shell. Repeat the identity check in the terminal where the read-only commands will run.

## 5.2.5 Review the Terraform plan {#part-5-2-5}

Terraform describes resources in versioned files. `init` prepares providers and the backend, `validate` checks configuration, and `plan` previews changes against state. An operator applies a reviewed plan with `apply`. Check the root, integration and activation configurations separately. An API can exist while On-demand is off. After deployment compare the actual routes, queue and task revision with the plan.

1. Confirm Sydney (`ap-southeast-2`), the E1 environment and your assigned role. Distinguish Lambda permissions, ECS task execution permissions and the worker’s data access.
2. Check Terraform 1.17.2, AWS provider 6.73.0 and the lock file. Match API, dispatcher and observer packages to `services/research_v1/ondemand/package.py`.
3. Run these offline checks from the repository root. If packages or providers are missing, record the gap and continue with the configuration review.

```sh
.venv/bin/python -B infra/aws-e1/check_root.py
.venv/bin/python -B infra/aws-e1/activation/check.py
```

**Expected result:** configuration and mock plan checks finish without reading live AWS state. They do not authorize a job.

## 5.2.6 Run Local {#part-5-2-6}

1. Open Terminal at the project root. Commit `27c7a0f` marks E1.72. E1.73 also requires `services/research_v1/ondemand/` and `frontend/e1-offline/cloud/demand.js`.
2. On the prepared Mac, check the Python environment and private model directory. A fresh clone omits model weights.
3. These commands are for Local. The last starts the legacy launcher and requires port 5173 to be free. If On-demand is already running, use its existing tab.

```sh
git rev-parse --short HEAD
.venv/bin/python --version
ls -d artifacts/docker-build-e1-rc5/bundle
.venv/bin/python -I -B frontend/e1-offline/dual/app.py --open
```

Keep Terminal open. Select **Local** at [localhost:5173](http://localhost:5173/). Without the model, open the supplied offline HTML demo and use the built-in synthetic example. This kit cannot run new inference.

**E1.73 on a configured workstation.** Look for **AWS Cloud · On-demand** at localhost:5173. Its launcher uses `app.serve(demand=True)` with verified private configuration. HOLD indicates the legacy mode. The checks in 5.2.5 do not enable AWS.

![Local image selection screen](../../images/5-Workshop/local-dashboard.png)

## 5.2.7 Diagnose startup failures {#part-5-2-7}

| Symptom | First check |
|---|---|
| Import error | Run `.venv/bin/python -m pip check` and compare the supplied environment with the release. |
| Model missing | Verify the bundle path from the project root. Use the example if weights are unavailable. |
| Port busy | Reuse the prepared tab or close your previous local process. |
| Docker client only | Start Docker Desktop and verify the server section of `docker version`. |

**E1.72 background references**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [infra/aws-e1/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/README.md)
