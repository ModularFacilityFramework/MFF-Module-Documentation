# User Guide

This guide walks end users through common tasks in the application.

## Getting Started

1. Navigate to the login page (/login)
2. Enter your username and password
3. If you have just registered, your account stays inactive and pending until an administrator approves it. If your account is inactive for any other reason, contact an administrator to activate it
   - If you already have a "no login" record (see below), register with your real username and email. An administrator then joins your registration to that record when approving it. If you are told that a registration with your username or email is already waiting for approval, contact an administrator.
   - Some accounts are "no login" accounts: a contact record (for example a group PI) that never logs in. An administrator creates these with Setup → Users → "+ Create No-Login User". Only standard, active accounts can log in.
4. If you forgot your password, use the "Forgot password?" link to request a reset

## Dashboard

After login, you are redirected to the dashboard.
- Use the left panel to access your profile image and logos if available
- Core's tabs are listed with module tabs in alphabetical order: **Setup** (Preferences, File Upload and Tags; Suppliers too for developers, administrators, facility managers and facility staff), **Support** (Tickets and Feedback; Announcements too for developers, administrators, facility managers and facility staff) and **Users & Groups** (only for those four roles, and only where Setup → Preferences → Access allows it; by default that is developers, administrators and facility managers). The Access settings and the installed modules also decide which tabs and sub-tabs you see.
- Feedback sent under Support → Feedback is kept and e-mailed to the facility team. You see your own under "My feedback", with its status and any response; anonymous feedback is stored without a name and does not appear there.

- Users & Groups has a "Statistics" tab with two pie charts: Groups Distribution and Job Roles Distribution. Click a group's slice to filter the Job Roles pie to that group; click it again, or press Reset, to show everyone.
- The list of users is shown to developers and administrators. Others who have the Users & Groups tab see Groups and Statistics, and a note in place of the user list.
- The Users edit form has a "Job position" select.

## Layout, menu and Focus mode

- **Header:** a narrow navy bar. The banner (announcements) is the gold pill in it; it shows one line, the full text appears when you point at it, and announcements change every 10 seconds.
- **Tabs and project:** one row under the header holds the Dashboard's tabs on the left and the project picker on the right.
- **Left menu:** one line per entry. Fold it to a narrow strip (each entry has one short text) and open it again; your choice is remembered.
- **Focus mode:** for pages that allow it (for example viewers). Use the button in the header, or press **F** when no field has focus. **Esc** leaves it. Focus mode hides the header, the tab row and the menu, shows a thin line at the top and a floating button, and is remembered for you and for each module.

## Lists of people and user drop-downs

Every list of people (Users tables, recipient lists, group PIs, search, exports) is sorted by first name, then last name. Drop-downs and recipient lists show "First Last (username)".

## Projects

Each project module has a project picker at the top (a button such as "P-0107 Apoferritin ▾"). Its list holds the Project template first, your own and shared projects, Archived projects and a search box, with "+ New project" when you may create one. You need a project before starting project work: one you can write in ("Project template" does not count). If you do not have one, you can request one from the banner. Approvers can create a project for a new person, or give them access to one, while approving their registration.

## Sorting tables

In every table, each column title has ▲ (ascending) and ▼ (descending) buttons. Numbers, dates and names sort naturally, and empty cells are always at the bottom. The table remembers your choice. Click the highlighted arrow again to go back to the usual order.

## Remembered page state

Every page remembers where you were (tabs, open forms, drafts, filters) when you leave it, reload, or log out. A developer's "view as" mode does not touch the viewed user's remembered state. Passwords are never remembered.

## Preferences

- Open Setup > Preferences
- Choose logos and images from your uploaded files (Appearance). The app logo, the favicon, the login logo and your profile image are independent: choosing or removing one never changes another
- Update theme, language, notifications, auto save, and default view
- Changes are saved automatically for image selections; use Save button for other settings

## Files

- Upload files via the Files tab
- Only certain file types are allowed (images, PDF, text)
- After upload, files become available for selection in Preferences

## Password Reset

1. On the login page, click "Forgot password?"
2. Enter your username; you will receive an email if your account exists
3. Open the link and set a new password (valid for 30 minutes)

## MFA (Multi-Factor Authentication)

- Two-factor sign-in is required for every account. At first sign-in you set it up before anything else. Setup > Preferences > Security shows its state, gives new recovery codes, and has Disable MFA; after disabling, you are asked to set it up again. (Not used in predetermined mode.)
- Scan the QR code in an authenticator app and enter a code to confirm setup. You'll be given 10 one-time recovery codes — save them somewhere safe; they let you log in if you lose access to your authenticator app.
- Once enabled, logging in asks for a code from your authenticator app (or a recovery code, or an emailed one-time code) after your password.

## Troubleshooting

- 401 Unauthorized: Your session may have expired; log in again
- File upload fails: Ensure file type and size are allowed
- Preferences not updating: Try saving again or reloading the page
- For more, see Troubleshooting guide (docs/MFF-Core_troubleshooting.md)
