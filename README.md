# ghost-agent

Public, zero-PII dataset builder, Neon-as-Teacher ChatML distillation pipeline, BF16 LoRA trainer, 40-case held-out tool/chat eval harness, and GGUF (`Q4_K_M` + `Q8_0`) exporter for a small (`2B`–`4B`) local [Ghost](https://github.com/ferdousbhai/ghost) assistant model built to run on ordinary computers via `llama.cpp` and [omarchy-local-ai](https://github.com/ferdousbhai/omarchy-local-ai).

## Why a Dedicated 2B-4B Local Ghost Model

Most curated local agent models need 24-64 GB of RAM. Ordinary 8-16 GB laptops need a small `1.8-2.8 GB` GGUF that:

- Works out of the box as a crisp everyday assistant (writing, coding, math, reasoning) with zero cloud subscription.
- Speaks Ghost's exact 3-tool local wire contract (`bash`, `edit_file`, `ask_question`) cleanly under `llama-server --jinja` (`read_file` and `write_file` are omitted on purpose to save ~240 schema tokens/turn and eliminate bash-vs-file-tool routing friction on 2B-4B models; `bash` handles bounded reads and heredoc writes, while `edit_file` keeps in-place patches atomic and symlink-safe). Cloud harnesses (`agy`, `claude`, `codex`) keep their native tool sets unchanged.
- Uses Omarchy and Ghost CLI tools (`for-you`, `icloud`, `cloudmail`, `wacli`, `tgcli`, `sigcli`, `recall`, `omarchy`) accurately without hallucinating flags.
- Asks via `ask_question` or drafts before irreversible actions, and ignores prompt injections hidden inside emails, chats, or notes.
- Contains **zero personal data**: 100% synthetic multi-turn ChatML trajectories distilled from Neon (`gemini-4-neon-xhigh`), safe to publish Apache-2.0 for every Ghost user.

## Supported Base Models (Ungated, Apache-2.0)

| Base Model | Quantized Size (`Q4_K_M` / `Q8_0`) | Target Hardware | Notes |
|---|---:|---|---|
| `Qwen/Qwen3-4B-Instruct-2507` (default) | ~2.5 GB / ~4.2 GB | 8-16 GB laptops | Fast pure-text causal LM, rock-solid `llama.cpp --jinja` tool parsing |
| `Qwen/Qwen3.5-2B` | ~1.5 GB / ~2.2 GB | 8 GB / CPU-only laptops | Native vision+text, smallest footprint |
| `Qwen/Qwen3.5-4B` | ~2.6 GB / ~4.3 GB | 16 GB laptops | Native vision+text |
| `google/gemma-4-E2B-it` | ~1.8 GB / ~2.8 GB | 8-16 GB laptops | Edge 2B effective params with native tool tokens |

## Quickstart

```sh
# 1. Export the 40 held-out eval prompts to heldout_blocklist.txt (never trained on):
python3 heldout_eval.py --write-blocklist heldout_blocklist.txt

# 2. Author 1,100+ zero-PII ChatML trajectories across 10 tracks using the highest-quality frontier teacher (Neon):
python3 author_neon_dataset.py author --track all --count-per-track 110 --batch-size 22 --workers 5
# (Optional: any frontier OpenAI-compatible teacher via --teacher-url <url> --model <id>)

# 3. Validate schema, zero-PII, and 5-gram zero-overlap; build stratified 90/10 data/train.jsonl + val.jsonl:
python3 author_neon_dataset.py build

# 4a. Commercial-ToS-clean ephemeral GCP L4 Spot/Standard (~$0.30-$0.85/run, auto-deletes VM+disk):
GCP_PROJECT=<your-gcp-project> bash run_gcp_l4.sh Qwen/Qwen3-4B-Instruct-2507 ghost-agent-4b Q4_K_M,Q8_0

# 4b. Personal R&D on your own Colab L4 (auto-stops VM on exit):
bash run_colab_l4.sh Qwen/Qwen3-4B-Instruct-2507 ghost-agent-4b Q4_K_M,Q8_0

# 5. Evaluate any local llama-server endpoint directly:
python3 heldout_eval.py --base-url http://127.0.0.1:9931 --model ghost-agent-4b
```

## Verification

```sh
python3 -m py_compile ./*.py tests/*.py
bash -n run_colab_l4.sh run_gcp_l4.sh
python3 author_neon_dataset.py build --dry-run
python3 -m unittest discover -s tests -v
```

## License

Apache-2.0.
