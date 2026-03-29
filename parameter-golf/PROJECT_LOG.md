# OpenAI Golf Challenge: RTX 2060 Super Project Log

This log tracks major architectural changes and strategic shifts as we adapt the OpenAI Parameter Golf challenge for a Windows/NVIDIA desktop environment.

---

## Change 1: The Framework Port (MLX to PyTorch)
**Technical Reasoning:** The original project was built using Apple's `MLX` framework, which is hardware-locked to Apple Silicon. To run on your Windows desktop, we had to port the entire training loop and model architecture to `PyTorch`, the industry-standard library for NVIDIA GPUs. We also had to switch the distributed training backend to `gloo`, as the default `nccl` backend is not supported on Windows.

**Layman's Terms (11-year-old version):**
Imagine you have a manual for building a LEGO set, but the instructions are written in a secret language that only Apple Macs understand. We translated that whole manual into a language that your Windows PC and your NVIDIA Graphics Card (the "brain" of your computer) can actually read. Now, your computer knows exactly how to build the AI.

---

## Change 2: Architecture Adaptation (Turing GPU Support)
**Technical Reasoning:** Your RTX 2060 Super uses the Turing architecture. Unlike newer cards, Turing lacks native hardware acceleration for `bfloat16` and has a different set of optimized kernels. We switched the precision to `float16` and implemented manual KV repetition. This ensures the grouped-query-attention math works correctly even when the GPU's built-in shortcuts are not compatible with our specific model shape.

**Layman's Terms (11-year-old version):**
Your Graphics Card is like a very fast calculator, but it is a few years old. The original code was using a "new math" shortcut that only the newest cards understand. Your card got confused and crashed. We taught the AI to do the math the old way. It takes a bit more effort, but now your card can do the work properly.

---

## Change 3: Stability Tuning (Fixing the Explosion)
**Technical Reasoning:** When using `float16`, the dynamic range is much smaller than `bfloat16`. With the original high learning rates, the numbers became too large for the GPU to store, resulting in `nan`. We lowered the learning rate to keep the weight updates inside a range the hardware can safely handle.

**Layman's Terms (11-year-old version):**
Training an AI is like teaching a robot to ride a bike. If you push the robot too hard on the first day, it flips over and breaks. We decided to push more gently so it can stay on its feet and actually learn.

---

## Change 4: Competition Scaling (The Pro Run)
**Technical Reasoning:** Deep learning models require a large batch size to filter out noise in the data. With a small batch, the gradients are jittery and inconsistent, which causes the loss to stall at a high number like `6.70`. By increasing the batch to `524,288` tokens, we provide the model with a more stable learning signal, which is necessary for competition-level quality.

**Layman's Terms (11-year-old version):**
Imagine you are studying for a giant history test. Before, you were reading only one sentence at a time before trying to guess the whole story. Now you are reading many pages before stopping to think. It takes longer, but you become much smarter.

---

## Current Results Snapshot
| Run ID | Batch Size | Learning Rate | Status | Result |
| :--- | :--- | :--- | :--- | :--- |
| `rtx_2060_safe_run` | 32k | 0.04 -> 0.01 | Stable | ~6.70 (stalled) |
| `rtx_2060_pro_run` | 524k | 0.01 | Historical local attempt | long-running / not a clean local workflow |
| `codex_launch_check` | 65,536 | 0.04 + WD 0.01 | Stable smoke run | final roundtrip `val_bpb=13.0526` |
| `baseline_bigram_off` | 65,536 | 0.04 + WD 0.01 | Stable local compare | preview `val_bpb=11.5889` |
| `baseline_bigram_on` | 65,536 | 0.04 + WD 0.01 | Stable local compare | preview `val_bpb=12.8455` |
| `baseline_tuned_off` | 65,536 | 0.04 + WD 0.01 | Stable 30-step compare | preview `val_bpb=3.9123` |
| `baseline_tuned_on` | 65,536 | 0.04 + WD 0.01 | Stable 30-step compare | preview `val_bpb=3.9131` |
| `baseline_mlp2_local` | 65,536 | 0.04 + WD 0.01 | Stable 30-step control | preview `val_bpb=3.9122` |
| `baseline_mlp3x_local` | 65,536 | MLP3x preset | Stable 30-step pivot | preview `val_bpb=3.9113` |
| `baseline_mlp3x_eval_standard` | 65,536 | MLP3x + standard eval | Stable 30-step eval control | preview `val_bpb=3.9101` |
| `baseline_mlp3x_eval_sliding` | 65,536 | MLP3x + sliding eval | Stable 30-step eval pivot | preview `val_bpb=3.9086` |
| `baseline_mlp3x_roundtrip_int8` | 65,536 | MLP3x + uniform int8 export | Stable 30-step roundtrip control | final roundtrip `val_bpb=4.0610` |
| `baseline_mlp3x_roundtrip_mixed` | 65,536 | MLP3x + mixed int6/int8 export | Stable 30-step roundtrip pivot | final roundtrip `val_bpb=4.0771` |

---

## Baseline vs After Results

Use this section to keep before/after comparisons honest.

### Original Repo Expectation
- **Run Type:** documented repo baseline expectation, not a local rerun
- **Script:** `parameter-golf/train_gpt.py`
- **Hardware:** challenge-scale H100 environment per repo docs
- **Expected Result:** around `~1.2 val_bpb`
- **Why it matters:** this is the closest reference point for the original baseline path, but it is not directly comparable to short local smoke runs on a `2060 Super`

### Initial Local Problem State
- **Run Type:** local Windows baseline behavior before the latest local workflow fixes
- **Observed Problem:** runs appeared to freeze after warmup or early validation
- **Main Cause:** full validation was triggered too early for local development, making the script look dead on a small GPU
- **Takeaway:** this was a workflow/debugging issue, not a meaningful competition score

### After Latest Local Workflow Fix
- **Run Type:** local smoke run after environment repair and training-loop fixes
- **Run ID:** `codex_launch_check`
- **Mode:** `FAST_DEV_RUN=1`
- **Script:** `parameter-golf/train_gpt.py`
- **Config:** `ITERATIONS=3`, `TRAIN_BATCH_TOKENS=65536`, `TRAIN_SEQ_LEN=512`, `VAL_BATCH_SIZE=65536`, `VAL_LOSS_EVERY=1`, `VAL_START_STEP=1`, `VAL_PREVIEW_SEQS=4`
- **Step 3 Full Validation:** `val_loss=20.4868`, `val_bpb=12.1334`
- **Roundtrip Final Eval:** `val_loss=22.0387`, `val_bpb=13.0526`, `eval_time=333105ms`
- **Artifact Size:** `5,019,942` bytes total after int8+zlib export
- **Peak GPU Memory:** `2208 MiB allocated`, `2364 MiB reserved`
- **What this proves:** the environment is repaired, training works, export works, and the old warmup/validation stall is fixed
- **What this does not prove:** competition readiness or leaderboard-level quality

---

## Change 5: Validation Starts Later, But Full Eval Still Exists
**Technical Reasoning:** The local Windows RTX 2060 Super runs were spending a long time at the first validation point immediately after warmup. That was not a real training freeze. It was the script doing a full pass over the huge validation split at step 0 before the first training step, which makes a small GPU look stuck even though it is just busy. We changed the training loop so the first periodic validation starts after step 0 by default, and we added an optional preview validation mode for fast local checks. The final evaluation still runs on the full validation split, so competition-correct reporting is preserved.

**Before Result:**
- Local runs looked frozen right after warmup
- No useful progress signal during the long early validation phase

**After Result:**
- `codex_launch_check` reached training step 1 immediately after startup
- Preview validation completed quickly at steps 1 and 2
- The script now logs when validation starts, so long eval phases are visible instead of looking stuck

**Layman's Terms (11-year-old version):**
Before, the robot finished its practice lap and then tried to read the entire giant homework stack before taking even one real lesson. That made it look frozen. Now it starts learning first, and if you want, it can also do a smaller practice quiz while training. At the very end, it still takes the full big test so the score is fair.

---

## Change 6: Windows Fast-Dev Defaults (No Dummy Warmup, Smaller Preview Checks)
**Technical Reasoning:** The current script does not use `torch.compile` on Windows, so the old 20-step warmup was mostly burning time without improving the real measured training path. We now enable a `FAST_DEV_RUN` default on Windows that skips warmup, starts periodic validation later, uses small preview validation windows during training, and logs when validation begins. Final evaluation still uses the full validation set, and every local shortcut can be overridden with environment variables for competition-style runs.

**Before Result:**
- Local debugging paid the cost of dummy warmup and early full validation
- Small smoke tests still felt slow because too much of the challenge-scale path ran immediately

**After Result:**
- `codex_launch_check` skipped warmup entirely with `warmup_skipped:steps=0`
- Training reached `step:1/3` in about `1398ms`
- Preview validation returned quickly usable feedback instead of forcing the full final eval path at step 0

**Layman's Terms (11-year-old version):**
Before, the AI was doing 20 fake push-ups before class started, then suddenly disappearing into a giant exam with no warning. That wasted time and made it look broken. Now, on your Windows PC, it skips the fake push-ups, tells you when a quiz is starting, and uses tiny practice quizzes while it is learning. When it really matters, it still sits for the full final exam.

---

## Change 7: Weight Decay Added Back In for Better Competition Behavior
**Technical Reasoning:** Several strong record runs improve both quality and quantization by keeping weight values from growing too large. We added configurable weight decay to the local baseline path, using `AdamW` for vector/scalar parameters and decoupled decay inside `Muon` for matrix-shaped parameters. This is a small code change, but it moves the baseline closer to the optimization recipe used by better submissions without forcing a much larger or slower model.

**Before Result:**
- The local baseline path lacked the regularization pattern used by stronger recent submissions
- It was further from the competition recipe even when the code executed correctly

**After Result:**
- The current smoke run logs `weight_decay:0.01` in fast-dev mode
- The optimizer path now matches the intended local-vs-competition split more closely
- This is a directionally good competition-alignment change, but it still needs longer comparative runs before claiming model-quality improvement

**Layman's Terms (11-year-old version):**
Imagine the AI is packing for a trip and keeps stuffing giant, messy clothes into a tiny suitcase. Weight decay is like a coach saying, "Fold your clothes smaller and keep things neat." The AI still keeps the important stuff, but its numbers become tidier, which helps the final compressed model fit the challenge suitcase better.

---

## Change 8: Local Smoke Mode Can Skip the Final Full Eval
**Technical Reasoning:** The local development bottleneck on your `RTX 2060 SUPER` is not the training loop itself. It is the final roundtrip validation over the full validation set, which took about `333s` in the earlier smoke run. We added `SKIP_FINAL_FULL_EVAL` so short debug runs can stop after preview validation and export, while competition-like runs can still keep the full final evaluation path enabled. This separates "fast local debugging" from "real score-checking" instead of forcing both every time.

**Before Result:**
- `codex_launch_check` had to wait for `final_int8_zlib_roundtrip`
- Final roundtrip eval took `333105ms`
- Even tiny smoke runs felt slow because the script always ended with the expensive full evaluation path

**After Result:**
- `baseline_bigram_off` finished with `final_int8_zlib_roundtrip skipped: SKIP_FINAL_FULL_EVAL=1`
- A 10-step local comparison run now finishes after preview validation and export instead of spending several extra minutes on full final eval
- Local smoke runs are now much better suited for everyday debugging on the `2060 Super`

**Layman's Terms (11-year-old version):**
Before, every time you wanted to check whether the robot was learning, it insisted on taking the giant final exam before going home. That made even tiny practice sessions take forever. Now you can tell it, "Skip the giant exam for now, I just want to make sure you are alive and learning."

---

## Change 9: First BigramHash Experiment Added as an Optional Upgrade
**Technical Reasoning:** Stronger Parameter Golf runs often use a lightweight bigram path so the model can learn a little extra from token pairs, not just single tokens. We added an optional hashed bigram embedding path that takes `(previous token, current token)`, hashes the pair into a small table, projects it to model width, and adds it into the token stream before the transformer blocks. The implementation is stable and ablatable via `BIGRAM_ENABLED=0/1`, which is the right shape for experimentation. In the first short local comparison, however, this conservative version underperformed the baseline, so it is documented as a stable experiment, not as a proven improvement.

**Before Result:**
- **Run ID:** `baseline_bigram_off`
- **Mode:** local comparison run with `FAST_DEV_RUN=1`, `SKIP_FINAL_FULL_EVAL=1`
- **Preview Validation:** `val_loss=21.3999`, `val_bpb=11.5889`
- **Peak GPU Memory:** `2208 MiB allocated`, `2364 MiB reserved`
- **Artifact Size:** `5,073,416` bytes total after int8+zlib export
- **Model Params:** `17,059,912`

**After Result:**
- **Run ID:** `baseline_bigram_on`
- **Mode:** same local comparison settings, but `BIGRAM_ENABLED=1`
- **Preview Validation:** `val_loss=23.7203`, `val_bpb=12.8455`
- **Peak GPU Memory:** `2215 MiB allocated`, `2384 MiB reserved`
- **Artifact Size:** `5,552,952` bytes total after int8+zlib export
- **Model Params:** `17,649,736`
- **Takeaway:** the first bigram version is stable but worse than baseline in this short test, so it needs tuning or redesign before it counts as a competition improvement

**Layman's Terms (11-year-old version):**
We gave the AI a tiny extra clue that says, "Do not just look at one word piece, also look at this pair of word pieces together." That idea is smart, but our first version did not help yet. It is like adding a new gear to a bike and finding out it makes the bike a little heavier before we tune it properly.

---

## Change 10: Tuned Bigram Path Became Nearly Neutral Instead of Clearly Harmful
**Technical Reasoning:** The first bigram attempt was too aggressive for the baseline path. It added a random full-strength side signal and trained its new parameters inside the same optimizer buckets as the original model, which likely made the baseline destabilize early. We tuned it in three ways: made the bigram path smaller, normalized and scaled its contribution before adding it to the token stream, and moved its parameters into their own slower `AdamW` optimizer groups. We also changed local smoke validation so a run can still report a final preview metric on the last step even when the full final evaluation is intentionally skipped.

**Before Result:**
- **Run ID:** `baseline_bigram_on`
- **Mode:** short local comparison, older untuned bigram path
- **Preview Validation:** `val_loss=23.7203`, `val_bpb=12.8455`
- **Peak GPU Memory:** `2215 MiB allocated`, `2384 MiB reserved`
- **Artifact Size:** `5,552,952` bytes total after int8+zlib export
- **Takeaway:** clearly worse than the no-bigram baseline in the first short test

**After Result:**
- **Run ID:** `baseline_tuned_off`
- **Mode:** fresh 30-step local comparison with last-step preview enabled
- **Preview Validation:** `val_loss=6.7670`, `val_bpb=3.9123`
- **Peak GPU Memory:** `2208 MiB allocated`, `2364 MiB reserved`
- **Artifact Size:** `3,814,070` bytes total after int8+zlib export
- **Run ID:** `baseline_tuned_on`
- **Mode:** same settings, tuned bigram enabled
- **Preview Validation:** `val_loss=6.7683`, `val_bpb=3.9131`
- **Peak GPU Memory:** `2227 MiB allocated`, `2398 MiB reserved`
- **Artifact Size:** `4,065,772` bytes total after int8+zlib export
- **Takeaway:** the tuned bigram path is now almost neutral, but still slightly behind baseline by `0.0008 val_bpb` in this 30-step local comparison

**Layman's Terms (11-year-old version):**
Before, the new bike gear made the bike noticeably worse. After tuning it, the bike now rides almost the same as the old one, which is progress, but it is still not actually better yet. That means the idea might still be useful, but it has not earned its place in the final build.

---

## Change 11: MLP3x Preset Produced the First Small Positive Pivot
**Technical Reasoning:** The strongest recurring training-side gain in the top records is a wider MLP. Instead of silently changing the whole script, we added an explicit `MLP3X_TUNE=1` preset that switches the model to `MLP_MULT=3` and applies record-inspired optimizer defaults: lower learning rates, higher weight decay, higher Muon momentum, a longer momentum warmup, and gradient clipping. This keeps the baseline path intact while giving us a clean way to compare a more competitive training profile on local hardware.

**Before Result:**
- **Run ID:** `baseline_mlp2_local`
- **Mode:** 30-step local control run with `MLP3X_TUNE=0`
- **Preview Validation:** `val_loss=6.7668`, `val_bpb=3.9122`
- **Peak GPU Memory:** `2208 MiB allocated`, `2364 MiB reserved`
- **Artifact Size:** `3,793,674` bytes total after int8+zlib export
- **Model Params:** `17,059,912`

**After Result:**
- **Run ID:** `baseline_mlp3x_local`
- **Mode:** same settings, but `MLP3X_TUNE=1`
- **Preview Validation:** `val_loss=6.7652`, `val_bpb=3.9113`
- **Peak GPU Memory:** `2615 MiB allocated`, `2750 MiB reserved`
- **Artifact Size:** `5,557,018` bytes total after int8+zlib export
- **Model Params:** `21,778,504`
- **Takeaway:** the MLP3x preset gave a small local improvement of `0.0009 val_bpb` while staying well under the artifact limit on your local workflow

**Layman's Terms (11-year-old version):**
This time the new bike part actually helped a little. We made the model's "thinking room" wider and also tuned how hard we train it, and the result was a tiny but real local improvement. It is not a giant jump yet, but it is the first pivot that moved in the right direction instead of sideways or backward.

---

## Change 12: Sliding Evaluation Gave the Next Small Local Win
**Technical Reasoning:** The standard evaluation path cuts validation text into non-overlapping chunks. That means many scored tokens near the start of each chunk have very little left-context. Sliding evaluation fixes that by using overlapping windows and only scoring the newly exposed suffix tokens from each window. The model itself does not change, but the scored tokens usually get richer context, which improves both `val_loss` and `val_bpb`. We added this behind explicit env vars so local debugging stays fast by default.

**Before Result:**
- **Run ID:** `baseline_mlp3x_eval_standard`
- **Mode:** MLP3x local comparison with standard evaluation
- **Preview Validation:** `val_loss=6.7631`, `val_bpb=3.9101`
- **Peak GPU Memory:** `2615 MiB allocated`, `2750 MiB reserved`
- **Artifact Size:** `5,558,310` bytes total after int8+zlib export

**After Result:**
- **Run ID:** `baseline_mlp3x_eval_sliding`
- **Mode:** same settings, but `EVAL_STRIDE=64`
- **Preview Validation:** `val_loss=6.7606`, `val_bpb=3.9086`
- **Peak GPU Memory:** `2615 MiB allocated`, `3382 MiB reserved`
- **Artifact Size:** `5,562,770` bytes total after int8+zlib export
- **Takeaway:** sliding evaluation improved the local preview result by `0.0015 val_bpb` without changing the trained model

**Layman's Terms (11-year-old version):**
This time we did not make the student smarter. We just gave the student a better exam setup by letting them remember more of the previous page before answering the next question. Same student, slightly better score.

---

## Change 13: Mixed Int6/Int8 Export Cut Size Hard but Hurt the Final Score
**Technical Reasoning:** Our recent local gains were tiny because they mostly affected training or evaluation during short preview runs. To chase a bigger real competition-style gain, we targeted export instead. The idea was simple: keep the most sensitive embedding weights at `int8`, but quantize the large transformer block matrices more aggressively to `int6`. That should shrink the saved model and maybe reduce post-quantization damage enough to help the final roundtrip score. We implemented an opt-in mixed export path with per-tensor quantization metadata so the loader knows which tensors were saved as `int8` versus `int6`.

**Before Result:**
- **Run ID:** `baseline_mlp3x_roundtrip_int8`
- **Mode:** 30-step local full roundtrip control with `MIXED_QUANT_MODE=0`
- **Full Validation Before Export:** `val_loss=6.7767`, `val_bpb=4.0136`
- **Final Roundtrip Validation:** `val_loss=6.8568`, `val_bpb=4.0610`
- **Artifact Size:** `5,556,791` bytes total after uniform `int8+zlib` export
- **Quantized Tensor Mix:** `55` int8 tensors, `0` int6 tensors

**After Result:**
- **Run ID:** `baseline_mlp3x_roundtrip_mixed`
- **Mode:** same settings, but `MIXED_QUANT_MODE=1`
- **Full Validation Before Export:** `val_loss=6.7758`, `val_bpb=4.0130`
- **Final Roundtrip Validation:** `val_loss=6.8840`, `val_bpb=4.0771`
- **Artifact Size:** `2,998,588` bytes total after mixed `int6/int8+zlib` export
- **Quantized Tensor Mix:** `1` int8 tensor, `54` int6 tensors
- **Takeaway:** this export path crushed the file size, but it made the final roundtrip score worse by `0.0161 val_bpb`, so it is not a winner yet

**Layman's Terms (11-year-old version):**
We tried squeezing the suitcase much harder so the model would take up less space. That part worked really well. The suitcase got much smaller. But we squeezed the clothes so hard that they came out wrinkled, and the model performed worse after being unpacked. So this version saves space, but it damages the model too much to be our final choice.
