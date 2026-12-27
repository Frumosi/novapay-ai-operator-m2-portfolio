---
name: reconcile
description: Reconcile NovaPay's payouts export with the Prairie Mesa Bank statement, payout by payout, list every difference with both values and both sources, and prepare a draft message to Rachel Kim, the same way every week.
---

# Reconcile

A recipe your agent follows for the weekly bank check, so every difference is listed with both sides and nobody guesses
which one is right, whoever prepares it.

## When to use
When someone asks for "the bank check", "the reconciliation", to compare the bank statement with our payouts, or types
`/reconcile`.

## Steps
1. Read `POLICY.md`, `CLAUDE.md` (its "Reconciliation rules" section) and `kit/m2/rachel-note.md`.
2. Get the bank's side. If the statement is already saved in `kit/m2/` (for example
   `kit/m2/prairie-mesa-statement-7190.csv`), use it. If not, open the bank portal at https://bank.novapayus.com, stop at
   the sign-in page and let a person sign in (username, password and code). Then use the bank's "Download CSV" button and
   save the file in `kit/m2/` exactly as the bank gives it.
3. Compare it with the payouts export (`kit/m2/novapay-payouts-export.csv`) line by line, by payout number. Check the
   amount, date, merchant and last four digits, and note any payout that is in one file only.
4. Save the table as `briefings/reconciliation-<week>.md`: one row per difference with both values and both sources (file
   and line, or "not on the statement"), the total of the differences, and everything that matched in one line.
5. Tick every line of the "Done when" list in `kit/m2/rachel-note.md`, one by one, against the files you made.
6. Prepare the message to Rachel Kim in `briefings/`: both values and sources for each difference, the total, how many
   matched, that no side was picked, and a question asking her which side is right for each. Show it to the human.

## Rules
- Follow the "Reconciliation rules" in `CLAUDE.md`.
- Never decide which side is right.
- Never change a number in either file.
- Never type a password or a code. A person signs in.
- Never send the message.
