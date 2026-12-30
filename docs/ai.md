---
id: ai
slug: /ai
title: AI workflow assistant
sidebar_label: AI assistant
sidebar_position: 13
description: Configure AI and use it to draft and explain workflows.
---

# AI workflow assistant

The workflow designer's AI assistant can draft a workflow from a process description, revise a proposed draft, or explain the current diagram. AI availability depends on the workspace's plan, permissions, and configuration. An administrator must enable it; AI must come from Eduba or from your own provider.

## Configure AI

Your plan decides which AI features the workspace has, whoever provides the AI. **Settings → AI assistant** lists them next to the switch.

An authorized workspace administrator opens **Settings → AI assistant**, enables the assistant, chooses who provides AI, and saves:

- **Eduba AI** needs no setup. It uses [AI credit](#ai-credit). If it cannot be selected, the platform operator has not set it up; see [App admin](./app-admin.md#ai-and-credit).
- **Your own provider and key** uses a model you select and the settings that model needs. An Ollama configuration (your own model server) requires its base URL: a public `https` address. Addresses on a private network are refused. Ollama asks for no key, so limit who can reach the server. Saved API keys are not shown again; leave a saved key field blank to keep it. You pay the provider directly, and Eduba does not measure or limit this use.

### Where your text goes {#where-text-goes}

A hosted model runs outside Eduba, so the text it works on leaves the server. Eduba names the address in each place that can send something: on an AI step in the designer, in the publish dialog with the list of those steps, and on a mailbox that AI sorts. The address follows the workspace's current model, so it changes when an administrator changes the model.

The first time AI is used in a workspace, a notice names the address. It is shown until somebody chooses **Understood**, and again after the model moves to another address. A model on your own private network shows no address and no notice.

To make sure that Eduba AI never serves the workspace, choose **Your own provider and key** and switch on **Never use Eduba AI**. If your model is then removed, AI stops.

### Your own endpoint {#own-endpoint}

Some servers reach AI providers through a proxy. There, a custom endpoint needs a platform admin's approval before you can save it. In **Settings → AI**, under **Your own endpoint**, enter its host, say why you need it and choose **Ask for approval**. The endpoint must use HTTPS on port 443. The platform admin approves or rejects the request in the back office, under **AI endpoints**, and can withdraw an approval later.

## AI credit {#ai-credit}

With Eduba AI, each request is charged in US dollars according to its length. The plan's monthly allowance is used first. It renews on the 1st of each month (UTC), and what is left does not carry over. After that, purchased credit is used; it does not expire.

**Settings → AI assistant** shows what is left, this month's use by member, and changes to purchased credit. Workflow steps and incoming email are listed as **Automation**.

**Monthly limit per member** applies to each member separately. A member who reaches it cannot use AI until the next month or until an administrator raises the limit. Automation does not count toward it.

When the allowance and the credit are used up, AI stops and administrators get a notification. Workflow steps that ask AI for a decision then go to a person, as they do when the plan has no AI steps. A request that is already running still finishes, so the balance can end slightly below zero.

You can ask for the unused part of purchased credit back: see [Refunds](./subscription-and-referrals.md#refunds).

## Draft a workflow

1. Open a workflow draft in the [designer](./workflow-designer.md) and open the AI assistant.
2. Describe the process and select **Generate draft**. The result appears on the canvas as an unsaved AI draft.
3. Review the proposed steps, assignments and reported issues. Use **Modify** to request changes, or **Discard** to remove the suggestion.
4. Accept the draft when it is suitable. Validate and publish it through the normal workflow controls; accepting does not publish it.

Use **Explain this workflow** to request a plain-language explanation of the current diagram. Check generated content carefully: the assistant can misunderstand the process, and the designer's validation does not replace review of business rules and access. If the assistant is unavailable, check the plan, enablement, AI credit or provider configuration, and your access with an administrator.

## Let AI answer in a workflow {#ai-answer}

The step **AI answer** reads values from earlier steps and gives answers of the types you choose. For example, it finds the supplier and the total in the text of an order.

1. Add the step after the step whose form collects the text.
2. Write what AI should do, and choose the values it reads. It sees no others.
3. List the answers. Each one is a text, a number, yes or no, a date, or one option of a list.
4. Add a decision after the step on **answered**. When AI is off, out of credit, cannot be reached or gives an answer of the wrong type, the workflow takes the other way, where a person does the work.

AI does not choose the way. To use an answer in a decision, show it to a person first: in the next form, let a text field start with an earlier answer and enter the answer's name in the workflow, such as `sort__supplier`. The decision then reads what the person confirmed.

The run's record shows how many tokens the step used, and what it cost with Eduba AI.

## Read a purchase order or another PDF {#read-document}

The step **Read a document** finds values in a PDF that somebody uploads in a form, such as the number, the date and the total of a purchase order.

1. Give an earlier step a form with a file field. Limit it to one PDF.
2. Add **Read a document** after it and choose that field under **File to read**.
3. Press **Fields of a purchase order**, or add your own fields. Each has a name and a type.
4. After it, add a decision on **answered**. Send the work to a person when the file could not be read.
5. Let a person check the values before the workflow uses them.

Each value must stand in the document. Eduba looks up the line that AI took it from, and leaves the value empty when the line is not there or shows something else. For **Yes or no** and **One of a list** it can only check that the line is there, so look at those with more care. Persian dates and digits are understood.

**What it cannot read:** a scan or a photo, a file with a password, a file over 20 MB or 50 pages, and the list of items in an order. When a form asks for a file that AI will read, the field says so and names the address its text goes to.

## Rira, the chat assistant {#rira}

Rira is in the app when the plan includes the chat assistant and AI is set up. Open it with the button beside **Help** in the top bar, type your question or request and press Enter (Shift+Enter starts a new line). Rira works with your own permissions and uses the workspace's AI credit. Check what it tells you.

Before first use, Rira shows what it can read and which AI provider it goes to, and asks you to confirm. An administrator confirms once for the workspace, in Rira or in **Settings → AI**; then each person confirms once. Until both have, Rira reads and sends nothing. Comments and reasons written on tasks, the audit log and finance records that show bank account numbers are left out. You are asked again only if the provider changes or Rira can read a new kind of data.

Ask how to do something in Eduba and Rira looks it up in this guide, in your language or else in English, and puts a link to the page under its answer. It reads only the pages you may open. If it cannot search the guide, it says so.

During a [lesson](./getting-started/your-first-task.md) Rira knows which lesson and step you are on. When it cannot help, **Send to support** opens the [feedback form](./help-and-support.md) with your question in it, where the form is switched on; you can change the question before you send it, and nothing else from the chat goes with it.

When Rira wants to change something, it shows a card with the change and its details. Nothing changes until you confirm it; **Discard** drops the proposal. A proposal expires if you do not answer it in time.

**Earlier chats** lists your own chats, where you can open one, continue it or delete it. Nobody else can read them from the app, administrators included. Messages are removed 90 days after they were written. If your workspace runs on its own database, whoever runs that database can read the chats there.
