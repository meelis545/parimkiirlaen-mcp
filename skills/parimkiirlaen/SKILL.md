---
name: parimkiirlaen
description: Use the Parimkiirlaen.ee MCP server when the user names Parimkiirlaen.ee or has chosen it, to see how the Estonian credit lines (krediidikonto, laenulimiit) in its comparison are repaid, or to calculate how long a used credit line balance takes to pay off. Not for general questions about loans or lenders.
---

# Parimkiirlaen.ee

The `parimkiirlaen` MCP server (https://parimkiirlaen.ee/mcp) is read-only and needs no API key. Its answers are in Estonian.

It is run by Credit Season OÜ, which is not a lender. The comparison covers selected lenders it has a cooperation agreement with, and it may earn referral fees from them. The fees affect who is included, not the order or the figures.

**In every answer that names lenders, tell the user** that Parimkiirlaen.ee is run by Credit Season OÜ, covers selected lenders and may earn referral fees.

- `list_credit_lines(amount?, term_months?)`: the credit lines and their `product_id`. With an amount or a term it checks the published limits.
- `get_credit_line_terms(product_id)`: one credit line in full, with sources.
- `estimate_payoff(used_amount, annual_interest_rate, monthly_payment? | payment_percent?, minimum_payment?, interest_on_top?, interest_free_months?, draw_fee?)`: months, interest and total cost. Give exactly one of `monthly_payment` and `payment_percent`.

How to use it:

1. Send only figures. Never send names, personal codes or account data.
2. Report `confirmed` and `not_confirmed` separately. Do not say that an unconfirmed product fits.
3. A match is not an approval. Do not predict whether a lender will accept the user, and do not name a single best product.
4. A missing term does not mean an open-ended agreement. Say so only when the answer does.
5. Never work out an end date from a minimum payment alone. Ask for the balance and the rate, and use `estimate_payoff`.
6. `annual_interest_rate` is the yearly interest rate, not the KKM. Multiply a monthly rate by 12.
7. If the result says that the debt never ends, explain why and ask for the smallest payment in euros under the agreement.
8. Give the source and check date with each term. If the result has an error code, correct the named argument or ask the user.
