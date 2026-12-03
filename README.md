# kb-article-steps

People turning a fixed ticket into a help article.

Every step is copied from the resolved ticket.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/kb-article-steps
```

Manual:

```bash
cp -r skills/kb-article-steps ~/.claude/skills/kb-article-steps
```

## Command

```bash
python skills/kb-article-steps/scripts/check.py check skills/kb-article-steps/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
