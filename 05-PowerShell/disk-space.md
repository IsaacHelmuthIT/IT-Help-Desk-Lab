# Read free space without changing the drive

Open Start, type **PowerShell** and open it normally. No administrator access is needed. Run each block in the same window.

## 1. Look at the raw fields

```powershell
Get-PSDrive -Name C | Select-Object Name, Used, Free
```

Get-PSDrive asks PowerShell for the C drive. The vertical bar passes the result to Select-Object, which displays only the named fields. Used and Free are in bytes. A blank field means there was no reading.

## 2. Check for missing data before rounding

```powershell
$free = (Get-PSDrive -Name C).Free
if ($null -eq $free) {
    'Free space reading unavailable'
} else {
    [math]::Round($free / 1GB, 1)
}
```

A variable stores a value. Here `$free` holds the reading. The test checks whether it is missing before doing arithmetic. A genuine zero is different from a missing reading.

## 3. Compare a second method

```powershell
$disk = [System.IO.DriveInfo]::new('C')
[math]::Round($disk.AvailableFreeSpace / 1GB, 1)
[math]::Round($disk.TotalSize / 1GB, 1)
```

DriveInfo reads the volume. The first number is available space, the second is total capacity. PowerShell's 1GB constant represents 1,073,741,824 bytes, one gibibyte (GiB). Round keeps one decimal place. Windows often labels the comparable numbers GB.

If a command produces an error, record the error without personal details and stop. Do not assume the disk is full. Return to [Ticket 001](../04-Tickets/001-disk-space.md).
