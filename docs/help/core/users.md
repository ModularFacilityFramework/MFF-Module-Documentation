---
title: Users
audience: staff
updated: 04/12/2026
---

Open **Users & Groups**, then **Users**.

## New accounts {#approve}
People who registered are listed under **Pending Approval**. Check who they are, then **Approve** or **Reject** them. **Approve & merge** joins the new account to a person already recorded without sign-in.

Before you approve, look at **Linux account**: it says whether the server has an account with the same user name as the person's. You see that account's full name, so you can check it is the same person, or **no Linux account**. **could not check** means the server could not answer: reload the page to try again. If it says **this name is a system account** or **this name is blocked**, the person cannot be approved under that name: reject the registration and ask them to register with another user name. If it says **could not check**, approval is refused until the server can check; try again later. It is shown in the Pending Approval table, on the approval screen and on Approve & merge.

## Blocked user names {#blocked-names}
Nobody can register, be added or be approved with the name of a system account of the server (such as root or a service account): the message says **This name is a system account**. Under **Blocked user names** at the bottom of the Users page you can add other names to refuse: type the name and press **Block this name**; **Remove** takes it off again. Accounts that already exist are not changed.

## Existing accounts {#edit}
- **Edit** changes a person's details and role.
- **Make inactive** stops them signing in. Their work is kept.
- **Job position** and **group** can be set in the table.
- **Server Storage** gives the person their own folder on the server, used by modules that work with files.

## Accounts without sign-in {#no-login}
**+ Create No-Login User** records a person who does not sign in, so that work and costs can be put under their name.
