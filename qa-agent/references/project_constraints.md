# Parameter Golf Project Constraints

## Artifact Size
- **Limit:** 16,000,000 bytes (16MB).
- **Includes:** `train_gpt.py` + compressed model weights (e.g., `final_model.int8.ptz`).
- **Constraint:** Total size must be <= 16,000,000 bytes.

## Performance/Compute
- **Training Time:** Max 10 minutes on 8x H100 (SXM) GPUs.
- **Evaluation Time:** Max 10 minutes on 8x H100 GPUs.
- **Reproducibility:** Must be reproducible within these limits.

## Technical Standards
- **Architecture:** Transformer-based GPT, RMSNorm, RoPE, GQA, ReLU² MLP.
- **Optimization:** Muon Optimizer (orthogonalization) for matrix-shaped parameters, Adam for vectors/scalars.
- **Compression:** int8 quantization, zlib (level 9) for weights.
- **Data:** FineWeb 10B subset for training, fixed 50k-document set for validation.
- **Rule:** Validation data MUST NOT be accessed during training.

## Code Quality Standards
- **Surgical Changes:** Minimize unrelated refactoring.
- **Idiomatic Python:** Clean, well-documented, type-hinted code.
- **Efficiency:** Avoid redundant "just-in-case" logic.
- **Validation:** Every change must be verified with tests/logs.
