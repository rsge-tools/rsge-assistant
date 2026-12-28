# rs.ge assistant

A plugin that lets your own AI (Claude, and later ChatGPT) help you with **rs.ge, the tax portal of the country of Georgia**, in your own browser.

**It is an independent helper. It is not made or approved by the Revenue Service, and it is not legal or tax advice.**

## What it does
- **Check my rs.ge:** debts, fines, missing declarations, unread letters, coming deadlines.
- **Explain a letter or a fine:** what happened, why, what to do and by when.
- **Prepare the monthly 1% declaration** of a small business from your figures.
- **Find and fill an application:** it has a list of all 369 forms and what they ask for (residency, no-debt and income certificates, status changes, refunds, paying a debt in parts, cash registers, customs and more).
- **Remind you** before the 15th.

## What it never does
You sign in, you press send, you pay. The assistant looks and prepares, shows you every figure first, and stops before any button that files, signs or pays. It never asks for your password or SMS code.

## Install in Claude
1. Open https://claude.ai/customize/plugins, press **Add**, then **Add marketplace**.
2. Enter `rsge-tools/rsge-assistant` and choose **rsge-assistant**.
3. For work inside rs.ge, also add the **Claude in Chrome** extension and sign in to rs.ge in Chrome yourself.
4. Write: *Check my rs.ge.*

In Claude Code: `/plugin marketplace add rsge-tools/rsge-assistant`, then `/plugin install rsge-assistant@rsge-tools`.

## Privacy
See [PRIVACY.md](PRIVACY.md). In short: the plugin is only text files. It has no server and sends nothing to its makers.

## Licence
MIT, see [LICENSE](LICENSE). Free to use, copy and change. It comes with no guarantee.
