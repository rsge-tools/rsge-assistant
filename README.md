# rs.ge assistant

A plugin that lets your own AI (Claude, and later ChatGPT) help you with **rs.ge, the tax portal of the country of Georgia**, in your own browser.

**It is an independent helper. It is not made or approved by the Revenue Service, and it is not legal or tax advice.**

## What it does
- **Check my rs.ge:** debts, fines, missing declarations, unread letters, coming deadlines.
- **One clear report, always in the same layout:** what to do and by when, money you may get back, what was checked, next dates.
- **Look for money you may be missing, and traps:** overpaid property tax, refunds for past years, selling a home or car, reliefs, gifts, foreign software and VAT. Also the usual traps for small companies, VAT payers and foreigners in Georgia.
- **Explain a letter or a fine:** what happened, why, what to do and by when.
- **Prepare the monthly 1% declaration** of a small business from your figures.
- **Find and fill an application:** it has a list of all 369 forms and what they ask for (residency, no-debt and income certificates, status changes, refunds, paying a debt in parts, cash registers, customs and more).
- **Remind you** before the 15th.

## What it never does
You sign in, you press send, you pay. The assistant looks and prepares, shows you every figure first, and stops before any button that files, signs or pays. It never asks for your password or SMS code.

## Read this first
Anthropic, the maker of Claude, [strongly advises against](https://claude.com/docs/cowork/built-in-browser) letting Claude manage financial accounts or other people's personal data in a browser. An rs.ge account shows debts and payments, so this fits here. The careful way is to use the assistant without browser access: it prepares the figures, you type them in. If you do give it access, stay with it and check every figure. Do not use browser access for clients' accounts.

## Install in Claude
1. Open https://claude.ai/customize/plugins, press **Add**, then **Add marketplace**.
2. Enter `rsge-tools/rsge-assistant` and choose **rsge-assistant**.
3. For work inside rs.ge, open the browser built into the Claude desktop app and sign in to rs.ge there yourself. A declaration cannot be sent from that browser: the assistant saves the draft, and you send it from your own browser. The **Claude in Chrome** extension is the second choice. Both need a paid Claude plan. Without a browser the assistant still explains, calculates and tells you what to click.
4. Write: *What can you do on rs.ge?* It shows a numbered list, and you pick a number. Or start at once: *Check my rs.ge.*

In Claude Code: `/plugin marketplace add rsge-tools/rsge-assistant`, then `/plugin install rsge-assistant@rsge-tools`.

## Privacy
See [PRIVACY.md](PRIVACY.md). In short: the plugin is only text files. It has no server and sends nothing to its makers.

## Licence
MIT, see [LICENSE](LICENSE). Free to use, copy and change. It comes with no guarantee.
