---
name: kb-article-steps
description: "Copies steps from the resolved ticket. Use when writing a help article, a how-to, or an internal answer."
license: MIT
---

# Help article steps

Every step is copied from the resolved ticket.

This is for People turning a fixed ticket into a help article. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the resolution. Copy the steps that fixed it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "ticket": "Open settings. Turn on the total check. Save the form.",
  "lines": [
    "Open settings",
    "Turn on the total check",
    "Save the form"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the steps.

Ask: Ship it, or change it?
