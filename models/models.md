# Models used in the AI Masterclasses

These weights are **vendored** in this directory so the lessons run fully offline — no
download or network access is required during class. This file records *where each file
came from* so it can be re-obtained, qualified, or updated.

The Llama files are Meta **Llama 3.2 Instruct** models; the Gemma file is Google **Gemma 4
12B Instruct** (quantization-aware-trained). All are **GGUF** format, served via `llama.cpp`
(`llama-cpp-python`). The Llama weights are governed by the [Llama 3.2 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_2/LICENSE);
the Gemma weights by the [Gemma Terms of Use](https://ai.google.dev/gemma/terms).

| File (in this dir) | Model | Quant | Approx. size | Used in |
|---|---|---|---|---|
| `llama-3.2-1b-instruct-q4_k_m.gguf` | Llama 3.2 1B Instruct | Q4_K_M | ~770 MB | 1.2, 1.3, V2 1.0/1.1 (small model) |
| `llama-3.2-3b-instruct-f16.gguf` | Llama 3.2 3B Instruct | F16 (unquantized) | ~6.4 GB | 1.2, 1.3 (default) |
| `gemma-4-12b-it-qat-q4_0.gguf` *(symlink)* | Gemma 4 12B Instruct | Q4_0 (QAT) | ~7.0 GB | V2 1.1 (large/"thinking" model) |

> **Note on the Gemma file:** it is a **symlink** into a local LM Studio cache, not a vendored
> copy, so it is not committed (the `*.gguf` gitignore covers the symlink). To make the V2
> lessons fully portable on another machine, replace the symlink with a real copy of the GGUF
> (see source below). The lessons resolve it by the in-repo name `gemma-4-12b-it-qat-q4_0.gguf`,
> never by an absolute user path.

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

### Gemma 4 12B (Google, QAT GGUF via LM Studio community)
The `gemma-4-12b-it-qat-q4_0.gguf` symlink points at Google's **Gemma 4 12B Instruct**
quantization-aware-trained int4 GGUF (the `Q4_0` QAT build), obtained from the LM Studio
community conversion. The GGUF identifies its architecture as `gemma4` and reports a 262k-token
training context. QAT recovers most of the quality lost to 4-bit quantization, so a ~7 GB file
runs a 12B model comfortably on a 16 GB GPU. Requires a current llama.cpp build that knows the
`gemma4` architecture (verified on `llama-cpp-python` 0.3.23).

- Upstream model — Google Gemma 4 12B Instruct (Hugging Face, gated; accept the Gemma terms)
- QAT GGUF (what's symlinked here) — `lmstudio-community/gemma-4-12B-it-QAT-GGUF`, file
  `gemma-4-12B-it-QAT-Q4_0.gguf`

To vendor a real copy instead of the symlink (requires network — not needed in class):

```bash
huggingface-cli download lmstudio-community/gemma-4-12B-it-QAT-GGUF \
  --include "*Q4_0.gguf" --local-dir ./
# then rename the downloaded file to: gemma-4-12b-it-qat-q4_0.gguf
```

> **Defense-use note:** "open weights" is not automatically "approved for our environment."
> Qualify model provenance (source repo, license, supply-chain trust) like any other
> vendored component before deploying. See Lesson 1.1, §5.
