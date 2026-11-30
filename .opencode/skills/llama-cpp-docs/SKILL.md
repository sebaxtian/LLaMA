---
name: llama-cpp-docs
description: Navigation map and zero-guessing verification protocol for querying documentation, CLI flags, server APIs, and configurations inside the local llama.cpp/ checkout.
---

# Skill: `llama.cpp` Documentation & Source Navigation (`llama-cpp-docs`)

Use this skill whenever answering technical questions about `llama.cpp` features, CLI parameters, server configurations, GGUF handling, multimodal execution, or official documentation.

## 1. Authoritative Lookup Map (Local `llama.cpp/`)

Never rely on static memorized flag lists. Locate the ground truth directly inside the local `llama.cpp/` checkout using this directory map:

| Topic                                                 | Primary Source Paths under `llama.cpp/`                                                                           |
| :---------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Global & Shared CLI Flags / Env Vars**              | `llama.cpp/common/` (argument parser, sampling, speculative, chat templates)                                      |
| **HTTP Server (OpenAI-Compatible API)**               | `llama.cpp/tools/server/` (README and server source)                                                              |
| **CLI, Benchmarks, Perplexity, Quantize, Fit-Params** | `llama.cpp/tools/` (`main`/`cli`, `llama-bench`, `perplexity`, `quantize`, `fit-params`, `gguf-split`, `imatrix`) |
| **Multimodal (`mmproj`, Vision/Audio)**               | `llama.cpp/tools/mtmd/` and `llama.cpp/docs/`                                                                     |
| **Speculative Decoding & Draft Models**               | `llama.cpp/common/` and `llama.cpp/tools/` (`speculative*`)                                                       |
| **Official Technical Guides & Backends**              | `llama.cpp/docs/` and `llama.cpp/README.md`                                                                       |
| **Public C API & Core Engine**                        | `llama.cpp/include/` and `llama.cpp/src/`                                                                         |
| **GGML Tensor & Hardware Backends (CUDA/CPU)**        | `llama.cpp/ggml/`                                                                                                 |
| **GGUF Metadata & HF Conversion**                     | `llama.cpp/gguf-py/`, `llama.cpp/convert_*.py`, `llama.cpp/conversion/`                                           |
| **Chat Templates & Structured Grammars**              | `llama.cpp/models/` and `llama.cpp/grammars/`                                                                     |
| **Build System & Presets**                            | `llama.cpp/CMakeLists.txt`, `llama.cpp/CMakePresets.json`, `llama.cpp/docs/`                                      |

## 2. Zero-Guessing Verification Protocol

1. **Locate First:** Search by flag name, feature keyword, or tool directory inside `llama.cpp/` before formulating any answer.
2. **Code Beats Prose:** Verify exact CLI flag spelling (`--flag` / `-f`), associated environment variable (`LLAMA_ARG_*`), value type, default value, valid values/ranges, and incompatibilities directly in source definitions whenever available.
3. **Cross-Check Documentation:** Pair verified definitions with the corresponding usage notes or examples in `llama.cpp/docs/` or tool-specific `README.md` files.
4. **Never Extrapolate:** If a flag, alias, or behavior cannot be found in the local checkout, explicitly state `Not found in local llama.cpp/ checkout` and suggest the closest verified alternative if one exists.

## 3. Standard Output Format

Structure every technical answer cleanly and concisely:

1. **Direct Answer:** Clear, factual answer to the question.
2. **Verified Specifications / Flags:** Compact table with exact `Flag / Option`, `Env Var` (if any), `Type / Values`, `Default`, and `Behavior`.
3. **Constraints & Caveats:** Required companion flags, mutual exclusions, hardware/VRAM notes, or differences between `llama-server`, `llama-cli`, and `llama-bench`.
4. **Local Sources Cited:** Exact relative paths under `llama.cpp/` inspected to produce the answer.
