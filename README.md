# IT Help Desk Lab

I earned CompTIA A+ in 2025. This portfolio shows how I check a reported problem, protect user files and document the outcome.

## Support cases

| Case | What I did | Outcome |
| --- | --- | --- |
| [Windows disk space](04-Tickets/001-disk-space.md) | Checked my own computer with File Explorer and PowerShell after a report of zero free space. | Both readings showed about 64% free. Closed IHDL-1 without deleting files. |
| [OneDrive support simulation](04-Tickets/002-onedrive.md) | Documented a workaround, escalation and customer follow-up in Jira Service Management. | Closed the practice ticket after simulated confirmation of remote access. |
| [Windows performance investigation](01-Hardware/003-windows-performance.md) | Reviewed hardware, device errors, processor load, memory, disk activity and startup apps on my mini PC. | Collected a baseline for a simulated slowdown. The readings did not justify an upgrade. |
| [Website access investigation](03-Networking/004-website-access.md) | Checked browser access, Wi-Fi configuration, gateway connectivity and DNS on Windows. | Both pages loaded. I could not reproduce the simulated fault. |

I performed the Windows checks and worked through the Jira ticket myself. The OneDrive customer and administrator actions were simulated. ChatGPT assisted with lab setup and documentation.

## Training materials

The folders below include practice exercises. See the [progress tracker](Progress.md) for completed checks.

| Folder | What to practice |
| --- | --- |
| [Hardware](01-Hardware/) | Identify installed memory and storage |
| [Windows](02-Windows/) | Compare storage readings in Windows |
| [Networking](03-Networking/) | Narrow down a website access problem |
| [Tickets](04-Tickets/) | Record the problem, actions and outcome |
| [PowerShell](05-PowerShell/) | Check disk space without changing files |
| [Documentation](06-Documentation/) | Write repeatable troubleshooting notes |
| [Screenshots](07-Screenshots/) | Prepare evidence without exposing personal data |

## How to read this project

A README introduces a folder. Files ending in `.md` use Markdown, a plain-text format for headings, lists and links. A commit records a set of changes. The main branch holds the current version.

[Skills checklist](06-Documentation/skills.md) | [New ticket template](04-Tickets/template.md) | [Troubleshooting template](06-Documentation/troubleshooting.md)

Keep raw screenshots, credentials and personal documents out of Git history. Review all files and history before publishing.
