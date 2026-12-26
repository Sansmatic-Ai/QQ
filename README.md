# QQ — Parallel Local LLM Benchmark on GitHub Actions

Runs **3 models in parallel** (each on its own free GitHub Actions machine: 4 vCPU, 16 GB RAM, CPU-only) on the exact same complex task, then saves all 3 answers side-by-side so you can go to sleep and compare them later.

## Models Included

| Model | Quant | Approx. Size | Architecture |
|---|---|---|---|
| **Qwen2.5-Coder-7B-Instruct** | `Q4_K_M` | ~4.68 GB | Dense 7B coding model |
| **Qwen2.5-Coder-14B-Instruct** | `Q4_K_M` | ~8.99 GB | Dense 14B coding model |
| **Qwen3-30B-A3B** | `Q2_K` | ~10.91 GB | MoE (30B total / 3B active per token) |

> **Why models aren't stored in GitHub Actions Cache:** GitHub caps cache storage at **10 GB per repository** (shared across all parallel jobs). Together these 3 models are ~24.6 GB, so only the small `llama.cpp` runner (~25 MB) is cached, while each job clears unused pre-installed tools and downloads its own model fast from Hugging Face.

## How to Run an Experiment

1. Open **`task.txt`** in this repo and replace it with whatever complex coding/reasoning prompt you want to test (and commit the change).
2. Go to the **Actions** tab → click **Compare 3 Local LLMs (Parallel)**.
3. Click **Run workflow**:
   - Leave `task_override` blank to use `task.txt` (or paste a quick prompt there).
   - Keep `ctx_size` at **`4096`** unless you know you need smaller/larger (4096 is the safe sweet spot for `Qwen3-30B-A3B` on 16 GB RAM).
   - Choose `max_tokens` (default **`3072`**).
   - Choose `qwen3_reasoning` (`on` lets Qwen3 think inside `<think>` tags; `off` gives direct answers faster).
4. Go to sleep — each job can run for up to **6 hours**.
5. When it finishes, open the new folder under **`results/`** in this repo (or check the workflow's **Summary** tab and downloadable **Artifacts**):
   - `SUMMARY.md` — side-by-side table (status, download time, inference time, word count)
   - `<model-id>.md` — full answer from each model
   - `<model-id>.perf.log` — speed & timing metrics from `llama.cpp`
   - `<model-id>.memory.log` — periodic RAM usage snapshots
