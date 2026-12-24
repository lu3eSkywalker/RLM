# RLM — Building a Recursive Language Model from Scratch

A hands-on Python notebook implementing a **Recursive Language Model (RLM)** from scratch, based on the paper [*Recursive Language Models*](https://arxiv.org/abs/2512.24601) by Alex Zhang, Tim Kraska & Omar Khattab (MIT CSAIL).

## What is RLM?

Standard LLMs struggle with long-context tasks: as context grows, "context rot" degrades accuracy and the model's context window becomes a hard ceiling. RLM flips the script — instead of stuffing all the data into the prompt, it stores the context as a **Python variable inside a REPL** and lets the LLM **write code** to explore and process it. The model never sees the raw data; it only sees the output of its own code.

For tasks requiring understanding (not just counting), RLM supports **recursive sub-LLM calls** (`llm_query()`), where a sub-LLM analyzes a focused chunk of context and returns a summary — again without bloating the parent's context window.

## What this notebook does

1. **Demonstrates long-context failure** — a vanilla LLM fails to count engineers in Tokyo within a 5,000-entry noisy dataset (answers 13, ground truth 40).
2. **Builds an RLM from scratch** — the REPL environment, the agent loop, recursive sub-LLM calls, and the `FINAL()` answer protocol.
3. **Compares vanilla LLM vs RLM** on the same task — RLM correctly answers 40 in just 2 iterations.
4. **Shows recursive sub-LLMs** on a semantic task: analyzing 500 cybersecurity incidents across 12 organizations, producing per-org risk analyses plus a comparative summary.
5. **Scale test** — RLM correctly counts 146 engineers in Tokyo across 20,000 entries (~1 MB) in 2 iterations, with none of the data entering the model's context window.

## Notebook structure

| Part | Description |
|------|-------------|
| Part 0: Setup | Gemini API client, `llm_call()` helper, root & sub models |
| Part 1: Long Context Fails | Synthetic dataset (people/professions/cities); vanilla LLM attempt |
| Part 2: REPL Environment | `RLMRepl` class — `context` variable, `FINAL()`, `llm_query()`, `execute()` |
| Part 3: Agent Loop | `RLM_SYSTEM_PROMPT` and `run_rlm()` — LLM writes code, REPL runs it, loop until `FINAL()` |
| Part 4: Run the RLM | Count engineers in Tokyo — RLM gets 40/40 |
| Part 5: Sub-LLMs | Cybersecurity incident analysis across 12 organizations using `llm_query()` |
| Part 7: Scale Test | 20,000 entries (~1 MB) — RLM gets 146/146 |
| RLM Recap | Diagram, paper results, resources |

## Core components

### `RLMRepl`
A Python execution environment where the long `context` lives as a variable (not in the LLM prompt). The model writes code that runs here. `print()` output is captured and returned to the model. Provides:
- `FINAL(answer)` — submit the final answer
- `llm_query(query, sub_context)` — recursive sub-LLM call on a focused chunk
- Standard Python tools (`re`, `json`, `len`, `sum`, etc.)

### `run_rlm(query, context, max_iterations, verbose)`
The agent loop:
1. Sends the query (small, context-free) to the root LLM with the system prompt
2. LLM writes Python code to explore the `context` variable
3. Code executes in the REPL; output is captured
4. Output is fed back to the LLM
5. Repeats until `FINAL()` is called or max iterations reached

### Key insight
- **Code** handles what code is good at: parsing, grouping, counting, filtering, calculating.
- **Sub-LLMs** handle what LLMs are good at: understanding, summarizing, identifying risks.
- **The root LLM** orchestrates: decides what to inspect, which chunks to delegate, how to combine findings.

## Requirements

- Python 3
- `google-genai` SDK
- A `GEMINI_API_KEY` environment variable (Google Gemini API key)

Install the dependency:

```bash
pip install google-genai
```

## How to run

1. Open `RLM_Implementation.ipynb` in Jupyter, Colab, or VS Code.
2. Set your `GEMINI_API_KEY` as an environment variable (the notebook reads it in Part 0).
3. Run the cells top to bottom.

> ⚠️ This notebook makes live calls to the Gemini API, so running it will incur usage according to your Google AI account.

## Results at a glance

| Task | Dataset | Vanilla LLM | RLM |
|------|---------|-------------|-----|
| Count engineers in Tokyo | 5,000 entries (~266 KB) | ❌ 13 (truth: 40) | ✅ 40 (2 iterations) |
| Count engineers in Tokyo | 20,000 entries (~1 MB) | — (out of scope) | ✅ 146 (2 iterations) |
| Cybersecurity analysis | 500 incidents, 12 orgs | — | ✅ Per-org risk report + comparative summary |

## Resources

- **Paper**: [arxiv.org/abs/2512.24601](https://arxiv.org/abs/2512.24601)
- **Official code**: [github.com/alexzhang13/rlm](https://github.com/alexzhang13/rlm)
- **Prime Intellect blog**: [primeintellect.ai/blog/rlm](https://primeintellect.ai/blog/rlm)
- **Alex Zhang's blog**: [alexzhang13.github.io/blog/2025/rlm/](https://alexzhang13.github.io/blog/2025/rlm/)

## License

This notebook is an educational implementation of the RLM paper. See the original paper and official code for academic attribution.