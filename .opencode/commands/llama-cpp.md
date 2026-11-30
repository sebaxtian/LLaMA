---
description: Query the read-only llama.cpp specialist for verified flags, specifications, and configurations from local llama.cpp/.
agent: llama-cpp
---

Load the `llama-cpp-docs` skill.

Answer the following `llama.cpp` technical question strictly read-only, verifying every flag, default value, specification, and documentation reference directly against the local `llama.cpp/` checkout:

$ARGUMENTS

Output requirements:

1. Direct, factual answer in the language of the query.
2. Verified flags, environment variables, defaults, and constraints (never guessed from memory).
3. Exact relative file citations under `llama.cpp/`.
4. Explicit notice if any requested option does not exist in this local checkout.
