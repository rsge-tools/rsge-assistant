# rs.ge assistant

Your own Claude helps you with **rs.ge**, the tax portal of the country of Georgia: it checks your status, explains notices and fines, and prepares the monthly 1% small business declaration, the VAT return, the company profit tax return and any of the 369 applications. This is general information, not legal or tax advice. It is not made or approved by the Revenue Service.

## What it does, and what only you do
- **It looks and drafts.** It opens rs.ge pages in the browser you chose, after you agree, and shows you figures and texts before it types them into a form.
- **You sign in, send, sign and pay.** It stops before every such button. It never asks for a password or SMS code.
- For large or unclear matters it tells you to have an accountant or lawyer check before you act.

## How to use it
Write *What can you do on rs.ge?* for the list, or start at once: *Check my rs.ge.* No set-up is needed for explanations and calculations. To let it read your pages, use the browser in the Claude desktop app or Claude in Chrome.

In Claude Code, install it with:

```text
/plugin install rsge-assistant --marketplace rsge-tools/rsge-assistant
```

## What it connects to
- **rsge-guides**, our small read-only server at `https://rsge-assistant.wiredkits.workers.dev/mcp` (hosted by Cloudflare). It gives out the newest tax facts: rates, limits, dates and the list of applications. Claude sends it the name of a guide, a section or form number, a date, or a few general words such as "residency certificate". Claude is told never to send names, ID numbers, amounts or anything from your rs.ge account. The server needs no account and keeps nothing. Claude Code connects to it at the start of a session.
- **Without it** (disconnected or not answering) Claude uses the rules inside the plugin and tells you their date. For the 175 customs and gambling applications the plugin itself holds only number and name, so Claude reads the boxes on the page of the form. How Claude works comes only from the files in this plugin, never from the server.
- **GitHub**, only when you ask for the version: Claude may read this plugin's public `plugin.json` to see if a newer one is out.
- **Official pages** (rs.ge, infohub.rs.ge, matsne.gov.ge), when a rule needs checking, and the National Bank of Georgia (nbg.gov.ge) for an exchange rate: only the currency and the date go there.

Privacy: https://github.com/rsge-tools/rsge-assistant/blob/main/PRIVACY.md

Source and help: https://github.com/rsge-tools/rsge-assistant · Licence: MIT
