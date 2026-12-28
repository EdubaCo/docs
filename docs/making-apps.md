---
id: making-apps
slug: /making-apps
title: Making an app
sidebar_label: Making an app
description: Add a ready-made app or make your own, choose who approves, and decide who can use it.
---

# Making an app

An app joins a form with a workflow. People see the form, and the people who decide see a step in My Work. To make apps, you need the `publishDefinition` permission. To add a ready-made app, you also need `importPack`.

## Add a ready-made app

1. Open **Apps**, then **Manage**.
2. Choose **Leave** or **Business trip**. Eduba adds the form, the workflow and the roles it needs, and opens the app as a draft.
3. Go to **People**. If it says that nobody is in a role yet, ask an administrator to put somebody in it.
4. Press **Publish**.

You can change everything about a ready-made app, as with your own.

- **Leave** goes to the sender's manager and then to HR.
- **Business trip** goes to the sender's manager. After approval, Eduba starts a task for each thing the trip needs: a company car, tickets, a hotel or petty cash. The traveller then reports on the trip and its costs, and finance settles them.

## Make your own

Press **New app**. It has three steps.

1. **Form.** Give the app a name, a sign and the letters its numbers start with, such as `LV`. Choose a published form, or make a new one.
2. **After it is sent.** Choose what happens:
   - **Only collect the answers:** nobody has to decide.
   - **One approval** or **Two approvals:** choose the sender's manager, a role or a person.
   - **A workflow you already have:** for anything longer. Its start needs a form, and the workflow cannot need a project.
3. **People.** Choose who can use the app, who owns it, and whether it is private.

**Save draft** keeps the app to yourself. **Publish** opens it to the people you chose. If something is missing, Eduba says what and does not publish.

## Before you publish

- **Managers.** The manager is the head of the sender's unit in the [org chart](./roles-org.md). For a head, it is the head of the unit above. The People step names anyone who has no manager. Their requests would wait until an administrator names somebody.
- **Owner.** The owner sees every request of the app.
- **Private.** Unit heads normally read the requests of their people. In a private app, they read one only when it is their step.

## Change an app later

**Manage** lists the apps, and each one has a menu.

- **Edit** changes the app. Requests already sent stay on the workflow they started with.
- **Pause** stops new requests. Open ones go on.
- **Archive** ends the app for good. Its requests stay readable.
- **Open in the designer** opens the workflow. To show how a request ended, set **Result** on each End step to Approved, Rejected or Done. If you change a ready-made workflow there, Eduba keeps your version.

## People outside your company

An app can also be open to customers and suppliers, who need no account. See [Apps for people outside](./public-apps.md).

## When nobody can take a step

This happens when the sender has no manager, or is the only person in the role. An administrator opens the request and presses **Name somebody**.
