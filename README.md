# IT Help Desk Lab

Hands-on IT help desk training covering hardware diagnostics, Windows administration, network troubleshooting, PowerShell, ticket management and technical documentation.

This is a personal information technology (IT) practice lab. Exercises are listed separately from verified results. Setup and starter materials were prepared with ChatGPT.

## Start here

1. Open [Ticket 001](04-Tickets/001-disk-space.md). Read the report before running commands.
2. Check the drive in File Explorer, then use the [PowerShell guide](05-PowerShell/disk-space.md).
3. Record the readings and explain the outcome in everyday language. Use the [progress tracker](Progress.md) to record what you actually verified.

## Lab directory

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
