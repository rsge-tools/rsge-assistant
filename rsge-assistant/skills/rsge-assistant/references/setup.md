# Set-up: which browser, reminders, safe login, other people's data

## Which browser
Checked in Anthropic's help pages on 28 December 2026. Apps change: trust what the person sees.

| | Built into the Claude desktop app | Claude in Chrome |
|---|---|---|
| Set-up | nothing extra to install | a separate extension, Google Chrome only |
| What the AI can reach | only sites the person signs in to there | also sites already signed in in Chrome, such as email or a bank |
| Sign-in to rs.ge | once there, by the person; it can stay until browsing data is cleared or rs.ge ends the session | the sign-in already in Chrome |
| Sending a declaration | not possible there; the person sends from their own browser | the person presses send and confirms |
| Claude plan | paid plans | paid plans |

- **Built-in first,** because the AI sees less of the person's life there.
- **Chrome** when rs.ge is already open in it. Suggest a separate Chrome profile without email, bank and health accounts.
- **ChatGPT** (read in OpenAI's help pages on 28 December 2026): the desktop app for Windows and Mac has a built-in browser, opened from the toolbar or with Ctrl+Shift+B. It is separate from the person's own browser, and they sign in there. @Chrome uses their own Chrome through an extension. OpenAI does not say whether yes/no questions of a page work in the built-in one, so the person sends a declaration from their own browser.
- **One of the two is missing:** offer the other, start after a yes (`SKILL.md`, "Which browser").
- **No browser** for a person who prefers not to give an AI access, for a plan without a browser, and always for the data of an accountant's clients.

**The warning to pass on.** Anthropic strongly advises against using either browser to manage or act on sensitive information, such as financial accounts, medical information or other people's personal data (https://claude.com/docs/cowork/built-in-browser). It is advice, not a ban, and it does not name tax sites. An rs.ge account shows debts, payments and income, so say it and let the person decide.

## Reminders
Two together are best, because each can fail:
1. **rs.ge's own reminder.** https://eservices.rs.ge/app/Subscribe , "საგადასახადო კალენდარი": phone, email, tick the declarations that apply. This changes account settings, so the person fills it in and saves it.
2. **A scheduled task in their AI app,** if it has one. Suggest the 5th and the 12th of each month at a time when they are at the computer. The task text:

> Use the rsge-assistant skill. It is the monthly rs.ge check. Ask me to sign in to rs.ge if I am not. Check notices, debt, and whether last month's 1% declaration is filed. If it is not, ask me for last month's income and prepare the draft. Do not send, pay or open unread personal letters without me.

A scheduled run can only read rs.ge while the person is signed in, and the session ends after an hour. If no one answers, the run says "rs.ge was not checked" and what is due, and stops. It never signs in, sends or pays.

Offer to create the task. Create it only after a yes.

## A login that cannot send
rs.ge lets the owner add sub-users with separate rights: https://eservices.rs.ge/Subusers.aspx , "ახალი მომხმარებელი". Good for an AI and for an accountant. The owner creates it and chooses the password. Suggested ticks:
| Part | Tick | Leave empty |
|---|---|---|
| Declarations, only the types they file | ნაკითხვა (read), შექმნა/რედაქტირება (create, edit) | წაშლა (delete), **გაგზავნა (send)** |
| Notices, account card, general information, complaints, invoices, waybills | ნაკითხვა | the rest |
| Applications | ნაკითხვა only. There is no separate send right here, so "create" may also allow sending | შექმნა/რედაქტირება |

This was read from the form and has not been tried with a real sub-user. After setting it up, check together that the send button is missing or refused.

## Other people's data
Georgian data protection law has a "personal use" exception, but an entrepreneur's tax work is business, so do not rely on it. The USA is not on Georgia's list of countries with adequate protection (Order 007 of 14 April 2026), and many AI services work there.
- Do not use browser control in the account of an accountant's client, an employee or a customer. Work from figures the accountant gives you.
- For the person's own data: tell them where it goes, and get their OK.
- For employees, customers or an accountant's clients: the business needs a legal ground. The usual one is written consent from each person after being told about the weaker protection. Without it, work with totals and without names or ID numbers.
- To file for another person, an individual's power of attorney must be notarised. Use a sub-user login for the client, never the client's own password.
- For anything beyond this, a Georgian lawyer.
