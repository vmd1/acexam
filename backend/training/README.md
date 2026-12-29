# Training/serving pipeline (Mac-native)

Everything in this directory runs on the host Mac, not in Docker — MLX is
Metal-backed (Apple Silicon only), and the rest of the stack runs in Linux
containers (see the root `docker-compose.yml`).

- `assemble_dataset.py` / `train_lora.py` / `evaluate.py` — the offline
  LoRA fine-tuning pipeline (§6.5). Still runnable by hand.
- `agent.py` — the long-running process with three jobs:
  1. Drives the above from admin UI "Request training" clicks (polls the
     `training_jobs` table).
  2. Dynamically loads/evicts `mlx_lm.server` processes on demand as
     marking requests arrive, capped at `MAX_CONCURRENT_SERVERS` residents
     at once (least-recently-used model evicted to make room) — with dozens
     of `live` spec codes and one Mac's worth of unified memory, keeping
     everything permanently loaded doesn't fit.
  3. A janitor sweep that stops anything no longer `live`, drops (without
     restarting) anything that crashed, and proactively evicts anything
     idle past `IDLE_EVICT_SECONDS`.
