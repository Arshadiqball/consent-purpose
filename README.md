# consent-purpose

People writing a checkbox label.

The purpose appears in the label. If the region is EU, prechecked is false.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/consent-purpose
```

Manual:

```bash
cp -r skills/consent-purpose ~/.claude/skills/consent-purpose
```

## Command

```bash
python skills/consent-purpose/scripts/check.py check skills/consent-purpose/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
