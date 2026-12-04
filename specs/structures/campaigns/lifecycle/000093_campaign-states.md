---
id: "000093"
title: The states of a campaign
kind: structure
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
diagram: state
implementation: null
scope:
  - backend
---

# The states of a campaign

A campaign must have exactly one state of this diagram. A campaign must change its state only through a transition of this diagram.

## Diagram

```mermaid
stateDiagram-v2
  [*] --> draft : create
  draft --> released : release
  released --> draft : change
  released --> scheduled : set send time
  scheduled --> released : remove send time
  scheduled --> draft : change
  released --> sending : send now
  scheduled --> sending : send time reached
  sending --> paused : pause
  sending --> paused : lock
  sending --> paused : account error
  scheduled --> paused : lock
  paused --> sending : continue
  paused --> draft : cancel
  sending --> sent : last mail sent
  sent --> [*]
```

## Elements

| Element | Path | Meaning |
| --- | --- | --- |
| `draft` | - | A user with `campaign.write` can change the campaign. It has no release. |
| `released` | - | A second user released the campaign (spec 000033). It has no send time. |
| `scheduled` | - | The campaign has a release and a send time (spec 000037). |
| `sending` | - | The send queue sends the campaign (spec 000039). |
| `paused` | - | A user, the lock of the tenant or an error of the mail account stopped the send for a time (spec 000038, 000162, 000174). |
| `sent` | - | Each subscriber of the lists got the campaign (spec 000039). |
| `change` | - | A change of the rendered mail, the lists or the segment removes the release (spec 000035). |
| `lock` | - | The lock of the tenant pauses the campaign (spec 000162). |
| `account error` | - | The mail account of the tenant failed for 15 minutes (spec 000174). |
| `cancel` | - | The campaign goes back to draft. After a new release, it goes only to the subscribers who did not get it (spec 000039). |

Reason: The specs of the release and the send name states, but no spec showed all states and transitions together.

Test: A test of each transition, and a test that the API rejects each transition that is not in the diagram.
