# Live Selfie Human Check

A face-identity verification demo: enroll with a handful of reference photos, then verify a live webcam capture actually matches the enrolled person.

## What it does

- **Enrollment** — upload 6 reference photos of yourself. The notebook extracts a face embedding from each one, cross-checks that all 6 photos genuinely belong to the same person (pairwise similarity above a set threshold), and averages them into a single identity template.
- **Live check** — captures a handful of frames from the webcam directly in the browser (via injected JavaScript, since the notebook runs in Google Colab, which has no native camera API) and compares each live frame's embedding against the enrolled template.
- **Decision** — takes the best match across the captured frames rather than relying on a single shot, and reports MATCH / NO MATCH accordingly.

## Approach

Face detection and recognition both run on InsightFace's `buffalo_l` model bundle over ONNX Runtime — the same detector/recognizer pairing used across these face-related projects, kept consistent rather than mixing frameworks. The webcam capture itself is the more interesting engineering bit: Colab notebooks don't get direct camera access, so the live frames are grabbed with `getUserMedia` in injected JavaScript and passed back into the Python runtime for embedding extraction.

## Tech stack

InsightFace, ONNX Runtime, OpenCV, Pillow, NumPy, Matplotlib

---

**Ankit Singh**
[LinkedIn](https://www.linkedin.com/in/ankit-singh-117925249/) · [Kaggle](https://www.kaggle.com/ankit1904singh)
