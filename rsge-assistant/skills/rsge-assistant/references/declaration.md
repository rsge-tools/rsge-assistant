# The monthly 1% small business declaration

მცირე ბიზნესის სტატუსის მქონე ფიზიკური პირის საშემოსავლო გადასახადის ყოველთვიური დეკლარაცია. File and pay by the **15th of the next month** (moved to the next working day if it falls on a day off). File every month, zero months too.

Other returns: VAT `vat-return.md`, company profit tax `profit-return.md`.

This guide fits a person who keeps books on the cash method and is not registered for VAT. A VAT-registered person must use the accrual method and also boxes 22 to 24: send them to an accountant.

## 1. Collect
- Which month. Never a month that is not over.
- **Is it already late?** If the 15th has passed, say so in the first line, with the cost so far: 5% of the tax (10% when more than 2 months late) plus 0.05% of the tax a day, counted from the 16th up to and including the day of payment. No tax, no fine. File today, pay today. A violation protocol (ოქმი) may follow, and the fine can take weeks to show on the account card: pay the tax now, and the fine when the card shows it.
- Income of that month: bank statement, invoices, list, or numbers in chat. For every line: date received, amount, currency, how it was paid (cash register, POS terminal, bank transfer, other), who paid if known.
- Leave out and list separately for the person to confirm: own transfers between accounts, loans, refunds, gifts. Rent, dividends, interest and salary are not 1% income. Rent from a home let to live in is taxed at 5% through the yearly return, due by 31 March; other rent at 20% (`rules.md`). Construction work for a company or entrepreneur is taxed at 20% since 1 February 2025.
- Salaries paid since 1 January, if they have staff.

Ask when a line is unclear. A wrong guess here becomes a wrong tax declaration.

## 2. Convert
Use the National Bank of Georgia official rate **for the day the money arrived**. Official source, one address per date:
`https://nbg.gov.ge/gw/api/ct/monetarypolicy/currencies/en/json/?currencies=USD&date=YYYY-MM-DD`
Read `rate` and `quantity` (some currencies are quoted per 10, 100 or more: amount x rate / quantity). For a weekend it returns the last valid rate. Only the currency and date go to that site, nothing about the person.

Calculate with a code tool if you have one. Round each line to 2 decimals.

## 3. Fill in this table in chat first
| Box | What goes in |
|---|---|
| 15 | total 1% income since 1 January, this month included |
| 16 | rate, set by rs.ge (1%; 3% from the month the year passes 500,000 GEL) |
| 17 | calculated: 18 + 19 + 20 + 21 |
| 18 | cash through the cash register |
| 19 | POS terminal |
| 20 | bank transfers and other non-cash, without POS |
| 21 | everything not in 18 to 20: barter, receipt-equivalent documents (ჩგდ), cash that did not go through a cash register (?) |
| 25 | relief, a list. "არ ვსარგებლობ" (none) is already chosen. The part of box 17 that is free under TC 82 goes here, for example **own farm produce** (`farms.md` 2). We have not seen how the list words it: read the choices with the person |
| 26 | calculated: (17 minus 25) x 16. The law works in whole GEL, so the form may drop the tetri |
| 27, 28 | share for Adjara or Abkhazia. Leave as they are unless the business works there |
| 29 | salaries paid since 1 January |

**Box 15** = box 15 of the last filed declaration + this month's box 17. In January it starts again from zero. Read last month's value from the filed declaration (magnifier icon) or from "ჩემი შემოსავლები", and check that both agree. A different total is a finding: tell the person. If you only have the person's word for box 15, use it and ask them to check it against the filed declaration before sending.

Show the person: the income lines with rates, the table, the tax, and what is new compared with last month. Ask: "Is this all your income for the month, and shall I put it into the form as a draft?"

## 4. Fill in the draft
1. decl.rs.ge, unsent declarations: continue an existing draft for that month. If the month is already filed, stop: a change means a new declaration for the same month, and the last one sent counts. The person decides that, with the old and new figures side by side.
2. Otherwise: monthly, "მცირე ბიზნესის საშემოსავლო გადასახადი", choose the month at the top right, "ახალი დეკლარაცია". Close the notice about construction services. **Read the top line: it must say "პირველადი" (first) and the month you want.** "დაზუსტებული" (corrected) means the wrong month is chosen and an earlier return would be overwritten. Two months get mixed up this way, and the missing one stays unfiled for years.
3. "ავტომატური შევსება" (auto-fill) brings in boxes 15, 18 and 19 from what rs.ge knows, from about the 5th. Useful for cash register and POS sales, but it does not know bank transfers. Leave it unticked unless they have such sales, and then compare its figures with theirs.
4. Type the boxes, 0 where there is nothing, and press Tab after each. Boxes 17 and 26 calculate themselves.
5. Read all boxes back from the page and compare with the table. The boxes you typed and box 17 must match to the tetri. If box 26 differs by more than the rounding, stop and find out why.
6. Press "შენახვა" (save).

## 5. Hand over
Repeat the period from the top line. Say: "The draft for [month] is saved: income X, tax Y. To file it, open it, press შემდეგ, check the page, and press გადაგზავნა. That files it." Leave both clicks to them: on the second page გადაგზავნა sits exactly where შემდეგ was, so a double click files it.

**If you worked in the browser built into the Claude desktop app, the send button does nothing there.** The person opens rs.ge in their own browser, finds the draft under "გადასაგზავნი დეკლარაციები", checks it and sends it from there.

A window asks for confirmation, then shows the registration number. Nobody should press send twice. After they say it is sent, look at the list: status გადაგზავნილი, with a registration number and date. Then the payment: amount = tax minus what is overpaid on the account card, treasury code 101001000. They pay in their bank or on rs.ge. Bank transfers can take up to 2 working days, so do not leave it to the 15th.

## Without a browser
Give the same steps as a short list for the person to do, with the values to type. Ask them to send you a picture or the text of the filled form before they press გადაგზავნა, and compare it with the table.
