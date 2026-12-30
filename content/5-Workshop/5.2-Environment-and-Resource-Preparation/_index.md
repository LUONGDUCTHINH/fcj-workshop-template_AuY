---
title: "Environment and Resource Preparation"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Prepare the workstation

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

**E1.73 on a configured workstation.** Look for **AWS Cloud · On-demand** at localhost:5173. Its launcher uses `app.serve(demand=True)` with verified private configuration. HOLD indicates the legacy mode. The checks below do not enable AWS.

### 2. Prepare for the AWS exercises

1. Confirm Sydney (`ap-southeast-2`), the E1 environment and your assigned role. Distinguish Lambda permissions, ECS task execution permissions and the worker’s data access.
2. Check Terraform 1.17.2, AWS provider 6.73.0 and the lock file. Match API, dispatcher and observer packages to `services/research_v1/ondemand/package.py`.
3. Run these offline checks from the repository root. If packages or providers are missing, record the gap and continue with the configuration review.

```sh
.venv/bin/python -B infra/aws-e1/check_root.py
.venv/bin/python -B infra/aws-e1/activation/check.py
```

**Expected result:** configuration and mock plan checks finish without reading live AWS state. They do not authorize a job.

![Local image selection screen](../../images/5-Workshop/local-dashboard.png)

**E1.72 background references**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [infra/aws-e1/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/README.md)
