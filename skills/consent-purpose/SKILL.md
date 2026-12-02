---
name: consent-purpose
description: "The label includes the purpose. In the EU the box is not prechecked. Use when writing a consent checkbox, a signup form, or a marketing opt-in."
license: MIT
---

# Consent checkbox

The purpose appears in the label. If the region is EU, prechecked is false.

This is for People writing a checkbox label. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the purpose and the region.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "purpose": "monthly invoice note",
  "region": "EU",
  "prechecked": false,
  "label": "Email me the monthly invoice note."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the label and whether it is prechecked.

Ask: Ship it, or change it?
