---
id: packs
slug: /packs
title: Pack management
sidebar_label: Pack management
sidebar_position: 11
description: Import, activate, and publish workflow packs.
---

# Pack management

A pack bundles reusable workflow content and may include role definitions and policy rules. Importing requires `importPack`. Publishing a pack is subject to permissions and plan availability. See [Subflow library](./subflow-library.md) for working with individual subflows.

## Import and activate

1. Open the subflow library and choose **Import pack**. Browse the marketplace or choose to upload a signed `pack.json` file.
2. For an uploaded pack, choose **Use certified** to reference the publisher's definitions, or **Fork to tenant library** to make editable copies. Review the preview, including roles and policy-rule changes, then import.
3. Open **Finish setup** if activation does not start immediately. Map required pack roles to existing workspace roles or groups. An authorized user can also create matching roles automatically.
4. Resolve any reported block conflicts and select **Activate**. Unmapped optional roles do not block activation, but their associated rules and assignments remain inactive until mapped.

### Packs that bring their own subflows

A pack that another workspace published contains its subflows, the subflows those call, and their forms. Such a pack is always installed as a copy, whatever you chose in step 2. The preview lists what it copies.

- The copies are drafts in your subflow library. Publish them to use them, starting with the ones that other copies call.
- Installing the same version again makes no second copy.
- A newer version of the pack updates a copy that nobody changed. The new content is a draft again, and running work keeps the revision it started with. A copy or form that you changed or archived is kept, and the result names it.
- The copies are yours. They stay when the pack changes or leaves the marketplace.

A pack that was built before packs contained their subflows cannot be installed in another workspace. Ask its publisher to build a new version.

If verification or activation fails, read the displayed error and check the signature, role mappings, conflicts, and your permissions. Pack-applied rules may be shown as locked in the [permission matrix](./policy.md).

## Take content to another workspace without a pack

To move workflows, subflows, forms and roles by hand, use a file instead. **Export file** in the pack builder saves the ticked subflows and roles, and whoever receives the file imports it as drafts. See [Export and import workflows as a file](./workflow-designer.md#export-and-import).

## Publish a pack

Where available, select **Publish a pack**, choose published organization-owned subflows, supply a pack ID and version, and select the roles and rules to include. The pack also takes along every subflow that the chosen ones call, and the forms they use. Publish the draft and use the publication history to submit it for listing. Public marketplace listing requires platform review. See [App admin](./app-admin.md) for the platform review process.

### Ready to send?

A pack must pass five checks before you can send it for certification. While you build the pack, **Ready to send?** shows them:

- **Both languages filled in**: subflows, steps, forms and roles can be read in English and Persian.
- **No names of real people**: no step is assigned to one person, and no text holds a member's full name.
- **No secrets or addresses**: no text holds a password, a key, or a web, server or e-mail address.
- **Every step has a role**: each person step is assigned to a role that is in the pack.
- **Nothing that belongs to this workspace only**: no step points to a project, document, customer or workflow of yours, and every step can be drawn in the designer.

A failed check names the subflow and the step. Select **Fix** to open it in a new tab, publish the change, and come back: the checks run again.

Another workspace gets everything in the pack, so names of people, secrets, addresses, groups, roles outside the pack and anything that belongs to your workspace stop you from building it. The error names the step. A missing translation or a step without a role stops only certification: you can still list the pack as unlisted.

A draft keeps the result it had when you built it. If a check failed, fix the cause and build a new version.
