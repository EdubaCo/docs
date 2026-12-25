---
id: customers
slug: /customers
title: Customers
sidebar_label: Customers
sidebar_position: 6
description: Keep each customer's details, contacts, logo and documents in one place and link projects to it.
---

# Customers

A customer is a company you do projects for. Open **Customers** to see the list with each customer's location, number of projects and number of contacts. Select a name to open its page.

## Who can see and change customers

Two permissions control this area. An administrator grants them in **Settings → Roles**:

- **View customers** shows the list, the details, the contacts and the documents.
- **Manage customers** also allows creating, importing, editing, merging and archiving customers, and changing their logo, addresses, contacts and documents.

Anyone who can create projects can pick a customer for a project or type a new name, but does not see the customer's details without one of these permissions. By default only the workflow administrator role has them.

A form can ask for a customer. Whoever holds the step sees the customers' names in that list, and nothing else about them, even without one of these permissions.

## Add or edit a customer

1. Open **Customers** and select **New customer**.
2. Enter the name. The tax ID, website, phone, email, address and notes are optional.
3. Select **Create customer**.

Two customers can't have the same name. If the name is taken, Eduba shows a link to the customer that has it. To change the details later, open the customer and select **Edit**. A new name also appears on the customer's projects.

## Add customers from a file

If you already keep your customers in a spreadsheet, save it as CSV and add them all at once.

1. Open **Customers** and select **Add from a file**.
2. Pick the CSV file, or paste its text.
3. Select **Preview**. Eduba checks every row and saves nothing yet.
4. Select **Add … customers**.

The first line of the file holds the column titles, in English or Persian. Only **Name** is required. Tax ID, Website, Phone, Email, Address name, Address, City, State or province, Country, Postal code and Notes are read as well.

In the preview each row is one of these:

| Status | What happens |
| --- | --- |
| **Ready** | The customer is added. |
| **Already here** | You have a customer with this name, perhaps archived. It stays as it is. |
| A problem, such as a missing name or an invalid email | The row is left out. Correct the file and add it again; the customers already added are skipped. |

A file can have up to 5000 rows.

## Addresses

A customer can have several addresses, such as a head office and a plant. Each has a name. One of them is the main address, and the customers list shows its city and country.

- Select **Add address** (the plus sign) in **Addresses** to add one. The first address becomes the main one.
- In the menu of an address, select **Edit address**, **Remove address** or **Make main address**.
- If you remove the main address, the oldest of the others takes its place.

## Logo

Open the customer and select **Upload logo**. Any image your browser can open works. Eduba scales it down to fit and cuts nothing off. Everyone in your workspace can see the logo, because it also appears on projects.

## Contacts

The **Contacts** tab lists the people you deal with, with their job title, email and phone. One of them can be the main contact. Removing a contact deletes their details for good.

## Documents

The **Documents** tab holds files that belong to the customer rather than to one project, such as a frame contract or a price list.

- **Upload document** adds a file under its own name. To replace a file, use **New revision** on its row; the earlier revisions stay in **History**.
- Only people with a customer permission can open these files. They do not appear in **Documents**, in search or in shared links.
- A document can't be deleted.

## Merge two customers

When the same company is in the list twice, merge one into the other.

1. Open the customer you want to get rid of and select **Merge into another customer**. In the new design it is under **More actions**.
2. Choose the customer to keep.
3. Select **Merge**.

The customer you keep gets the projects, contacts, addresses and documents of the other one. It keeps its own name, logo, main contact and main address, and details it doesn't have, such as a phone number, are filled in. If both have a document with the same name, the moved one gets a number, such as *Price list (2).pdf*.

Old links to the merged customer open the one you kept, and so does typing the old name on a project. **You can't undo a merge.**

## Archive a customer

Select **Archive** on the customer's page when you no longer work with it. An archived customer is not offered for new projects, and its existing projects stay as they are. Turn on **Show archived** in the list to find it again, and select **Restore** to bring it back. Customers are never deleted.

## Related

- [Projects and portfolio](./projects.md) — link a project to a customer.
- [Documents](./documents.md) — project and workspace files.
- [Roles and org chart](./roles-org.md) — grant the customer permissions.
