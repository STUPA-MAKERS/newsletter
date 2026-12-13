---
id: "000092"
title: The platform has a fixed set of permissions
kind: functional
status: draft
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# The platform has a fixed set of permissions

The platform must have only the permissions in this table. A spec and the code must use only these keys. A global permission must apply to the whole platform. A tenant permission must apply only in its tenant (spec 000009).

| Key | Level | Gives the right to |
| --- | --- | --- |
| `tenant.create` | global | Create a tenant (spec 000007). |
| `tenant.delete` | global | Delete a tenant and undo the delete (spec 000159, 000161). |
| `roles.manage` | global | Make, edit and delete the global roles, the templates of tenant roles and each group mapping (spec 000014, 000016). |
| `roles.manage` | tenant | Make, edit and delete the tenant roles of the tenant (spec 000014). |
| `audit.read` | global, tenant | Read the audit of the platform or of the tenant (spec 000078). |
| `audit.verify` | global, tenant | Check the chain of the audit of the platform or of the tenant (spec 000078). |
| `audit.revert` | global, tenant | Revert a change from the audit of the platform or of the tenant (spec 000078). |
| `members.manage` | tenant | Give a tenant role to a user and take it back, by hand (spec 000017). |
| `tenant.settings` | tenant | Set the imprint (spec 000156). Set the languages, the retention periods and the consent texts (spec 000071, 000067, 000070). Set the number of images of a submission and the permissions of agent tokens (spec 000116, 000076). Export the record of processing activities (spec 000069). Make, edit and delete the subscriber fields (spec 000138). |
| `mail.account` | tenant | Store the mail accounts and set the send rate (spec 000040, 000048). Set the default sender name (spec 000157). |
| `pretix.connect` | tenant | Store the pretix connection of the tenant (spec 000151). |
| `subscribers.read` | tenant | Read the subscribers and their subscriptions. |
| `subscribers.write` | tenant | Set the tags of a subscriber and take them off (spec 000021). Change the name, the language and the field values of a subscriber (spec 000142). End a subscription (spec 000165). Release an address that soft bounces blocked (spec 000173). |
| `subscribers.delete` | tenant | Delete all data of a subscriber (spec 000166). |
| `subscribers.export` | tenant | Export the subscribers of a list as a CSV file (spec 000167). |
| `subscribers.import` | tenant | Import subscribers from pretix and from a CSV file (spec 000125). Switch on the import of a pretix event (spec 000153). Add a subscriber by hand (spec 000164). |
| `lists.write` | tenant | Make, edit and delete a list (spec 000146). Make a list public or non-public (spec 000148). Switch the archive of a list on and off (spec 000108). Choose the fields of its signup form (spec 000139). Write its welcome mail (spec 000150). Set its sender name (spec 000157). Enter its thank-you page (spec 000225). |
| `templates.write` | tenant | Make, edit and delete a template. |
| `campaign.read` | tenant | Read the campaigns and their statistics (spec 000112). |
| `campaign.write` | tenant | Write a campaign and its segment, send a test mail, and set up the feeds and the automatic newsletter (spec 000036, 000105, 000106). |
| `automations.write` | tenant | Make, edit, activate and stop an automation (spec 000104). |
| `campaign.release` | tenant | Release, schedule, pause and continue a campaign (spec 000033, 000037, 000038, 000162). |
| `inbox.read` | tenant | Read the tickets. |
| `inbox.write` | tenant | Set a tag on the subscriber of a ticket (spec 000055). Set the status, the assigned user and the notes of a ticket (spec 000099, 000100, 000101). |
| `inbox.reply` | tenant | Answer a ticket and insert a canned response (spec 000097, 000098). |
| `inbox.rules` | tenant | Make a tag rule, and make, edit and delete a canned response (spec 000054, 000098). |
| `submissions.review` | tenant | Read, accept and reject a submission (spec 000120). |

Reason: Many specs used permission keys that no spec defined. Without one list, two specs can use two keys for the same right.

Test: A test: the permission registry of the backend has exactly the keys and levels of this table.
