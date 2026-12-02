# mongo-read-concern-enum

People choosing a read concern the deployment supports.

The concern is local, majority, or snapshot.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mongo-read-concern-enum
```

Manual:

```bash
cp -r skills/mongo-read-concern-enum ~/.claude/skills/mongo-read-concern-enum
```

## Command

```bash
python skills/mongo-read-concern-enum/scripts/check.py check skills/mongo-read-concern-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
