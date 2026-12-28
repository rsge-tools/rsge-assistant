# Set-up: reminders, safe login, other people's data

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
- For the person's own data: tell them where it goes, and get their OK.
- For employees, customers or an accountant's clients: the business needs a legal ground. The usual one is written consent from each person after being told about the weaker protection. Without it, work with totals and without names or ID numbers.
- To file for another person, an individual's power of attorney must be notarised. Use a sub-user login for the client, never the client's own password.
- For anything beyond this, a Georgian lawyer.
