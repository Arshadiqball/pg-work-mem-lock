# pg-work-mem-lock

People setting work_mem from the capacity note.

The work_mem number is the one in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-work-mem-lock
```

Manual:

```bash
cp -r skills/pg-work-mem-lock ~/.claude/skills/pg-work-mem-lock
```

## Command

```bash
python skills/pg-work-mem-lock/scripts/check.py check skills/pg-work-mem-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
