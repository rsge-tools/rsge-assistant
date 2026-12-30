# rs.ge assistant

A plugin that lets your own AI (Claude, and later ChatGPT) help you with **rs.ge, the tax portal of the country of Georgia**, in your own browser.

**It is an independent helper. It is not made or approved by the Revenue Service, and it is not legal or tax advice.**

## What it does
- **Check my rs.ge:** debts, fines, missing declarations, unread letters, coming deadlines.
- **Questions first, with answers to click:** it looks, asks only what rs.ge does not show (when did you buy the car, what did your family earn), and then gives one clear result. You can skip any question.
- **One clear report, always in the same layout:** what to do and by when, money you may get back, what was checked, next dates.
- **Property tax year by year:** which box you ticked, what you paid, and whether it was too much. If so, it prepares the correction and the refund request with you.
- **Look for money you may be missing, and traps:** overpaid property tax, refunds for past years, selling a home or car, reliefs, gifts, foreign software and VAT. Also the usual traps for small companies, farms, VAT payers, free industrial zones and foreigners in Georgia, and land tax rates by municipality.
- **Explain a letter or a fine:** what happened, why, what to do and by when.
- **Prepare the monthly 1% declaration** of a small business from your figures.
- **Prepare the monthly VAT return and the company profit tax return,** box by box, with checks before you send. These two are written from the official forms; we have not seen them on the screen yet, and the assistant says so.
- **Find and fill an application:** it has a list of all 369 forms and what they ask for (residency, no-debt and income certificates, status changes, refunds, paying a debt in parts, cash registers, customs and more).
- **Remind you** before the 15th.

## What it never does
You sign in, you press send, you pay. The assistant looks and prepares, shows you every figure first, and stops before any button that files, signs or pays. It never asks for your password or SMS code.

## Read this first
Anthropic, the maker of Claude, [strongly advises against](https://claude.com/docs/cowork/built-in-browser) letting Claude manage financial accounts or other people's personal data in a browser. An rs.ge account shows debts and payments, so this fits here. The careful way is to use the assistant without browser access: it prepares the figures, you type them in. If you do give it access, stay with it and check every figure. Do not use browser access for clients' accounts.

## Install in Claude
1. Open https://claude.ai/customize/plugins, press **Add**, then **Add marketplace**.
2. Put the **whole** name in the **URL** field, with the part before the slash, and press **Sync**:

   ```text
   rsge-tools/rsge-assistant
   ```

   No field to type in? Choose **Add from a repository** first.
3. Choose **rsge-assistant** in the list and press **Add** (some versions of the app say **Install**). It then works in chats and in Claude Code, on every plan. In a company account the owner may have switched this off.
4. For work inside rs.ge, open the browser built into the Claude desktop app and sign in to rs.ge there yourself. A declaration cannot be sent from that browser: the assistant saves the draft, and you send it from your own browser. The **Claude in Chrome** extension is the second choice; if it is not connected, the assistant offers the built-in browser. Both need a paid Claude plan. Without a browser the assistant still explains, calculates and tells you what to click.
5. For the newest tax rules in chats and Cowork: open the plugin, tab **Connectors**, and connect **rsge-guides**. It needs no account and no password. Claude Code connects by itself. Without it everything still works, with the rules that came with the plugin.
6. Write: *What can you do on rs.ge?* It shows a numbered list, and you click or write a number. *Which version are you?* tells you whether yours is the newest. Or start at once: *Check my rs.ge.*

**In Claude Code, one line:**

```text
/plugin install rsge-assistant --marketplace rsge-tools/rsge-assistant
```

It stays on that computer. Older versions of Claude Code need two steps: `/plugin marketplace add rsge-tools/rsge-assistant`, then `/plugin install rsge-assistant@rsge-tools`.

## Privacy
See [PRIVACY.md](PRIVACY.md). In short: the plugin is text files plus the address of our small guide server. Claude asks that server for the newest tax rules, by guide name, form number, date or a few general words such as "residency certificate". Claude is told never to send names, ID numbers, amounts or anything from your rs.ge account. The server keeps nothing. To use only the built-in guides, disconnect **rsge-guides**.

## Newest tax rules
Tax rules change often. When the guide server answers, Claude takes rates, limits, dates and the list of applications from there. How Claude works, and what it may not do, comes only from the files in this plugin. When the server does not answer, Claude uses the rules inside the plugin and tells you their date.

## Licence
MIT, see [LICENSE](LICENSE). Free to use, copy and change. It comes with no guarantee.
