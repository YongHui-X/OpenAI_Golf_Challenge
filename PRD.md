# Product Requirements Document: OpenAI Parameter Golf Challenge

## 1. Project Overview
**OpenAI Model Craft Challenge: Parameter Golf** is a technical competition focused on optimizing language model performance under extreme parameter and compute constraints. The goal is to achieve the lowest possible Bits Per Byte (BPB) on the FineWeb validation set.

## 2. Target Audience
Early-career researchers, undergraduate students, recent graduates, and elite competitors in mathematics and programming.

## 3. Core Requirements & Constraints

### 3.1 Artifact Size Constraint
- **Limit:** 16,000,000 bytes (16MB decimal).
- **Composition:** Total size = Code bytes (`train_gpt.py`) + Compressed model bytes (e.g., `final_model.int8.ptz`).
- **Self-containment:** The artifact must be fully self-contained. No external downloads or network calls are allowed during evaluation.

### 3.2 Compute Constraint
- **Training Time:** Maximum 10 minutes on 8x H100 (SXM) GPUs.
- **Evaluation Time:** Maximum 10 minutes on 8x H100 GPUs.
- **Reproducibility:** Results must be reproducible within these time limits.

### 3.3 Data Constraints
- **Training Data:** FineWeb dataset (e.g., 10B subset).
- **Validation Data:** Fixed first-50k-document set from FineWeb.
- **Strict Rule:** Validation data cannot be accessed during training. Test-time training (TTT) is allowed only on tokens already evaluated.

## 4. Evaluation Metrics
- **Primary Metric:** Bits Per Byte (BPB).
- **Secondary Metric:** Token Cross-Entropy (Natural Log Loss).
- **Significance:** New SOTA records must beat existing SOTA by at least 0.005 nats with statistical significance (p < 0.01).

## 5. Technical Baseline
- **Architecture:** 
  - Transformer-based GPT.
  - RMSNorm, Rotary Embeddings (RoPE), Grouped Query Attention (GQA).
  - MLP with relu^2 activation.
  - Parameter tying (optional but recommended for small models).
- **Optimization:**
  - **Muon Optimizer:** For matrix-shaped parameters (orthogonalization via Newton-Schulz).
  - **Adam Optimizer:** For vectors and scalars.
  - **Learning Rate Schedule:** Linear warmup and warmdown.
- **Compression:**
  - Post-training quantization to **int8**.
  - **zlib (level 9)** compression for the final weight payload.

## 6. Submission Process
Submissions must be made via Pull Request to the `openai/parameter-golf` repository, adding a new folder to `/records` containing:
1. `README.md`: Detailed explanation of the approach.
2. `submission.json`: Metadata (name, GitHub ID, val_bpb).
3. `train.log`: Automated logs showing statistical significance.
4. `train_gpt.py`: Reproducible script.

## 7. Timeline
- **Start Date:** March 18th, 2026.
- **End Date:** April 30th, 2026.
