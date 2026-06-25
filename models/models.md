# Models used in the AI Masterclasses

These weights are **vendored** in this directory so the lessons run fully offline — no
download or network access is required during class. This file records *where each file
came from* so it can be re-obtained, qualified, or updated.

Both are Meta **Llama 3.2 Instruct** models in **GGUF** format, served via `llama.cpp`
(`llama-cpp-python`). They are governed by the [Llama 3.2 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_2/LICENSE).

| File (in this dir) | Model | Quant | Approx. size | Used in |
|---|---|---|---|---|
| `llama-3.2-1b-instruct-q4_k_m.gguf` | Llama 3.2 1B Instruct | Q4_K_M | ~770 MB | 1.2, 1.3 (low-fi option) |
| `llama-3.2-3b-instruct-f16.gguf` | Llama 3.2 3B Instruct | F16 (unquantized) | ~6.4 GB | 1.2, 1.3 (default) |

## Sources

### Upstream weights (Meta, official)
- Llama 3.2 1B Instruct — https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct
- Llama 3.2 3B Instruct — https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct

Access to the Meta repos is gated (accept the license on Hugging Face).

### GGUF conversions (what's vendored here)
The vendored `.gguf` files are llama.cpp conversions/quantizations of the Meta weights,
matching the files published in the `bartowski` GGUF repos:

- 1B GGUF — https://huggingface.co/bartowski/Llama-3.2-1B-Instruct-GGUF
  - file: `Llama-3.2-1B-Instruct-Q4_K_M.gguf`
- 3B GGUF — https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF
  - file: `Llama-3.2-3B-Instruct-f16.gguf`

Re-download example (requires the `huggingface_hub` CLI and network access — not needed
in class):

```bash
huggingface-cli download bartowski/Llama-3.2-1B-Instruct-GGUF \
  --include "Llama-3.2-1B-Instruct-Q4_K_M.gguf" --local-dir ./

huggingface-cli download bartowski/Llama-3.2-3B-Instruct-GGUF \
  --include "Llama-3.2-3B-Instruct-f16.gguf" --local-dir ./
```

> **Defense-use note:** "open weights" is not automatically "approved for our environment."
> Qualify model provenance (source repo, license, supply-chain trust) like any other
> vendored component before deploying. See Lesson 1.1, §5.
