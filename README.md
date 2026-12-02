# ticket-fact-note

People writing down what a parking ticket actually says.

The ticket number, date, and amount are copied from the ticket. The note does not say dismiss.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/ticket-fact-note
```

Manual:

```bash
cp -r skills/ticket-fact-note ~/.claude/skills/ticket-fact-note
```

## Command

```bash
python skills/ticket-fact-note/scripts/check.py check skills/ticket-fact-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
