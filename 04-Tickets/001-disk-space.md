# Ticket 001 | Does C: have free space?

**Status:** Open. Waiting for learner verification.  
**Environment:** Personal Windows mini PC.  
**Impact:** No storage failure reported. A diagnostic result needs checking.

## Report

An earlier assistant-run PowerShell calculation displayed zero free space. The raw Free and Used fields were blank in that session. A separate DriveInfo check reported about 302 gibibytes (GiB) available out of 476 GiB. These are earlier observations. Current values can change.

## First action

Press Windows + E. Choose **This PC** and locate **(C:)**. Write down the free and total space before opening PowerShell.

## Verification

Use the [PowerShell guide](../05-PowerShell/disk-space.md). Record your own readings below.

| Source | Time | Free | Total | Notes |
| --- | --- | --- | --- | --- |
| File Explorer | Pending | Pending | Pending | |
| PowerShell DriveInfo | Pending | Pending | Pending | |
| PowerShell Get-PSDrive | Pending | Pending | Optional | Record whether Free was blank |

## Decision

- If both current checks show similar positive values, report that the drive has free space. Small differences can occur as Windows writes files.
- If both show zero or nearly zero, record the actual amounts and flag low space. Do not delete files.
- If values are missing or disagree substantially, verify the drive letter and units. Keep the ticket open while investigating.

The earlier calculation treated missing data as zero. Why the field was missing is still unknown. Do not claim a repair if none was needed.

## Closeout

- Finding and supporting readings: Pending
- Action taken: Pending
- Plain-language update for the user: Pending
- Date and status: Open

Close only after documenting the evidence and explaining the result.
