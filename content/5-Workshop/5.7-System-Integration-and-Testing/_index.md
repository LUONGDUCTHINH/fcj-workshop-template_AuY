---
title: "System Integration and Testing"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

**Jump to section** [5.7.1](#part-5-7-1) · [5.7.2](#part-5-7-2) · [5.7.3](#part-5-7-3) · [5.7.4](#part-5-7-4) · [5.7.5](#part-5-7-5) · [5.7.6](#part-5-7-6) · [5.7.7](#part-5-7-7) · [5.7.8](#part-5-7-8)

## 5.7.1 Set up a reproducible comparison {#part-5-7-1}

Use one source image and one reviewer. Before selecting a mode, record the file hash, original dimensions, application revision, model version and time zone. Name the runs L1 and C1 for Local and Cloud. Keep the original file unchanged so that a different crop, conversion or orientation can be identified later.

The input panel answers “what did we send?” The progress area shows which operation the client is waiting for. The viewer compares layers, and the review controls record human decisions. A saved demonstration can illustrate these controls but cannot establish the behavior of a live service.

## 5.7.2 Run the Local control {#part-5-7-2}

1. In **Local** from 5.2, load a JPEG or PNG up to 10 MiB and 4096 pixels per side. Inspect the center crop and select **Phân tích AI** (Analyze).
2. Try a text file. The interface should reject or prevent selection. Return to a valid image.

#### Local CPU walkthrough

![Select Local and click “Chọn ảnh trên máy” (Choose an image), or drag the image into the upload area.](../../images/5-Workshop/demo/frame-9.jpg)

*Figure 5.7.1 — Select Local and click “Chọn ảnh trên máy” (Choose an image), or drag the image into the upload area.*

![Preview the 1024 × 1024 Mars.jpg input before analysis.](../../images/5-Workshop/demo/frame-6.jpg)

*Figure 5.7.2 — Preview the 1024 × 1024 Mars.jpg input before analysis.*

![The button displays “Đang phân tích” (Analyzing) while SegFormer-B0 runs on the CPU.](../../images/5-Workshop/demo/frame-7.jpg)

*Figure 5.7.3 — The button displays “Đang phân tích” (Analyzing) while SegFormer-B0 runs on the CPU.*

When the result appears, keep the original mask. Choose one region inside a broad, uniform surface and a second region crossing a boundary. Record their positions on the resized image. These become the same two inspection points for the cloud run.

## 5.7.3 Run one AWS On-demand request {#part-5-7-3}

1. Select **AWS Cloud · On-demand**, sign in with Cognito and verify the preview.
2. Click **Phân tích AI** once and keep the tab open. If busy, wait for the previous job to finish. When 13/13 appears, download the ZIP and record the job ID privately.

**E1.73 On-demand** processes one image per request and one job at a time. The environment shares ten admissions per day, resetting at midnight in Vietnam (UTC+7). Admission after S3 validation consumes a slot in the daily quota even if inference later fails.

#### AWS sign-in and job tracking

![In the AWS Cloud session, choose “Đăng nhập AWS Cognito” to sign in.](../../images/5-Workshop/demo/frame-5.jpg)

*Figure 5.7.4 — In the AWS Cloud session, choose “Đăng nhập AWS Cognito” to sign in.*

![Cognito sign-in form with account details redacted.](../../images/5-Workshop/demo/cognito.jpg)

*Figure 5.7.5 — Cognito sign-in form with account details redacted.*

![After submitting the image, keep the tab open to track progress. The job ID is hidden.](../../images/5-Workshop/demo/aws-job.jpg)

*Figure 5.7.6 — After submitting the image, keep the tab open to track progress. The job ID is hidden.*

The client checks progress about every five seconds after the first read. Its observation window can last up to 840 seconds. A browser timeout tells you that observation ended. Check the job record and task state independently. A fresh submission could consume an additional daily admission.

## 5.7.4 Interpret the layers {#part-5-7-4}

| File or layer | Question to answer |
|---|---|
| `input_resized.png` | Do the two runs show the same landmarks and padding? Align them before comparing pixels. |
| `mask_ids.png` | Which class did the model assign? Read integer IDs to count pixels. |
| `mask_color.png` and `overlay.png` | Does the predicted contour follow an actual edge or a shadow? Change opacity to inspect both layers. |
| `confidence.npy` | How much calibrated probability belongs to the leading class? |
| `entropy.npy` and `calibrated_entropy.npy` | Where are class probabilities spread out? Compare the maps before and after temperature scaling. |
| `terrain_concern.npy` | How do configured terrain weights and calibrated uncertainty combine? This illustrative layer cannot certify a safe route. |

Adjust overlay opacity and choose a difficult boundary. Compare it with confidence and entropy maps.

#### Compare AWS and Local results

![The AWS viewer confirms 13/13 files. Select “Phân đoạn” (Segmentation) to compare the mask with the original.](../../images/5-Workshop/demo/aws-mask.jpg)

*Figure 5.7.7 — The AWS viewer confirms 13/13 files. Select “Phân đoạn” (Segmentation) to compare the mask with the original.*

![In AWS, drag the divider on the “Mức lưu ý” (Terrain concern) layer to compare rocky areas with the original.](../../images/5-Workshop/demo/frame-3.jpg)

*Figure 5.7.8 — In AWS, drag the divider on the “Mức lưu ý” (Terrain concern) layer to compare rocky areas with the original.*

![In Local, inspect the terrain concern layer, then open “Đánh giá” (Review) to start editing.](../../images/5-Workshop/demo/frame-8.jpg)

*Figure 5.7.9 — In Local, inspect the terrain concern layer, then open “Đánh giá” (Review) to start editing.*

A pixel with probabilities [0.50, 0.50, 0, 0] has normalized entropy 0.5. A pixel with [0.50, 0.25, 0.25, 0] has entropy 0.75. Both have the same leading probability. Inspect which other classes compete before interpreting a bright entropy region.

### Lab · Recompute the review score

From the extracted archive directory, load the raw entropy array. The 256 × 256 frame contains 65,536 values. Rounding 10% up gives 6,554 pixels. The calculation below preserves padding and uses the threshold from the E1 configuration.

```python
import math
import numpy as np

h = np.load("entropy.npy", allow_pickle=False)
assert h.shape == (256, 256) and np.isfinite(h).all()
assert h.min() >= 0 and h.max() <= 1
k = math.ceil(0.1 * h.size)
score = np.sort(h.ravel())[-k:].mean(dtype=np.float64)
print(k, score, score >= 0.5229944672944172)
```

Compare the score with `uncertainty_top10_mean_entropy` in `result.json`. Small differences can arise from numeric precision. A large difference warrants checking whether you used the calibrated array, a PNG preview or an archive from a different run. Review the original value near the threshold before interpreting a flag change.

## 5.7.5 Record a human correction {#part-5-7-5}

In Local mode, select the correct class, edit a small region and confirm. Export both masks and history before reloading. Verify only the edited region changed.

Write one short reason for the change, such as “the boundary follows a shadow across the rock”. If the evidence is ambiguous, keep the prediction and record the disagreement. A reviewer correction is a candidate label until independently checked. Store it outside the original 13-file archive.

The following optional Local check assumes two aligned, single-channel class-ID images. It fails if a changed pixel falls outside the rectangle you recorded. Set the rectangle to your actual edit before running.

```python
from PIL import Image
import numpy as np

before = np.asarray(Image.open("mask_ids.png"))
after = np.asarray(Image.open("corrected_ids.png"))
assert before.ndim == 2 and before.shape == after.shape
x0, y0, x1, y1 = 40, 60, 80, 90
changed = before != after
outside = changed.copy()
outside[y0:y1, x0:x1] = False
assert changed.any() and not outside.any()
print(int(changed.sum()))
```

## 5.7.6 Test cases and evidence {#part-5-7-6}

The table separates archived observations from exercises to run. Use a mock environment for quota and failure scenarios. Keep a timestamp and evidence reference for each result.

| ID | Input and action | Expected | Actual evidence | Status |
|---|---|---|---|---|
| TC01 | Choose a valid JPEG in Local. | Preview matches the file. | Screenshot shows Mars.jpg at 1024 × 1024. | Observed |
| TC02 | Select a text file. | No inference starts. | No recorded test. | Pending |
| TC03 | Select an image larger than 10 MiB. | Block the upload. | Client limit documented. | Pending |
| TC04 | Submit the E1.73 image once. | Job reaches SUCCEEDED. | Worker success log. | Observed |
| TC05 | Read a job without signing in. | Reject access without data. | No recorded response. | Pending |
| TC06 | Simulate ten admissions and request one more. | 429, no new task. | Policy in source. | Pending |
| TC07 | Edit a bounded region. | Only that region changes. | Pixel comparison needed. | Pending |
| TC08 | Download the AWS results. | ZIP opens with 13 distinct files. | E1.73 archive inventory. | Observed |
| TC09 | Match task ARN after completion. | STOPPED and FINISHED. | Idle cluster alone is insufficient. | Verify |
| TC10 | Compare the archived checksums. | All 13 match. | E1.73 recorded 13/13. | Observed |

Check the AWS set below for four input and segmentation images, four NumPy arrays, four previews and one JSON file. Manual edits are exported separately.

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

## 5.7.7 Separate latency measurements {#part-5-7-7}

Use the query in 5.6 to match the job ID and timestamps with DynamoDB. E1.72 was an earlier run with a different ID. Results may appear before Fargate stops. The dispatcher marks the execution slot `FINISHED` only after confirming that the matching ECS task is `STOPPED`.

| Interval | Calculation | Interpretation |
|---|---|---|
| ECS startup | `startedAt − createdAt` | E1.72 measured 41.267 s before RUNNING. |
| Task runtime | `stoppedAt − startedAt` | E1.72 measured 31.679 s including shutdown. |
| Task lifetime | `stoppedAt − createdAt` | E1.72 measured 72.946 s in total. |
| User wait | Verified result time minus click time. | Includes upload, admission, polling and retrieval. |

For a fair Local versus AWS comparison, record the same start and end events, image hash and model revision. Separate the first run from later runs and record hardware and sample count. The E1.73 log excerpt in 5.6 uses different boundaries from E1.72. It cannot support a speedup claim.

### Compare model time with user wait

Inspect the fields `model_load_seconds` and `single_warm_forward_and_postprocess_seconds` in the result metadata when available. The former describes initialization. In `predict.py` the latter starts before image preparation and ends after the prediction maps are computed. It excludes the browser's upload and the final archive download. Label these intervals explicitly when preparing a performance table.

If the model interval is similar on two runs but the user waits longer on one, inspect the timeline from submission to task start. Then compare the gap between worker success and the next successful browser poll. These two checks distinguish startup delay from delayed observation of a result that already exists.

## 5.7.8 Measure model quality {#part-5-7-8}

For one class, count correctly predicted pixels (TP), pixels incorrectly assigned to that class (FP) and missed reference pixels (FN). For example, with 80 TP, 10 FP and 20 FN, precision is 80/90, recall is 80/100 and IoU is 80/110. Compute IoU per class and average the valid classes according to the evaluation protocol to obtain mIoU.

The E1 model card reports validation mIoU **0.831145** and earlier `test_min3` mIoU **0.769658**. Model selection used validation. These results predate the combined calibration and review workflow. No independent accuracy improvement from manual corrections is established.

E1 averages the highest 10% of normalized raw entropy values including padding. A score at or above about 0.523 triggers review. The calibrated map uses a temperature near 2.135. A useful next study would compare flagged and unflagged scenes against independent labels, especially for rare terrain and shadows. Check dataset permissions before sharing images.

**E1.72 background references**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [services/research_v1/api/handler.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/api/handler.py)
