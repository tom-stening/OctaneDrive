<!-- runtime-guard-wsl-seed:start -->
## Cross-Repo WSL Crash Resolution Workflow

Use `/home/thomas_stening/runtime-guard` as a reference for WSL crash mitigation patterns.

Rules:
1. Do not copy/paste code from `runtime-guard`.
2. Reimplement ideas natively for this repository and its constraints.
3. Produce concrete output every time this workflow is invoked:
   - One local implementation attempt in this repo
   - One validation result (test/repro/benchmark evidence)
   - One improvement suggestion to feed back into `runtime-guard`

Definition of done:
- Adaptation attempted in this repo
- Evidence captured
- Feedback note prepared for runtime-guard
<!-- runtime-guard-wsl-seed:end -->

## Shared GPU queue (Tom, 22 Dec 2026)

Every project shares the GPUs on Tom's desktop through one queue, `gpuq`. Start any job there that uses a GPU (model training, local models in Ollama or llama-server, CUDA rendering or transcription) with `gpuq run --name <job> --repo <repo> --commit-gb <GB> -- <command>`. Never start GPU work directly, and never stop another project's job. Run `gpuq status` first to see who holds the GPUs and who is waiting. The rules and options live in `ops/gpu-queue/README.md` in tom-stening/localAgent. Cloud sessions have no GPU, so this applies only to work on the desktop.
