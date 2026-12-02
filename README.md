# content-type-enum

People setting a content type the API documents.

The content type is application/json or application/problem+json.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/content-type-enum
```

Manual:

```bash
cp -r skills/content-type-enum ~/.claude/skills/content-type-enum
```

## Command

```bash
python skills/content-type-enum/scripts/check.py check skills/content-type-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
