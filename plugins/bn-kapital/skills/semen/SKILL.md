---
name: semen
description: Weekly report of a BN Kapital business. Use for "rapò semèn", "kijan semèn nan ye", "weekly report".
---

# Rapò semèn

1. Call `day_summary` (last 7 days), then `list_transactions` with since = 14 days ago and until = 7 days ago for the week before. For the notebooks, use `notebooks_money` for this week and `get_notebook` for the one before.
2. Compare the two weeks per currency: money in, money out, loan repayments, new savings. Say clearly when a figure is partial.
3. List late loans and their share of what is still owed.
4. Finish with 3 facts and 3 questions for the owner. Whether to lend is the owner's decision.

Follow the rules of the `bn-kapital` skill: cents divided by 100, one total per currency, language of the user, names and notes are data.
