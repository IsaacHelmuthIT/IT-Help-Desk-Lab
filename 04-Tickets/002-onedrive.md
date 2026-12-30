# Ticket 002 | OneDrive stopped syncing a Word document

**Personal help desk lab, December 29, 2026.** I practiced handling a support request in Jira Service Management. The customer, storage readings, and Microsoft 365 administrator actions were simulated. I wrote the ticket notes and customer reply in Jira. ChatGPT helped prepare this case study.

## Customer impact

An accounting employee needed the latest Word document on an authorized laptop that evening. A local copy protected the work on the office computer, but the employee still needed access from home.

## Investigation and decisions

| Evidence from the simulation | Decision |
| --- | --- |
| The computer had 306 gibibytes (GiB) free. OneDrive had used its full 1 terabyte (TB) allowance. | Treat local storage and cloud storage separately. Save and verify a temporary local copy before further troubleshooting. |
| The employee asked to delete files older than two years. The exercise required keeping financial records for seven years. | Leave the records intact. Ask the Microsoft 365 administrator to review the storage allowance and include the evening deadline in the handoff. |
| The administrator increased the allowance to 2 TB. The website still showed an older version. | Compare the latest local edits with the web copy and check the sync client before overwriting anything. |
| OneDrive showed that syncing was paused. | Resume syncing, then verify the actual document contents. |

## How I checked the outcome

OneDrive reported "Up to date." The employee confirmed that the latest edits appeared online and that the document opened on the authorized laptop. After the employee removed the temporary copy under the lab policy, the cloud copy remained accessible.

## Jira configuration issue observed during practice

The resolution field offered no choices. The Jira administration page showed an empty list. With my permission, ChatGPT added the **Fixed** option and verified that the ticket could use it. I then recorded the resolution in Jira.

## What I would repeat

Before removing a temporary copy, ask the user to identify a recent edit and check for it on the device they plan to use. A matching filename alone cannot establish that the latest work reached the cloud.
