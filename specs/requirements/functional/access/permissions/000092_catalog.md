---
id: "000092"
title: The platform has a fixed set of permissions
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# The platform has a fixed set of permissions

The platform must have only the permissions in this table. A spec and the code must use only these keys. A global permission must apply to the whole platform. A tenant permission must apply only in its tenant (spec 000009).

| Key | Level | Gives the right to |
| --- | --- | --- |
| `tenant.create` | global | Create a tenant (spec 000007). |
| `tenant.delete` | global | Delete a tenant. |
| `roles.manage` | global | Make, edit and delete the global roles, the templates of tenant roles and each group mapping (spec 000014, 000016). |
| `roles.manage` | tenant | Make, edit and delete the tenant roles of the tenant (spec 000014). |
| `audit.read` | global, tenant | Read the audit of the platform or of the tenant (spec 000078). |
| `audit.verify` | global, tenant | Check the chain of the audit of the platform or of the tenant (spec 000078). |
| `audit.revert` | global, tenant | Revert a change from the audit of the platform or of the tenant (spec 000078). |
| `members.manage` | tenant | Give a tenant role to a user and take it back, by hand (spec 000017). |
| `tenant.settings` | tenant | Set the languages, the retention periods and the consent texts, and export the record of processing activities (spec 000067, 000069, 000071). |
| `mail.account` | tenant | Store the mail accounts and set the send rate (spec 000040, 000048). |
| `subscribers.read` | tenant | Read the subscribers and their subscriptions. |
| `subscribers.write` | tenant | Set the tags of a subscriber and take them off (spec 000021). |
| `lists.write` | tenant | Make, edit and delete a list. |
| `templates.write` | tenant | Make, edit and delete a template. |
| `campaign.read` | tenant | Read the campaigns. |
| `campaign.write` | tenant | Write a campaign and its segment, and send a test mail (spec 000036). |
| `campaign.release` | tenant | Release, schedule and pause a campaign (spec 000033, 000037, 000038). |
| `inbox.read` | tenant | Read the tickets. |
| `inbox.write` | tenant | Set a tag on the subscriber of a ticket (spec 000055). |
| `inbox.rules` | tenant | Make a tag rule (spec 000054). |

Reason: Many specs used permission keys that no spec defined. Without one list, two specs can use two keys for the same right.

Test: A test: the permission registry of the backend has exactly the keys and levels of this table.
