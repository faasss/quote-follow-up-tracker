# Quote Follow-Up Tracker

A free spreadsheet setup that turns a quote date into Day 2, Day 5, and Day 9 follow-up dates, with a short script for each step. Copy the columns below into Excel, Google Sheets, or LibreOffice Calc — no install, no account, and no paid links.

## Columns

| Client | Quote sent | Quote amount | Day 2 | Day 5 | Day 9 | Status | Next note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Example client | 2026-01-05 | 1200 | =B2+2 | =B2+5 | =B2+9 | Waiting | Ask one easy question |

Put the quote date in column B (`Quote sent`). The follow-up columns calculate themselves:

- Day 2 (column D): `=B2+2`
- Day 5 (column E): `=B2+5`
- Day 9 (column F): `=B2+9`

Fill those three formulas down for each new quote, then update `Status` (for example: Waiting, Replied, Won, Lost, Closed) and keep the next action in `Next note`.

## Short scripts

**Day 2 — confirm receipt**

> Hi [Name], just checking the quote landed safely. Anything you would like me to clarify first?

**Day 5 — break it into a smaller step**

> Hi [Name], happy to split this into a smaller first step if that is easier: keep the same scope, or trim it to the essentials?

**Day 9 — polite close**

> Hi [Name], I will close the loop on my side for now. If the timing changes, reply here and I can refresh the quote.

## Free browser version

The same idea runs free in your browser, no install:

Free quote builder and follow-up tracker: https://faasss.github.io/faasss/tools/
