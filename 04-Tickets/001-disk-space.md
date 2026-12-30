# Ticket 001 | Checking a zero free space report on Windows

**Hands-on home lab | December 29, 2026 | Windows PowerShell 5.1**

I checked the C: drive on my Windows mini PC after an earlier diagnostic calculation reported zero free space. No storage failure had been reported. I wanted to verify the reading before recommending any cleanup.

## Checks I performed

1. In File Explorer, I opened This PC and checked the Windows (C:) drive.
2. I ran the following read-only command to see the values in bytes before doing any calculations.

```powershell
Get-PSDrive -Name C | Select-Object Name, Used, Free
```

| Local time | Source | Free space | Total capacity |
| --- | --- | --- | --- |
| 10:06 PM | File Explorer | 305 GB | 475 GB |
| 10:29 PM | PowerShell | 328,291,876,864 bytes | 510,938,927,104 bytes |

PowerShell reported 182,647,050,240 bytes used. The total above is the sum of the used and free values. The readings above were transcribed from my screenshots.

## Comparing the results

Dividing the byte counts by 1,073,741,824 gives 305.75 gibibytes (GiB) free out of 475.85 GiB. File Explorer labels its whole-number display GB. Both checks showed about 64% free. A later live check returned 305.72 GiB.

The initial report included a separate reading of about 302 GiB free out of 476 GiB. The later checks were taken at different times. Available space can change as files are written or removed. The measurements do not establish what changed between checks.

## Why a blank reading can appear as zero

ChatGPT ran a separate PowerShell test with a deliberately missing value. The test used no drive data.

```powershell
$sample = $null
[math]::Round($sample / 1GB, 2)
if ($null -eq $sample) { "Reading unavailable" }
```

| Test using the same missing input | Observed output |
| --- | --- |
| Calculate first | `0` |
| Check for a missing value | `Reading unavailable` |

The calculation can turn missing data into a misleading zero. To prevent this, check for a missing value before doing arithmetic. A measured zero should still be reported as zero.

## Decision

The drive had ample free space. I found no reason to delete files or change settings. The test explains how the reported blank could produce zero. The blank reading did not recur during the live checks. Its cause remains unknown.

## Summary for the user

I checked your C: drive in Windows and PowerShell. Both show about 305 GB available. No cleanup is needed based on these readings.

[PowerShell reference](../05-PowerShell/disk-space.md) | [Progress tracker](../Progress.md)
