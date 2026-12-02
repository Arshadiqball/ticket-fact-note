---
name: ticket-fact-note
description: "Checks a parking-ticket note against the ticket. Use when organizing a ticket before you decide what to do."
license: MIT
---

# Ticket fact note

The ticket number, date, and amount are copied from the ticket. The note does not say dismiss.

This is for People writing down what a parking ticket actually says. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Ticket number 771. Meter 14. Amount 45. Date 2026-02-07.",
  "anchor": "ticket number",
  "fact": "meter 14",
  "draft": "Ticket number 771 at meter 14 was 45 on 2026-02-07. These are the facts on the ticket."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
