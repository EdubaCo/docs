---
id: own-address
slug: /own-address
title: An address in your own domain
sidebar_label: Your own address
sidebar_position: 14.1
description: Open the workspace at a name in your own domain, such as erp.example.com, beside its Eduba address.
---

# An address in your own domain

Your workspace can open at a name in your own domain, such as `erp.example.com`, beside its Eduba address. Both lead to the same people, projects and files. The Eduba address always works, so you can still get in when something is wrong with your domain.

Workspace administrators set it up in **Settings → Address**. It comes with the **Enterprise** plan, and a workspace can have one address of its own.

## Set it up {#set-up}

1. Open **Settings → Address** and choose **Add your own address**.
2. Type a name in your domain that nothing else uses, such as `erp.example.com`. A whole domain (`example.com`) can't be used. Choose **Add**.
3. Enter the two DNS records that the page shows where the DNS of your domain is kept. If somebody else looks after it, choose **Copy for IT** and send them the text.
4. Wait until the address says **Working**. Eduba looks for the records by itself, and **Check now** looks at once. When it finds both, it gets a certificate, so the address opens with https.
5. Open the address and sign in there once.

| Record | What it does |
|---|---|
| CNAME | Leads the name to your workspace |
| TXT | Shows that the domain is yours |

Some DNS providers want the short name of a record and others the full name. The page shows both. Keep both records for as long as you use the address.

If nothing is found within 14 days, the address is taken off the page, and you can add it again.

### When a record isn't found

- **Doesn't match** means that the record is there with another value. The page shows what it found. Compare it with **Value**.
- **Not found yet** can last up to a day, depending on your DNS provider.
- If your DNS provider offers to pass the traffic through its own servers (a proxy), switch that off for this name.
- If your domain has CAA records, they must allow Let's Encrypt.

## Use it for new links {#new-links}

On **Settings → Address**, choose the address under **Address for new links**. From then on, invitations, emails and shared links open at it.

- Links that were sent before keep working.
- People sign in once more at the new address, and allow notifications there again. A passkey works at both addresses in browsers that support it.
- An answer that was written offline is sent from the address where it was written.
- All administrators get an email.

If you use your own file storage, it must allow the new address. When it doesn't, the page shows the rule to add there.

To go back, choose the Eduba address in the same place.

## If the address stops working {#stops}

Eduba checks the address every hour. When three checks in a row find that it no longer leads to Eduba, new links use the Eduba address again and the administrators get an email. Put the records back and the address works again. If nothing changes for 7 days, the address is removed.

When the Enterprise plan ends, the address works for another 30 days.

Eduba can also switch an address off. The page then shows the reason.

## Remove it {#remove}

1. On **Settings → Address**, choose **Remove…**.
2. Choose when. With the later date, 7 days from now, phones can still send answers that were written offline. With **Now**, answers that haven't been sent are lost.
3. After that date, delete both DNS records.

New links use the Eduba address at once. Links that were sent with your own address stop working when it is removed. The page lists the open invitations among them, and **Send again** sends each one with the Eduba address.
