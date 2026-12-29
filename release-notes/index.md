---
id: release-notes
slug: /
title: Release notes
sidebar_label: Release notes
description: What changed in each Eduba release, newest first.
---

# Release notes

What changed in each release, newest first. The user menu shows the version you are running, for example **Version 0.1.0+7e687a2b**: the number is the release, and the part after the plus sign identifies the exact build.

## 0.23.0 {#v0-23-0}

*29 December 2026.*

### New

- **Apps for people outside your company.** Open an app to customers and suppliers at an address of its own. They need no account, and can send a form, fetch files, or both. Choose who may open it: anyone with the link, anyone who signs in with an emailed code, or only the people on your list. **Comments**, **Issue report**, **Survey** and **File pickup** come ready made.

  ![A page that people outside open](/img/release-notes/0.23.0/public-page-en.png)
- **Lessons.** **Your first task** teaches the basics in eight short lessons on a practice task. Helpers answer the steps that are not yours, and nobody else sees it. Open it from **Help**. It replaces the old lessons.

  ![A lesson beside the page](/img/release-notes/0.23.0/lesson-en.png)
- **Rira does more.** It can tell you what is waiting for you, remember things you tell it, and send a problem report for you.

  ![What Rira remembers about you](/img/release-notes/0.23.0/rira-en.png)
- **Forms with several pages.** Split a long form into pages, and show a page only when it is needed.

  ![A form with pages](/img/release-notes/0.23.0/form-pages-en.png)
- **Reusable groups of fields.** Keep fields that many forms ask for in one place, and update the forms when the group changes.

  ![A reusable group](/img/release-notes/0.23.0/reusable-groups-en.png)
- **Repeat a step for each row or person.** Draw the step once. Eduba opens one copy for each row of a list, or one for each person.

  ![Repeating a step in the designer](/img/release-notes/0.23.0/repeat-en.png)
- **AI answer.** A step where AI reads earlier answers and gives answers of the types you choose. Add a decision on **answered** to send the work to a person if AI cannot answer.

  ![Setting up an AI answer step](/img/release-notes/0.23.0/ai-answer-en.png)
- **Send documents by email.** A workflow step emails the documents of a task to one address, by default only after an approval.

  ![The email step in the designer](/img/release-notes/0.23.0/email-step-en.png)
- **Export and import workflows as a file**, to move them to another workspace or keep a copy.

  ![Importing workflows from a file](/img/release-notes/0.23.0/import-en.png)
- **Work without a connection.** Open Eduba on your phone or tablet while online to save up to 30 eligible steps. You can answer those steps offline. Eduba sends your answers automatically when the app is open and connected. On an iPhone, reopen Eduba when you reconnect.

  ![A step answered without a connection](/img/release-notes/0.23.0/offline-en.png)
- **A project's team and manager.** The **Team** tab shows who is on the project and what each holds. The manager can hand steps over and pause the work without an extra role.

  ![The Team tab of a project](/img/release-notes/0.23.0/team-en.png)
- **Change a task's due date** on the task page, with a reason. The people who hold its open steps are told.

  ![Changing a due date](/img/release-notes/0.23.0/due-date-en.png)
- **Phases on the task page.** A task shows the phases of its workflow and where it is now.

  ![A task with phases](/img/release-notes/0.23.0/phases-en.png)
- **Your own mail server.** A company can send its mail through its own server, and check it with a test mail.
- **Back up now.** A workspace administrator can ask for a backup and see the latest ones.

  ![The backup settings](/img/release-notes/0.23.0/backups-en.png)
- **Test a workflow.** Walk through the workflow in **Try it**, then choose **Save as a test**. Run the tests after you change the workflow.
- **Drafts follow you.** A saved draft of a step opens on your other devices too.

### Changed

- **The designer** is easier to work in: name a step as you place it, connect a subflow's inputs by picking them, draw an empty subflow and choose it later, and give a step its own progress weight.
- **Planned progress and delay** count working time, from your working calendar.
- **Late and due-soon notices** reach the people on the step.
- **The form that starts a request or a workflow** can take files, and a wrong file can be removed.
- **Project history** shows changes to the project and to due dates.
- A rejected request now shows why it was rejected.
- Optional fields of a new task, project and step are under **Advanced**.

### Fixed

- Some AI steps failed with Anthropic models.
- A database that stops answering no longer leaves requests or timed steps waiting for hours.

### For administrators

- **Rira asks first.** An administrator confirms once for the workspace, then each person confirms once. Until both have, Rira reads and sends nothing. Comments on tasks are not sent.
- Eduba shows the address that AI text goes to. **Never use Eduba AI** keeps the workspace on your own provider.
- A workspace's own Ollama server now needs a public `https` address. A private network address is refused.
- Public apps need the **managePublicApps** permission, which workflow administrators have. Your plan limits how many can be open and how many requests they take.
- Answering without a connection can be turned off in the security settings.

## 0.22.0 {#v0-22-0}

*26 December 2026.*

### New

- **Apps.** A new menu entry with forms for routine requests, such as leave or a business trip. Each request gets a number, and its sender sees who has it and since when.

  ![The Apps page](/img/release-notes/0.22.0/apps-en.png)
- **Leave and Business trip come ready made.** An administrator adds one, then chooses who may use it and who approves.
- **Make your own app** in three steps, from a form, with no approval, one or two approvals, or a workflow you already have.

  ![Making a new app](/img/release-notes/0.22.0/new-app-en.png)
- **Following requests.** My Work shows the app of a request and can filter and group by it. The owner of an app sees all its requests in a table and can download it as CSV. A request cannot carry a file yet.

  ![A request and where it is](/img/release-notes/0.22.0/request-en.png)
- **Nobody decides on their own request.** If no one else can, an administrator names somebody.
- **Help text on a field.** A form author can explain a field. People open the explanation with the "?" beside its label.

  ![A field with its help text in the form editor](/img/release-notes/0.22.0/help-text-en.png)
- **Read-only fields.** A field with a starting value or a prefill can be read-only. The server fills in the value itself.

  ![A read-only field in the form editor](/img/release-notes/0.22.0/read-only-en.png)
- **Show a field, or require it, only when it applies.** Choose **Show if** or **Required only when** and set the condition.

  ![The form editor with a condition on a field](/img/release-notes/0.22.0/show-when-en.png)
- **Compare two fields, and write your own error message.** A number or a date can be checked against another one, such as an end date after a start date.

  ![A field compared with another field in the form editor](/img/release-notes/0.22.0/compare-en.png)
- **National ID, company ID, postal code and Sheba number fields.** Each is checked when it is entered, and Persian digits are accepted.

  ![The field formats in the form editor](/img/release-notes/0.22.0/formats-en.png)
- **A working calendar.** Set your working days, hours and holidays, and time allowed for a step is counted on them. Without a calendar, deadlines stay as they are.

  ![The working calendar settings](/img/release-notes/0.22.0/calendar-en.png)
- **Pause a run.** Pause the work and go on later with the time that was left.

  ![The menu that pauses a run](/img/release-notes/0.22.0/pause-en.png)
- **Drawn signature.** A step can ask the person to sign.

  ![Asking for a signature on a step in the designer](/img/release-notes/0.22.0/signature-en.png)
- **Arriving this week.** Team work shows unit heads how many steps will reach their team on each of the next five working days.

  ![Team work](/img/release-notes/0.22.0/arriving-en.png)
- **Download your data.** Each person can download a copy of their own profile, settings, sign-ins, assistant chats and reports to Eduba.

  ![Privacy settings](/img/release-notes/0.22.0/mydata-en.png)
- **Packs bring their own subflows**, so another workspace can install them.

### Changed

- **Home uses the full width** of a wide screen.
- **A task without files** shows its record and details in the main area instead of an empty space.
- **Greetings follow the time of day**, around the clock.
- **Logos in the side rail** no longer sit on a white tile.
- The help menu entry is now **Articles**.

### Fixed

- A field that starts with "An earlier answer" stayed empty on a live task. It is now filled in.
- A busy or slow workspace no longer delays the automatic steps, inbox and run history of other workspaces.

## 0.21.0 {#v0-21-0}

*26 December 2026.*

### New

- **Theta is the default look.** Everyone who has not chosen a look now sees Theta, sign-in pages included. Everyone's screen changes with this release. To go back to Classic, choose **Look: Classic** under **Settings > You > Display**. A look you have already chosen stays as it is.

  ![The Theta home screen](/img/release-notes/0.21.0/theta-default-en.png)
- **Fields side by side in forms.** Fields placed in one row sit next to each other, and in a narrow form each field gets its own line. Date fields show their label and the calendar you use.

  ![A form with fields placed side by side in rows](/img/release-notes/0.21.0/fields-side-by-side-en.png)
- **More in the form editor.** Set a field's width, duplicate a field, set the height of a spacer and draw a frame around a group of fields.

  ![The form editor with a field selected and its width, duplicate and delete controls](/img/release-notes/0.21.0/form-editor-en.png)
- **Yes or no, Person and Note fields** join the form palette.

  ![The form palette listing Yes or no, Person and Note](/img/release-notes/0.21.0/palette-en.png)
- **Date rules, a time step and starting values.** Limit a date to a range, ask for a time, and start a field with a value.

  ![A date field with its rules set in the form editor](/img/release-notes/0.21.0/date-rules-en.png)
- **Lists as tables.** A list of rows can be shown as a table.

  ![A list of rows shown as a table](/img/release-notes/0.21.0/rows-table-en.png)
- **Calculated numbers.** A form can work out a number from the other numbers in it, or from a column of a list. An empty input or a division by zero gives an empty result, not 0. The server works the result out again, so it always stores the correct one.

  ![A calculation field with its formula and the numbers it may use](/img/release-notes/0.21.0/calculated-en.png)
- **Your calendar, first day of the week and text size.** Choose them in your personal settings; they are saved to your account and apply in both looks.

  ![Personal settings with calendar, first day of the week and text size](/img/release-notes/0.21.0/calendar-en.png)
- **Sign-in security.** In **Settings > Sign-in security**, change your password with your current one and sign out of every other device. See where you are signed in and when the password was last changed.

  ![Sign-in security with the list of places where you are signed in](/img/release-notes/0.21.0/sign-in-security-en.png)
- **A workspace's own AI endpoint.** A workspace can request its own AI endpoint, and it is used once a platform admin approves the request.

  ![AI assistant settings with a workspace endpoint waiting for approval](/img/release-notes/0.21.0/ai-endpoint-en.png)

- **Customers: addresses, merging, import and search.** A customer can have addresses. Two records of the same customer can be merged into one. Customers can be added from a file, and the global search finds them.

  ![The customer list](/img/release-notes/0.21.0/customers-en.png)
- **Cancel a plan, or ask for a refund.** A workspace admin can cancel the plan; it runs to the end of the paid period. A refund can be asked for within the window Eduba sets, and for unused AI credit. The back office decides, and you can withdraw a request while it waits.

  ![Plan and usage, with the cancellation and refund requests](/img/release-notes/0.21.0/refunds-en.png)
- **Export or delete the workspace.** A workspace admin can export the workspace: a ZIP of all files and a database dump, to download for seven days. Passwords, sign-in sessions, saved secrets, and people's lesson practice and assistant chats are not included. A deletion request waits until Eduba confirms it, and a legal hold can stop it.

  ![General settings with the export and delete sections](/img/release-notes/0.21.0/delete-en.png)

### Changed

- **Persian text uses Vazirmatn** by default, in both looks.
- **Packs:** each card lists what is inside, and the builder shows whether a pack is ready to be sent for certification.
- **Deleting practice** also deletes the workflow history of that practice: its ended runs and their form answers.
- **Subflows have names and a linked start form**, and the designer warns when debug mode is on.
- **Step files keep their history.** Files on a step stay with it, with their earlier versions, and each file has a type.

- **Back office: block usage.** Each retired block shows the release that retired it. It is marked **safe to remove** only after a later release has shipped and no published workflow, subflow, unfinished run or pack uses it. Drafts that use a block are listed, but they do not stop its removal.
- **The Approve block is removed.** It was retired in 0.19.0. A draft that still uses it cannot be published until you replace the step. Finished runs and old drafts still open, and keep the step's name.

- **Forms replace the task's people slots.** Review gates, who may open the task, and the due date are set in the form.
- **Assign team is retired.** To change how a step gets its people, use **Convert**, which makes it a form step.
- **Manufacturing workflows name their people in a start form.**
- **Packs carry their forms,** so an imported pack brings its forms with it.
- **Notification e-mails follow the language** each member reads Eduba in.
- **Confirm before submitting.** Submit and decision buttons take a second click.
- **Theta task page:** parallel steps are done one at a time, and **Submit all** asks for a confirmation before it finishes them together.
- **Theta home:** your-turn tasks are a swipeable stack; the skip button reads on the yellow card; each card keeps its height and fits the file preview.
- **Theta designer:** change, move and add steps in the Steps view, and **Try it** fills in the form and counts the days.
- **Theta help menu** reaches lessons, articles and feedback, and the rail has no white plate behind the workspace logo.

### Fixed

- **Anyone who may add files to a task can open it.**
- **Task overview** lists everyone who holds an open step, so they appear in the People filter and in a project's breakdown.
- **A mention in a discussion no longer crashes the task page.**
- **Saving the security settings no longer fails** with a server error.
- **The send-back history shows** on the task.

### If you run Eduba yourself

- The server has memory limits for each service, its logs rotate, and it has room for 100 workspaces. Use the env template for your server size.
- The production deploy runbook has templates for each server size.
- Point-in-time recovery can run on a second server.
- You are told by email when the whole server is down.
- An idle workspace holds no engine connection, and all engines share one parsed SQL configuration, which lowers memory use.

## 0.20.0 {#v0-20-0}

*25 December 2026.*

### New

- **Rira, the chat assistant.** Ask how to do something and Rira answers from the guide with a link to the page. It can also propose a change, which happens only after you confirm it. It appears when the plan includes the assistant and AI is set up.
- **Lessons in the Help panel.** Five lessons you do on the real screens, on practice work that stays out of other people's lists, reports, search and plan limits. Tour and lesson progress now follow your account, not your browser.
- **Help and support.** Ask a question or report a problem from the app, follow it under **My requests**, and read and reply to the answer. A message written while offline is sent when the connection is back. Shown where your server has feedback switched on.
- **Send a step back to any earlier step.** You choose which one and see which steps will be done again.
- **Drawing number on a task.** Enter it when you create the task, and find the task by searching for it.
- **Mentions in discussions.** Type `@` to mention a person; they are notified of mentions and replies.
- **Quiet time for push notifications**, by daily period and days off.

### Changed

- **Invoices** have lines and can be kept as drafts. They get a number when sent, and are emailed to the workspace's admins.
- **Task page:** a link to all steps, a card for the people involved, and people assigned from a form field are named.
- **Designer:** the role picker shows who holds each role.
- **Team work breakdown** also lists people with no open tasks.
- **Faster with many open tasks:** the task list and parallel work no longer slow down as much.
- **Back office:** redesigned screens, wallet balances per workspace, paying several commissions at once, adding platform admins, and changing many platform settings without a restart.

### Fixed

- **The designer keeps changes the server has not confirmed yet.**
- **A step never asks for a form it does not show.**
- **Take back names the step that was reopened.**

### If you run Eduba yourself

- No service connects to Postgres as the superuser. Add the four new database passwords before upgrading.
- Workspaces are backed up nightly; backups are deleted after 14 days.
- Alerts for capacity, health and backups can be sent by email.

## 0.19.0 {#v0-19-0}

*24 December 2026.*

### New

- **Repeating rows in forms.** A form can ask for a list of items with its own columns, and a gateway can branch on the number of rows.

  ![A form with a list of parts, one row per item](/img/release-notes/0.19.0/repeating-rows-en.png)

- **More form choices.** A select can offer your customer list, a number field can show a unit or currency, and a long list can be a searchable multi-select.

  ![A searchable multi-select with one value chosen](/img/release-notes/0.19.0/multi-select-en.png)

- **Review by two and Review by three.** Two ready-made subflows where different people review side by side. The result is approved only when all of them approve.

  ![The subflow library with Review by two and Review by three](/img/release-notes/0.19.0/review-by-en.png)

- **A late step can move on.** Set **If late, move to** on a step, and each time its time allowed runs out it goes to the next person on the list.

  ![The If late, move to list on a step with a time allowed](/img/release-notes/0.19.0/late-step-en.png)

- **Earlier steps are picked by name** when you set who must not review.

  ![Earlier steps ticked by name on a review step](/img/release-notes/0.19.0/earlier-steps-en.png)

- **Team work breakdown** by person or project, beside the task list.

  ![Team work with the breakdown by person beside the task list](/img/release-notes/0.19.0/team-breakdown-en.png)

- **Block usage** in the back office shows which tenants, workflows and unfinished runs still use each block.

  ![The Block usage table in the back office](/img/release-notes/0.19.0/block-usage-en.png)


### Changed

- **One task list on a project.** The Tasks tab shows a single list under the status counts, with status, people and priority filters. Cancelled tasks have their own count.
- **Task overview** shows one status strip with four counts in place of the chart and cards.
- **Task page:** steps that follow one another show as a to-do list, and files are in one list with one upload area.
- **Some older blocks and settings are retired.** **Request Review**, **Approve**, **Require a file**, the fixed SLA date, and text, number and yes/no fields set directly on a step are no longer offered. A draft that still uses one cannot be published until you convert or remove it. Published workflows run as before.
- **Engineering blocks** appear in the palette only when the engineering pack is active.
- **A step with a form takes files through the form's file fields**, unless the step still has **Require a file** set.

### Fixed

- **Time allowed typed in the designer now takes effect** on human steps.
- **Escalation reaches the right person.** The step's own assignee gets it first, and every person on the list is reached in turn.
- **The person doing a step sees customer names** in a customer select.
- **The same person cannot pass a two-review check by submitting twice at once.**
- **A field offers only the option sources it can save.**

## 0.18.1 {#v0-18-1}

*23 December 2026.*

### Changed

- **The task page uses the full width.** Files have their own row above the steps, and a long list no longer leaves a hole beside it.
- **The task's description** opens from the arrow next to its title, as on a project.

### Fixed

- **Text reads in its own direction.** A Persian title, name or description reads right to left in the English interface, and an English one left to right in the Persian interface.
- **Shortened text is cut at its end**, not at its start, in either language.
- **My Work sentences** keep a name that mixes Persian and English in the right order.

## 0.18.0 {#v0-18-0}

*23 December 2026.*

### New

- **Parallel steps in one list.** When several of your steps run side by side, the task page shows them as one list in the workflow's order: fold them, see "2 of 3 done", and finished ones turn green. Easy view shows the same list.
- **A history card.** The task's history can be sorted, filtered by person, and **Show in workflow** points out a step in the diagram.
- **Replies and reactions.** Reply to a comment in a task's discussion with a quote, or react to it.
- **Require two-step sign-in.** An admin can require it for the whole workspace (**Settings → Security**). Members without it set it up before they can continue.
- **Move your data.** Workspaces that bring their own server can move the database or files to it, or back to Eduba, from the settings pages. The workspace is paused while the data is copied.
- **Form hide conditions** have a condition builder and a FEEL editor, and mistakes are pointed out while you edit and when you publish.

### Changed

- **The task page.** The description and files sit above the steps, so the step has the full width (on a phone they follow the steps). A step with its own file field no longer shows a second drop area.
- **Publishing a workflow** is refused when a step is set to a person, role or group but none is chosen. Already published workflows keep running.
- **Formulas that cost too much are refused.** A very long or very heavy formula is rejected in the editor and at publish, and stopped if it runs too long.
- **Your own database must use TLS.** Turning TLS off is no longer offered.

### Fixed

- **Hidden form fields** now behave the same on the page and on the server.
- **Cancel task** appears in the task's **Actions** menu for everyone who is allowed to cancel a run.
- **Signing in from another app** returns you to it after you sign in.
- **Role names** on members are readable in the dark theme.
- **Your own storage or database settings** are hidden where the plan does not include them, and a change that is refused no longer takes the workspace offline.

## 0.17.0 {#v0-17-0}

*22 December 2026.*

### New

- **Ask for files in a form.** The form editor has a **File upload** field. Set how many files it takes, which types, and which folder they go to. The person doing the step uploads them as part of the form.
- **A file knows its step.** A file added through a form's file field is listed under the step it was added in, also when several steps run in parallel.
- **Remove a wrong file before you submit.** Until you submit the step, you can delete a file you added through its form.

### Fixed

- **Two open steps on one task.** After you submit one, the other no longer shows as already submitted, typed text no longer carries over, and a file added in the second step is filed under that step.
- **Linked tasks and start forms.** Starting a linked task now checks and saves the answers of the start form, so a step assigned from them no longer opens with nobody.
- **Who may add files** now also applies when a new revision of a task file is added from the documents area.
- **Erasing a user** also removes their passkeys, backup codes, password reset links and push devices.

## 0.16.0 {#v0-16-0}

*22 December 2026.*

### New

- **Subflows that fit each use.** A workflow can now give a subflow a role, a title, a description and a form each time it uses it, so one subflow can serve many departments. Select the subflow in the designer and use **Edit inputs** to change them later.
- **Two ready subflows in every workspace.** **Do and review** sends work to a reviewer and back until it is approved. **Customer submission** packages the documents, records the customer's answer and sends the work back when the customer asks for changes.
- **More customer answers.** An external review step can also offer **Approved with comments** and **Revise and resubmit**.
- **Check input revisions.** A new step tells a workflow whether the work uses the latest revision of the project's inputs, so outdated work can be stopped before a decision.
- **Workflow performance.** In Pro view, **Performance** shows how long each step takes, how long approvals wait, how often work comes back, what is overdue and who holds it. Managers see their own people's steps.
- **Who may add files.** A workflow can name the people who may add files to its tasks. An administrator sets the rule for all other workflows in Settings, under **Files on tasks**.
- **Notice of a new file.** When someone else adds a file to a task, the people who hold its open steps get a notification.
- **Discussion and decision record.** The task page keeps decisions and their reasons apart from the everyday discussion.
- **See where each decision leads.** Every outcome on a decision step says which step comes next.
- **Priority filter in My Work.** Show only the tasks of one priority.

### Improved

- **Safer publishing.** A workflow can't be published when one of its steps would open with nobody assigned because the person comes from a value that nothing sets. A workflow already published keeps running, but may need this fixed before you publish it again.
- **No needless Claim.** A step that names one person is theirs at once.
- **A step's history.** Each step on the task page lists its files, handoffs and send-backs with who and when.
- **Run inspector.** It opens only for people allowed to see it, and lists the run's steps in a table.
- **First sign-in for administrators.** A new workspace administrator starts with the setup page.

### Fixed

- **Submitting a finished step.** Sending a step that was already finished now says so instead of showing an error.
- **Stuck steps in repeated subflows.** When the same subflow runs several times at once, each stuck step is now reported on its own.
- **Many workspaces at once.** One busy workspace no longer slows down the others' workflows.

## 0.15.0 {#v0-15-0}

*20 December 2026.*

### New

- **Create a task in two steps.** Pick the workflow first, then fill in the task. The workflow picker shows each workflow's diagram and a large preview before you choose it. You can also create a new project right from Create Task, and dates use the Jalali calendar when you work in Persian.
- **Step description and required input.** A workflow step can carry a short description, and the person who designs the workflow can require a note, a file or a form before the step can be completed.
- **People on the task page.** The task page shows who is involved in one short line, with an Edit button to change them.
- **Task overview.** Choose which columns the task overview shows, including who holds each task. Each number appears once and the layout follows the width of your screen. Tasks held through an open workflow are now counted.
- **A phone-friendly dashboard.** On a phone the dashboard has a greeting card, figure tiles and a bottom bar with four entries and a More menu. Hold a gadget for a moment to pick it up and drag it where you want it. Customizing the dashboard now starts with Add a gadget, and gadgets follow their height.
- **Click anyone's picture to see their card.** Every member's picture, in My work and in the Reassign dialog too, opens that person's card.
- **Projects cards show labelled counts.** Long names that don't fit are cut with a dotted underline, and hovering shows the full text.

### Improved

- **Designer in one place.** Workflows, Subflows and Forms now open under Designer. Your old links still work.
- **Standards inside Documents.** Standards is now a tab of Documents.
- **Send-backs and take-backs show up at once.** When someone sends a step back or takes it back, a task page you have open updates without a refresh.
- **Notes can't be deleted.** Decision notes and send-back reasons stay on the task for good.
- **Form labels in another language.** A form written in a language other than the one you use now shows its labels correctly.

### Fixed

- **Working steadily under load.** Signing in no longer fails when the database has a brief hiccup, background mail checks pick up workspaces added later, and many workspaces upgrading at the same time no longer crowd the database.

## 0.14.0 {#v0-14-0}

*19 December 2026.*

### New

- **Two-step verification.** In your account's security settings, turn on two-step verification with an authenticator app: from then on you enter a code from the app when you sign in. You also get ten backup codes, each usable once, for when you don't have your phone. You can make a new set of backup codes or turn two-step verification off again.
- **Sign in with a passkey.** Add a passkey in your account's security settings, then sign in with it on your workspace's own address, without typing a password. You can rename and remove your passkeys there.

### Fixed

- **Sign-in and pages failing under load.** When many people were working at once, signing in or opening a page could fail with an error. Eduba now keeps far fewer database connections open, and if the database is briefly busy it says so instead of failing.

### For administrators

- **Help a member who is locked out.** On the members page, an administrator can send a member a one-time link to set a new password (valid for 24 hours) and can reset a member's two-step verification, with the option to remove their passkeys too. The member is told by e-mail.
- **When a workspace administrator is locked out.** The platform operator can now set a new password for a workspace's administrator, send them a reset link or reset their two-step verification. The administrator is told by e-mail.

## 0.13.0 {#v0-13-0}

*18 December 2026.*

### New

- **Customers.** Keep your customers in one place: a list of customers and, for each one, a page with its contacts, documents and logo. When you create or edit a project, pick its customer and the customer's logo shows on the project.
- **Steps on the task page.** A task now shows its steps one after another, with a stepper and the due date of the step you are on.
- **Send a step back, or take it back.** Sending a step back needs a reason, which the person who receives it can read. Until the next step is submitted, you can take back a step you submitted.
- **Plan limits apply.** The number of people, published workflows and runs per month follow your plan. When an action is refused, Eduba tells you which limit stopped it, and the subscription page shows your use next to each limit.
- **AI features follow your plan.** **Settings → AI** shows your Eduba AI credit, how much has been used and the limit per member. Which AI features you can use depends on your plan.
- **Persian or Latin digits.** In the Persian interface you can choose whether numbers show in Persian or Latin digits.
- **Cancel a task whose run is stuck.** If a task cannot move because its run is stuck, you can now cancel it.
- **Current step in the team task list.** The team's task list shows each task's current step and its due date.

### Improved

- **Less explanatory text on screens.** Screens no longer repeat what a heading or a button already says.

### Fixed

- **Forms and workflows.** A number of faults found while testing forms and workflows are fixed.

### For administrators

- **Read-only workspaces.** When a workspace's plan ends, it becomes read-only: people can still open and read their work, but cannot change it.
- **Platform admins get e-mail.** Platform admins now receive an e-mail about events that need them, such as new access requests.

## 0.12.0 {#v0-12-0}

*17 December 2026.*

### New

- **Your dashboard updates by itself.** When a colleague gives you a step or finishes one you were waiting for, the dashboard shows it within a few seconds. You no longer need to reload the page.
- **Time and date on the dashboard.** A new gadget shows the current time and today's date, in the Persian calendar when you use Eduba in Persian. It is part of the default dashboard; if you have arranged your own, add **Time and date** from **Customize**.
- **Keep more than one dashboard layout.** In **Customize**, arrange your gadgets, give the layout a name and select **Save view**. You can keep up to 10 views and switch between them, and **Reset to default** brings back the original dashboard.

### Improved

- **You see where a gadget will land.** While you drag a gadget, the place it will drop into is highlighted.
- **The task overview fits the space it has.** It shows a table where there is room and cards where there is not, without scrolling sideways.
- **Team work includes your own tasks.** If you lead a unit, **Team work** shows you together with everyone below you, including people in sub-units.

### Fixed

- **The task overview filters offer only what applies to you.** **People** appears for unit heads and lists them and the people below them. **Projects** lists the projects you have had a step in.

## 0.11.1 {#v0-11-1}

*16 December 2026.*

### New

- **A task overview on the dashboard, in projects and on teams.** Counts by category, filters and a filtered task list now appear in all three places, so you can see at a glance which tasks are still open.
- **A real dashboard at the door.** The home screen shows server-counted figures, a deadline donut with trends, and project progress — in Easy and Pro alike.

### Fixed

- **Your workspace logo and favicon come back on their own.** The stored picture links expired about a week after upload, so the logo vanished from the header and the favicon from the browser tab. Eduba now keeps the picture's key and re-signs the link whenever it has run out, so branding no longer expires — workspaces whose logo already disappeared see it again without re-uploading.
- **Form publish errors point at the fault.** When publishing a form fails the checks, the error now names the element and the setting you need to fix, instead of one generic message.

## 0.11.0 {#v0-11-0}

*15 December 2026.*

### New

- **Forms.** Build a form once and use it wherever people have to fill something in. **Settings → Forms** lists your forms; the editor lets you drag in text, number, date, choice and checkbox fields, set which are required, show or hide a field depending on another answer, and preview the form before it goes live.
- **Publish a form in versions.** Publishing makes a numbered version and leaves the draft open for the next one. Before it publishes, Eduba lists the workflows that use the form and stops a change that would break them, such as removing a choice that a condition reads.
- **Link a form to a step.** In the designer, a task, decision or review step has a **Form** section. Pick a form and either **Latest published** or one fixed version; the person doing the step fills in that form instead of the built-in fields.
- **Branch on what people answered.** Conditions on gateways can read the answers of a form step, and the designer offers them in the condition builder.
- **Forms speak your language.** Field labels and choices are written once in English and Persian and shown in each person's own language, and so are the form editor, its buttons and its validation messages.

- **Projects that show where they stand.** Each project card shows a progress ring, a deadline bar, start and target dates, and counters for tasks, runs and SLA breaches. Projects can have a target date and be marked Done.
- **Folders that follow the org chart, and your own tags.** On wide screens the projects list has folders built from the org chart; on phones they open in a Folders sheet. Set a project's owning unit when you create or edit it, and add personal tags to filter by.
- **Filter and sort the projects list.** Select Active projects, Open tasks, Running runs or SLA breaches to narrow the list. The Filter and Sort menus do the rest, and active filters show as chips you can remove.

### Improved

- **Block names and default step names follow the reader's language.** A step you did not rename shows its name and description in the language of the person reading it, in the designer, the run view and e-mails.
- **Every block and control step has an icon** in the designer, and subflows and workflows show a picture as an icon.
- **The minimap moves to the left in Persian,** so it no longer covers the search over the blocks.
- **The run view names people and groups** and gives unnamed elements a readable name.
- **A spinner shows while a diagram is being drawn.**
- **Clearer wording and layout** in the subflow editor and in **Use as a step**.

- **The project page header is simpler.** One status badge, the dates, and the description behind a chevron. Edit and Pin are icon buttons.
- **User cards** have a banner, a presence dot and status chips, and open as a bottom sheet on phones.
- **An empty translation box** shows its grey fallback text.

### For administrators
- **Changing a project's target date or owning unit needs the same permission as creating a project.**

- **Forms need the design permission.** People without it do not see **Settings → Forms** or the **Form** section in the designer. Anyone can fill in a form that is linked to a step they are working on.
- **Your own S3 storage is checked when you save it.** Eduba tries the connection, tells you what failed, and no longer accepts an address it must not reach. A workspace's own store never uses the platform's storage key.
- **The upgrade changes the database.** Each workspace gets tables for forms and their versions, and projects get a target date, a folder and personal tags. To return to 0.10.0, restore the backup you took before upgrading.

## 0.10.0 {#v0-10-0}

*13 December 2026.*

### New

- **Subflows can call other subflows.** Build a workflow from smaller pieces you reuse: a subflow can now use another subflow as one of its steps, up to eight levels deep. The designer warns when the nesting goes past four levels, and refuses a subflow that would end up calling itself.
- **Use a whole workflow as a step.** In the designer, **Use as a step** publishes a workflow with the inputs and outputs you choose, so other workflows can add it as a single step.
- **Turn steps into a subflow.** Select a stretch of steps and choose **Extract into subflow**. Eduba works out what those steps need and what they produce, saves them as a new subflow, and puts one step in their place.
- **Open a subflow from the step that calls it,** and come back to the workflow you were in.
- **Update the workflows that use a subflow.** After you publish a new version of a subflow, **Update callers** lists every workflow and subflow still on an older version and prepares a draft of each with the new one. It changes nothing if the subflow's inputs or outputs changed in a way its callers cannot follow.
- **A profile page.** **Settings → Profile** holds your picture, how you like to be addressed, your phone and your location, and for each one who can see it.
- **Status, and when you are away.** Choose **Set status** in the user menu to show an emoji and a short note, cleared after the time you pick. While you have an active delegation, your card says you are away until when, and who covers for you.
- **See who is online.** A person's card shows whether they have Eduba open right now. You can hide this for yourself.
- **Pictures wherever people appear.** My Work, the run timeline, project tasks and history, Team work, linked work and document history show people with their picture, and a name opens their card.

### Improved

- **Long workflows wrap into rows.** **Tidy up** breaks a long workflow into several rows so it fits on the screen, and also arranges the steps inside phases. It now works on a published version and on the run view too; there it only changes what you see and saves nothing.
- **Subflows can do what workflows do.** Steps in a subflow can run in parallel, follow conditions and have deadlines, and a subflow keeps the layout you drew.
- **Runs show which subflow each step belongs to.** The run view groups the steps of each subflow call so you can fold them, and My Work and the task page show the path to a step, for example "Project workflow › Feasibility › Approve".

### For administrators

- **Profile fields.** **Settings → Profile fields** sets which fields members may change and who sees each field by default. Turn off **Show who is online** to hide presence for the whole workspace. A member's row menu in **Settings → Members** has **Edit profile**, and you can add a picture when you invite someone.
- **Silo replaces MinIO for file storage.** The MinIO images were removed from Docker Hub, so the stack now runs `pgsty/silo` and `pgsty/mc`. It reads your existing files in place; the service names, `MINIO_*` settings, ports and volume stay the same. To go back, set `MINIO_IMAGE` to the old image.
- **The upgrade changes the database.** Each workspace gets a column that records which subflow call a step ran in. To return to 0.9.0, restore the backup you took before upgrading.

## 0.9.0 {#v0-9-0}

*12 December 2026.*

### New

- **Group steps into a phase.** In the designer, select the steps of one stage and choose **Group into phase**. They become one named phase that you can click into. Undo puts them back.
- **See who someone is from a task.** On a task's page, people appear with a small picture. Select a name to open a card with their unit and how to reach them.
- **Filter the workflows list by status.** The list shows everything except archived workflows; you can switch to drafts, published, archived or all.
- **A Dependencies page for platform operators.** **Back office → Dependencies** lists every library, image and tool Eduba is built with: the version in use, the latest one, and known security advisories.

### Improved

- **Workflows use newer engine and server software.** The workflow engine, the database and the libraries underneath were all brought up to date. Your work and your settings carry over.
- **The account menu says where each item goes.** It now reads **Display preferences**, **All notifications** and **Notification settings**, which opens your notification settings directly.
- **A task opens with its layout already in place** while it loads, with the title when you came from a list.
- **The workflows list is clearer.** A workflow with no runs says **No active runs**, and a draft of a published workflow shows which version is still live.
- **A link to a workflow opens it in the designer.** If it cannot be opened, the page says whether it was not found or you do not have access.

### Fixed

- **Reopening a workflow right after editing it** could show an older version, or the start screen. It now shows what you saved.
- **A deleted account no longer shows as a code** in a run's activity. It reads **Deleted user**.

### For administrators

- **Upgrading needs a database dump and restore.** This release moves from PostgreSQL 16 to 19, and 19 cannot open the old data directory. Take a backup with the version you run now, start the new version with empty database volumes, and restore into it. If you start it on the old volume, it stops with an error and leaves the data as it was.
- **Valkey replaces Redis.** It reads the data Redis wrote, so copy that volume across when you upgrade.
- **The workflow engine upgrade is one-way.** Each workspace's engine tables are upgraded the first time they are used. To return to 0.8.1, restore the backup you took before upgrading.
- **Also updated:** Node.js 26, Java 25 and the monitoring images.
- **The live version check is off by default.** Set `DEPENDENCY_STATUS_ENABLED=true` to let the worker ask the public package registries and the OSV vulnerability database once a day. Set `DEPENDENCY_STATUS_PROXY_URL` if the server reaches them through a proxy.

## 0.8.1 {#v0-8-1}

*11 December 2026.*

### Fixed

- **Security updates for the libraries Eduba runs on.** The server, the background worker and the web app now use library versions that fix published security problems, among them a way to skip a sign-in check in the web server framework, an SQL injection in the database layer, a crash one connection could cause in live updates, and a slowdown a crafted list of e-mail addresses could cause when mail is sent. Nothing changes in how you use Eduba.
- **A failed database query no longer leaves personal data in the logs.** The error log and the error report keep the query, but not the values sent with it, such as e-mail addresses.

### For administrators

- **Proxies in front of the API must reach it from a private address.** With `TRUST_PROXY_HOPS` set, the API reads the client address only from proxies that connect from a loopback or private address (the Docker network, the host). A proxy on a public address is no longer trusted, so a client cannot choose its own address. The default setup needs no change; if a proxy reaches the API from a public address, see the self-hosting guide.

## 0.8.0 {#v0-8-0}

*10 December 2026.*

### New

- **Edit workflows by touch on a tablet.** In the designer, drag with one finger to move around the diagram or to move a step, drag from a step's connect button to another step to join them, and pinch with two fingers to zoom. Dragging a block in from the **Blocks** panel still needs a mouse; on a tablet, tap the block to place it.
- **Look around a workflow on a phone.** The designer stays view-only on a phone, but you can now move around the diagram, zoom with two fingers and select steps by touch.
- **A hint for steps off the left edge.** When steps are scrolled out of view to the left, the designer shows "N more steps to the left", like the hint on the right. Tap it to scroll back.

### Improved

- **The phone keyboard no longer covers what you type.** The page fits the space above the keyboard, the bottom navigation hides while you type, and Save bars stay above the keyboard.
- **On desktop, the Persian page scrollbar is on the left edge** of the window, instead of next to the side menu.

### Fixed

- In Persian, the designer's "more steps to the right" hint showed on the left side of the diagram.

## 0.7.0 {#v0-7-0}

*9 December 2026.*

### New

- **Build a gate's condition without typing a step name.** In the designer, each exit of a gate offers rows: pick a step, one of its fields, an operator and a value. Join rows with **All of** or **Any of**, and add a group for more. **Advanced (FEEL text)** is still there for what rows cannot say, and a condition written earlier opens in it unchanged.
- **Suggestions and checks while you write a condition.** The text editor lists the steps before the gate and their fields as "Step › Field", then the values a field can take. It checks the condition as you type. A field the step does not have, or a condition that is never true or false (for example `==` instead of `=`), stops publishing; an unknown name or a value the field cannot take only warns.
- **Mark an exit as "Otherwise".** One exit of a gate can be its default path, taken when no condition matches. A gate with several conditions and no default shows a warning.
- **Reference names you can see and change.** A step that produces values has a **Reference name** under its name; new steps get readable ones such as `review_1`. Renaming one updates every condition and setting that uses it, in one undo step, and keeps the step's translated labels. A name another element already uses is refused, and the message says which.
- **See where a gate's conditions come from.** Select a gate or one of its exits and the designer lists all its exits together, highlights the steps the conditions read and draws dashed lines to them. They disappear when you select something else and are never saved in the diagram.

### Improved

- When no exit of a gate matches and there is no "Otherwise" exit, the run stops with a plain message instead of an internal error.
- A checkbox the person leaves out on a human step now counts as unticked, so a gate can test it. Before, an API call that left out a required checkbox was rejected.
- A published version opens read-only in the designer.
- The run page names its steps and shows their hints from the version the run started on, not from the current draft, so renaming a step no longer strips them from running work.

### For administrators

- When a run stops because no exit matched, the worker log also holds the values compared, cut to 40 characters each. People on the task see only the plain sentence.

## 0.6.0 {#v0-6-0}

*9 December 2026.*

### New

- **Start a linked task from a running task.** A workflow can list the workflows its tasks may start. From a task's **Actions** menu, choose **Start linked task…**, pick one of those workflows and fill in its details. A workflow step can also start a linked task by itself, and a later step can wait until the linked tasks are done.
- **Linked work on the task page.** A task lists the linked tasks it started that you may open, with their workflow, status and who started them. A linked task says which task it was started from.
- **A claimed step is yours alone.** When a step is offered to several people, **Claim** keeps it for you until you **Release** it, and submitting a shared step claims it for you. Others see who holds it and cannot submit it. Only the person who claimed it can release it or hand it to another member of its pool.

### Improved

- **Administrators can take back a held step.** If someone holds a step and does not move it, a workspace administrator can take it back or hand it to anyone, giving a reason.
- **The task's Activity tab shows who claimed, released, took back or handed on each step,** with the reason.
- A claim goes back to the pool when the task is assigned to someone else, when the claimer loses the step's role or is deactivated, and when an overdue step moves up its escalation chain.
- Role and group changes now apply at once. Before, a removed permission kept working for up to a minute.
- **Settings → Notifications** describes your own notification preferences.

### Fixed

- The AI assistant's guided interview for building a workflow works again.
- Live updates resume by themselves after a short server interruption. Before, the run and task pages could stop updating until the server was restarted.

## 0.5.0 {#v0-5-0}

*8 December 2026.*

### New

- **The org chart is now a tree, and everyone can see it.** It draws your departments and teams from the top down, with each unit's head and members, and you can fold branches. On a phone it is an indented list. In Easy mode, open it from the account menu. Only people who manage members can change it.

### Improved

- **Settings shows only what you can change.** Most people now see the org chart and their own preferences. Members, roles, user groups, storage, subscription, email and the other administration pages appear only for those allowed to manage them.
- When you pick a person, to assign a task, staff a step or delegate your work, you see their name and unit.
- Other people's e-mail addresses, account status and roles are now visible only to those who manage them, in the app and through the API.

### For administrators

- API tokens and AI agents whose account may not manage members can no longer list members or roles (`list_members`, `find_member`, `list_roles`). Use `list_directory`, which returns names and units.
- The general settings API no longer changes the workspace's sign-in security or appearance settings. Use **Settings → Access & audit** and **Settings → Branding**, or their own API routes.

## 0.4.1 {#v0-4-1}

*8 December 2026.*

### Fixed

- If a step reaches you through a role, a group or a delegation, you can now attach files to the task and upload new revisions. Before, the upload button was shown but the upload was refused. The button now shows only when you may upload.
- After you submit a step, the run page no longer stays on "Waiting" when a live update is lost: it refreshes itself within about 10 seconds. The run page and the task page now show the same step count.

## 0.4.0 {#v0-4-0}

*8 December 2026.*

### New

- **A review step.** Workflow designers can use the new **Review** block for a step that approves work or returns it. Whoever returns the work must write why, and the reason shows on the task and in the run inspector. The designer can also list earlier steps whose performer may not review them, so nobody approves their own work.

### Improved

- A deadline and its overdue reminder now work on every human step, including steps placed straight from the block palette. An escalation chain on such a step still runs only inside a subflow; the designer warns you when it will not run.
- Decision steps that run side by side each keep their own result, so each path after them follows its own choice.

### Fixed

- Automated steps in a workspace could stop running when a workflow had two of them waiting at the same time. They now keep going.

## 0.3.0 {#v0-3-0}

*7 December 2026.*

### New

- **Unit heads.** A workspace administrator names the head of each unit in **Settings → Org chart**. The head can open the work of everyone in their unit and the units under it, open or completed, where that person created the task, is responsible for it or reviews it. The head can read that work but cannot change it.
- **Team work.** Heads get a **Team work** page in Pro with their team's open and completed tasks, filtered by person, and a **My team** panel on the Easy home showing each report's open and overdue work.
- **Changes from the assistant wait for you.** When you ask the assistant to change something, for example to create a project, it shows a card with the change. Nothing happens until you confirm it.
- **Agents and API tokens.** Scripts and AI agents can work in Eduba as a machine user, with an API token that a workspace administrator creates under **Settings → Members**. A token can do only what the machine user's roles allow. The [agent guide](/docs/agents) explains tokens, the REST API, its OpenAPI description and the MCP server.
- **MCP server.** On the Enterprise plan, an administrator can switch on the MCP server in **Settings → AI assistant**, so AI agents can read and build workflows and subflows, start tasks and more. Publishing, reopening and deleting take two calls: the agent sees what will change first.

### Improved

- The run inspector diagram no longer shows the bpmn.io logo.

### For administrators

- Set a member's password or revoke a pending invite from the member's menu in **Settings → Members**.
- Every change to who can read whose work (a unit head, a move in the org chart, a member's unit) is written to the audit log, and the audit log says whether a change came from the web app, the API, MCP or the assistant.

## 0.2.0 {#v0-2-0}

*7 December 2026.*

### New

- **Easy and Pro.** Choose how Eduba looks from the avatar menu or **Settings → Display**. Easy is for getting your work done: it opens on **Home** and puts the design and administration tools away. Pro keeps everything, and nothing about what you are allowed to do changes between the two.
- **Home in Easy.** Small panels show your steps, what is due soon, what waits on others, your pinned projects, notifications and quick start. Add and arrange them from the **Gadget library**.
- **One card per task in Easy.** The task shows the step you are on, one main action and a "step N of M" counter.
- **Project progress.** The projects list, your pinned projects and the project page show how far each project is, and the project page compares it with the plan.
- **All steps.** Open the full list of a task's steps and filter it to yours, the ones still to go or the finished ones.
- **Search for a person.** Wherever you choose a person, search by name or e-mail.
- **Send a new revision from a step.** When a step asks for a file, add it as a new document or as a new revision of one the task already has.
- **A step without a decision.** Workflow designers can use the new **Task** block for a step that only collects values or a file.
- **File views.** See a task's files as a list, with details or as icons, each marked with its file type.

### Improved

- Notes and other text you type when you complete a step now appear in the task's comments and activity and in the run timeline, where others who can open the task or run can read them.
- Everyone on a run's project, its assignees and the task's creator and reviewer can see the name, order and status of every step, including the ones still to come.
- A long workflow shows the current step and its neighbours, and the task page, My Work and the run page count steps the same way.
- The task page puts what you need to act on first, and decision choices sit in one row with icons.
- My Work names the project and the role a step was sent to.
- The activity feed and run timeline show the exact date and time.
- Opening a notification marks it as read.
- New projects can have a description.
- Documents and page headers fit a phone screen, messages appear at the top of the screen, and the sidebar button sits on the sidebar's edge.

### Fixed

- The action card no longer carries a comment or note over from an earlier step, or reports that the form could not be loaded after you submit.
- The heading of a step's form follows your language.
- The People panel no longer appears empty while it loads.

### For administrators

- Set the default display mode for new users in your workspace settings.
- Changes to a task's due date, priority or owner unit are written to the audit log.
- Two subflows can no longer share a name.

## 0.1.0 {#v0-1-0}

*6 December 2026. The first numbered release.*

### New

- **Choose a person when you create a task.** A workflow can ask for people on its start form, for example the responsible engineer. The steps assigned to that field go to the person you pick, and you can change the person later from the task page.
- **Install Eduba as an app.** The web app can be installed from your browser's install prompt or menu and opens with its own icon.
- **A failed integration step becomes a task.** When a step that talks to another system fails, a person gets a task to retry it or give it up.
- **Delivery e-mail carries the documents.** Documents you deliver by e-mail are attached to the message.
- **Push notifications.** Turn them on for a phone or computer in **Settings → Notifications** and get tasks assigned to you, due-soon warnings and failed runs even when Eduba is closed. You choose which events push, per device. On iPhone and iPad, add Eduba to the Home Screen first. An administrator has to enable them for the installation.
- **Version and release notes.** The user menu shows the version, and **What's new** opens this page.

### Improved

- The **View in Eduba** button in notification e-mails opens the task or run it is about.
- Setting a password now follows your workspace's password policy.
- The inbox can show the tasks you created or are responsible for, and clicking a row opens the task.
- The task page updates its steps as they happen. The New task dialog tells you when the first step goes to a role or group instead of a person.
- People who are invited, suspended or retired appear disabled in assignee pickers.
- Formulas, names and text you type keep their own direction on right-to-left screens.
- The workflow designer fits the window and lays out diagrams that have no layout yet.

### For administrators

- The API now lives under `/api/v1`.
- Push notifications stay off until you set `WEB_PUSH_ENABLED=true` for the API and the worker; the [notifications page](/docs/notifications) lists what else to check.
- The back-office lists the outgoing e-mail the platform sent.
