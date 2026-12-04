# Split chat review evidence for PR #12867

The three Chrome runs used the dashboard at 1280 × 840 and a local fixture gateway. The screenshots show synthetic transcripts for apricot, birch, and cedar. The logs record the selected tab, displayed transcripts, and pane positions from left to right.

| Revision | Evidence |
| --- | --- |
| `6c14d61ca89cfe1154a7246e1a2ec23c0585041b` (upstream master) | [Browser log](master.log) |
| `d1e02fd30dc5c78524d54153e310ffd813dccb3b` (previous PR head) | [Browser log](previous-pr.log) and screenshots with `before-` names |
| `885771f01c350deaf0f3c7e17fc719ab3932e0c8` (updated PR head) | [Browser log](candidate.log) and screenshots with `after-` names |

| Action | Previous PR head | Updated PR head |
| --- | --- | --- |
| Return to Split with cedar selected | [Before](before-toggle.png) | [After](after-toggle.png) |
| Select cedar from the left | [Before](before-replace-left.png) | [After](after-replace-left.png) |
| Select cedar from the right | [Before](before-replace-right.png) | [After](after-replace-right.png) |

[Workspace storage results](storage-writes.log) count writes to the workspace key while selecting cedar from the right and selecting it again.
