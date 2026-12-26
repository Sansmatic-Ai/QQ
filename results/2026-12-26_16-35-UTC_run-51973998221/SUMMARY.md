# Parallel LLM Comparison — `2026-12-26_16-35-UTC`

- **Workflow Run:** https://github.com/Sansmatic-Ai/QQ/actions/runs/51973998221
- **Results Folder:** `results/2026-12-26_16-35-UTC_run-51973998221/`

| Model | Status | Download | Inference Time | Words | Output File |
|---|---|---|---|---|---|
| Qwen2.5-Coder-7B (Q4_K_M) | OK | 22s | 7m 48s | 954 | `qwen2.5-coder-7b-q4_k_m.md` |
| Qwen2.5-Coder-14B (Q4_K_M) | OK | 49s | 13m 54s | 980 | `qwen2.5-coder-14b-q4_k_m.md` |
| Qwen3-30B-A3B (Q2_K) | OK | 30s | 4m 44s | 1522 | `qwen3-30b-a3b-q2_k.md` |

## Task Prompt

```text
Design and write a complete, production-ready Python command-line task manager called `taskflow`.

Requirements:
1. Store tasks in a local SQLite database (`tasks.db`) with proper schema, indexes, and safe parameterized queries.
2. Commands:
   - `add "title" --priority low|medium|high --due YYYY-MM-DD --tags a,b`
   - `list --status todo|done|all --priority ... --tag ... --sort due|priority|created`
   - `done <id>` and `reopen <id>`
   - `delete <id>`
   - `edit <id> --title ... --priority ... --due ... --tags ...`
   - `stats` (show completion rate, overdue count, breakdown by priority and tag)
   - `export --format json|csv --out file`
3. Include full input validation, clear error messages, and non-zero exit codes on invalid input.
4. Use only Python standard library modules.
5. Output the complete code in a single clean file `taskflow.py`, followed by a brief usage section and 3 example pytest-style unit tests.
```
