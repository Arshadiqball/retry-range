# retry-range

People keeping retries inside a small cap.

The count is an integer from 0 to 3.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/retry-range
```

Manual:

```bash
cp -r skills/retry-range ~/.claude/skills/retry-range
```

## Command

```bash
python skills/retry-range/scripts/check.py check skills/retry-range/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
