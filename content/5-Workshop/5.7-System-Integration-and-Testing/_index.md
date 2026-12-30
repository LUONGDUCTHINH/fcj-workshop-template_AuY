---
title: "System Integration and Testing"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### 1. Connect the interface to the API

1. In **Local** from 5.2, load a JPEG or PNG up to 10 MiB and 4096 pixels per side. Inspect the center crop and select **Phân tích AI** (Analyze).
2. Try a text file. The interface should reject or prevent selection. Return to a valid image.
3. Select **AWS Cloud · On-demand**, sign in with Cognito and verify the preview.
4. Click **Phân tích AI** once and keep the tab open. If busy, wait for the previous job to finish. When 13/13 appears, download the ZIP and record the job ID privately.

**E1.73 On-demand** processes one image per request and one job at a time. The environment shares ten admissions per day, resetting at midnight in Vietnam (UTC+7). Admission after S3 validation consumes a slot in the daily quota even if inference later fails.

#### Local CPU walkthrough

![Select Local and click “Chọn ảnh trên máy” (Choose an image), or drag the image into the upload area.](../../images/5-Workshop/demo/frame-9.jpg)

*Figure 5.7.1 — Select Local and click “Chọn ảnh trên máy” (Choose an image), or drag the image into the upload area.*

![Preview the 1024 × 1024 Mars.jpg input before analysis.](../../images/5-Workshop/demo/frame-6.jpg)

*Figure 5.7.2 — Preview the 1024 × 1024 Mars.jpg input before analysis.*

![The button displays “Đang phân tích” (Analyzing) while SegFormer-B0 runs on the CPU.](../../images/5-Workshop/demo/frame-7.jpg)

*Figure 5.7.3 — The button displays “Đang phân tích” (Analyzing) while SegFormer-B0 runs on the CPU.*

#### AWS sign-in and job tracking

![In the AWS Cloud session, choose “Đăng nhập AWS Cognito” to sign in.](../../images/5-Workshop/demo/frame-5.jpg)

*Figure 5.7.4 — In the AWS Cloud session, choose “Đăng nhập AWS Cognito” to sign in.*

![Cognito sign-in form with account details redacted.](../../images/5-Workshop/demo/cognito.jpg)

*Figure 5.7.5 — Cognito sign-in form with account details redacted.*

![After submitting the image, keep the tab open to track progress. The job ID is hidden.](../../images/5-Workshop/demo/aws-job.jpg)

*Figure 5.7.6 — After submitting the image, keep the tab open to track progress. The job ID is hidden.*

### 2. Inspect segmentation and corrections

1. Adjust overlay opacity and choose a difficult boundary. Compare it with confidence and entropy maps.
2. In Local mode, select the correct class, edit a small region and confirm. Export both masks and history before reloading. Verify only the edited region changed.
3. Check the AWS set below for four input and segmentation images, four NumPy arrays, four previews and one JSON file. Manual edits are exported separately.

#### Compare AWS and Local results

![The AWS viewer confirms 13/13 files. Select “Phân đoạn” (Segmentation) to compare the mask with the original.](../../images/5-Workshop/demo/aws-mask.jpg)

*Figure 5.7.7 — The AWS viewer confirms 13/13 files. Select “Phân đoạn” (Segmentation) to compare the mask with the original.*

![In AWS, drag the divider on the “Mức lưu ý” (Terrain concern) layer to compare rocky areas with the original.](../../images/5-Workshop/demo/frame-3.jpg)

*Figure 5.7.8 — In AWS, drag the divider on the “Mức lưu ý” (Terrain concern) layer to compare rocky areas with the original.*

![In Local, inspect the terrain concern layer, then open “Đánh giá” (Review) to start editing.](../../images/5-Workshop/demo/frame-8.jpg)

*Figure 5.7.9 — In Local, inspect the terrain concern layer, then open “Đánh giá” (Review) to start editing.*

#### Verify the E1.73 On-demand archive

On 30 December 2026, the **E1.73 On-demand** job in Sydney reached `SUCCEEDED`. All 13 files in `E1.73-results.zip` matched the SHA-256 digests in `completed.json`. Screenshots illustrate the workflow. Compare the digests below only with the archived run, even when a new job uses the same image.

If supplied with the original ZIP, save this as `verify.py` beside it and run `python3 verify.py`. Compare each line with the E1.73 list. Stop verification on any missing file or digest mismatch.

```python
from hashlib import sha256
from zipfile import ZipFile
with ZipFile("E1.73-results.zip") as archive:
    names = sorted(archive.namelist())
    if len(names) != 13 or len(set(names)) != 13:
        raise SystemExit("Unexpected file list")
    for name in names:
        print(name, sha256(archive.read(name)).hexdigest())
```

```text
calibrated_entropy.npy 5f295cd1cc6da37f2af90d6e3573174773ce4fbe591e11a2f20d14204cc7427a
calibrated_entropy_preview.png e90c712e666444c641315063c8cb776a6f78f5982cb8d6af3b19c57ba6228532
confidence.npy 06a2fb0d2b9fa502e6604fe939ba75244f98cff0e0a6bf0f93d8d73186eead46
confidence_preview.png 9369049bf27167d22368d15809c9832a8473d8a66c0b0eaf981b3a35110693c3
entropy.npy bc938dfe8d81e8c9b3c1ebafb3630199083fea7738b94dcabe44c48f8c500eea
entropy_preview.png 4e99dce0efc6250d18841292d661ecb47e02858e784f33ba7e024104bda75583
input_resized.png ba91a6e63f47be2761689b5434f4abb1b5828d8bdb040392eef88fd3434c8166
mask_color.png 2cdd5bc6ef1c4a0c531f6bc59656395d83f4ab5c21f98c89b53b84d50a472669
mask_ids.png 79552072763fa0ebe1ad354c7c6359bcf9ced542bd735a61dfe0db4b276e1511
overlay.png 2c6396b1dd3a277ff9dad3475fe8bc1b209f0862efe5baa3eb6ef89afa521787
result.json fd09a391e4457397f8142f72b0f02a49e3159a93ff7da39c98f44f027d891ea6
terrain_concern.npy 5f8fff858b08c3b2661945845da3b50b3f5e3bec058f653773852a1c040e2127
terrain_concern_preview.png 6e7bf0a59017732b2a7bcf164459a4470e9e24474752960aee50ecd33921737f
```

### 3. Cross-check CloudWatch logs

Use the query in 5.6 to match the job ID and timestamps with DynamoDB. E1.72 was an earlier run with a different ID. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.

**E1.72 background references**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [services/research_v1/api/handler.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/api/handler.py)
