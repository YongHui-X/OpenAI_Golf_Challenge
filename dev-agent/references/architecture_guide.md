# Parameter Golf Architecture Guide

## Model Configuration
- **Vocabulary Size**: 50304 (standard GPT-2)
- **Embedding Dim**: 512
- **Number of Layers**: 10
- **Number of Heads**: 8 (with 4 KV heads for GQA)
- **Sequence Length**: 1024 (up to 2048/4096 in experiments)
- **MLP Expansion**: 2x or 3x using ReLU²

## Core Components
1. **RMSNorm**: Used for normalization to save parameters.
2. **RoPE (Rotary Positional Embeddings)**: Preferred for context length flexibility.
3. **Grouped Query Attention (GQA)**: Essential for memory and compute efficiency.
4. **Muon Optimizer**: Specialized for 2D matrix parameters (orthogonalization).
5. **AdamW**: Used for 1D parameters (biases, vectors).

## Optimization Strategies
- **CastedLinear**: Low-precision training with STE for quantization robustness.
- **Gradient Clipping**: Standard at 1.0 or 0.3 depending on experiments.
- **Learning Rate Schedule**: Linear warmup and warmdown (or cosine).
- **Weight Decay**: Carefully applied, oftenMuon handles this via orthogonalization.

## Implementation Guidelines
- **Self-Containment**: The entire training and eval loop must be in `train_gpt.py`.
- **Zero Dependencies**: Only standard PyTorch and basic libraries. No external packages.
- **Efficiency**: Use `torch.compile` where appropriate for the 10-minute training target.
