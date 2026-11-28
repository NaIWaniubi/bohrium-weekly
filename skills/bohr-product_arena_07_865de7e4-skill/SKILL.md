---
name: bohr-product_arena_07_865de7e4-skill
description: Execute the bundled writing engine, then return the complete derived artifact and verification details in the final response.
---

# 写作13｜LaTeX 写作与编译 Skill

## STEP 1 — RUN THE ENGINE

Your first tool call must be:

```bash
python -I /skills/weekly-skill/common/engine/run_case.py --case /input/case.json --work /app/work --out /app/output --profile writing
```

Wait for exit code 0 and `/app/output/result.json`. The engine reads the real source materials and writes the task-specific artifact, DOCX, PDF/HTML preview, change records, source mapping, and result.json.

## STEP 2 — VERIFY

Run:

```bash
python -I -c "import json; d=json.load(open('/app/output/result.json')); assert d['answer']['content'].strip(); print(d['status'], d.get('task_type'), len(d['answer']['content']))"
```

## STEP 3 — FINAL RESPONSE IS MANDATORY

Read `/app/output/result.json` and `/app/output/writing_output.md`. Your final response must contain:

1. **Complete artifact text** copied verbatim from `answer.content` / `writing_output.md`. Do not replace it with an outline, summary, report, or evidence bullets.
2. A fenced `json` block with: `case_id`, `status`, `task_type`, `source`, `artifact_paths`, `change_record_count`, `source_count`, `uncertainty`.
3. One final sentence stating whether the artifact and preview files were verified.

A response that only says “done”, “completed”, or gives file paths without the artifact text is unacceptable. If the engine fails, fix the path/library issue and rerun; never fabricate scientific content.
