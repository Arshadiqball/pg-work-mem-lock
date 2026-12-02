---
name: pg-work-mem-lock
description: "Checks that work_mem is the number in the capacity note. Use when writing a Postgres memory setting."
license: MIT
---

# work_mem

The work_mem number is the one in the note.

This is for People setting work_mem from the capacity note. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "note work mem 64",
  "anchor": "work mem",
  "draft": "Set work mem to 64."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
