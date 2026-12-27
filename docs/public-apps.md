---
id: public-apps
slug: /public-apps
title: Apps for people outside
sidebar_label: Apps for people outside
description: Open an app to customers and suppliers at an address of its own, to collect answers or hand out files.
---

# Apps for people outside

A public app is a page at your own address, such as `https://your-company.example/p/comments`. People outside your company open it without an account. They can send a form, fetch files that you put there, or both.

Your plan decides how many public apps can be open at the same time, and how many requests from outside they take in a month. **Share** shows both under **Used**. To open one, you need the `managePublicApps` permission, which workflow administrators have.

## Start with a ready-made app

Open **Apps**, then **Manage**, and press **Ready-made**.

| App | What it does | Who may open it |
|---|---|---|
| **Comments** | Collects what customers think | Anyone with the link |
| **Issue report** | Takes a report with photos, which you approve or reject | Anyone who signs in with a code |
| **Survey** | Asks a few questions about your work | Anyone with the link |
| **File pickup** | Hands out files | Only people on the list |

It comes as a draft and closed, and you own it. Change its form and its people as you like, press **Publish**, and then open it as below.

To make your own, press **New app**. Under **What it offers**, choose a form, files, or both.

## Open it

1. Open the app and go to **Share**.
2. Check the **address** and choose **Who may open it**:
   - **Anyone with the link:** nobody signs in, so you do not know who sent an answer.
   - **Anyone who signs in with a code:** a visitor types an email address and gets a code there.
   - **Only people on the list:** the same, but only for the people you add under **Visitors**.
3. Write the **texts**. If you collect names or other personal details, write a **privacy notice** and say what you do with them.
4. Switch on **Open this app to people outside**.

Send the link, or print the **QR code**. If you change the address later, old links and printed codes stop working.

You can also set the day it opens, the last day, the most answers, and one answer from each person.

### Why it does not open

Eduba refuses to open an app that would show your company to strangers or that could not work for them. The message says which part it is:

- The form lists employees or records, or fills in something from an employee's profile.
- The form asks for a file, and people do not sign in.
- A step goes back to the sender or their manager, or to somebody an answer names.
- The workflow calls another workflow, or starts a task before one of you has done a step.

If a later change of the form or the workflow causes this, the page closes by itself and the owner is told.

## Who may sign in

**Visitors** has the list. You can add an email address, every address at a domain such as `@acme.com`, or the contacts of a customer. **Import CSV** adds many at once.

Below it are the people who have signed in. **Block in every public app** shuts somebody out at once.

An address that is not on the list gets no code, and the page does not say so. If a customer says that no code arrives, look at the list first, and then ask them to look in their spam folder.

## Files for visitors

In an app that offers files, **Files** is where you put them. For each file you choose who gets it: everyone who may open the app, the contacts of customers, or some addresses.

- **New version** replaces a file, and visitors see that it is new.
- **Withdraw** takes it off the page. You can put it back.
- **Fetched by** shows who has the version of now.

## Files from visitors

If people sign in, the form can ask for files. A visitor can send up to 5 files of 10 MB each: photos, PDF, Word, Excel, PowerPoint and text. Files with macros and the old formats `.doc`, `.xls` and `.ppt` are refused.

:::warning
Eduba checks the kind of a file, but it does not look for viruses. Open files from outside with the same care as files from an email.
:::

## Read the answers

Requests from outside are in the app's table of requests, beside those of employees. You can filter it and download it as a CSV file. A step for one of you appears in [My Work](./my-work.md), as with every app.

Visitors who sign in see their own requests on the page: received, in progress, or the result. They never see names of employees, steps or comments. With **Mail to the sender**, they also get a mail when the request comes in and when it is finished.

## Mail in your own name

Codes and messages come from Eduba's address with the name of your company. To send them from your own server, an administrator fills in **Settings**, then **Outgoing email**.

## When the page closes

- **Too many answers in one day.** Look at them, because it may be a robot. Then open the page again.
- **The requests of this month are used up.** Files can still be fetched. Forms open again next month.
- **Eduba closed it.** The reason is on **Share**. Only Eduba can allow it again.

## Delete what you no longer need

- **Delete answers** on **Share** deletes the answers and their files some months after a request ended. The number and the result stay.
- **Erase** under **Visitors** deletes one person: the name, the address, the answers and the files they sent. This cannot be undone. You need the `manageUsers` permission. Answers that a workflow copied into linked tasks are deleted too. A task that is still open goes on without them, so a decision that depends on such an answer may need a person.
