# Project 003 | Windows performance investigation

**December 30, 2026 | Windows 11 Pro | Blackview MP80**

I used a simulated report of a slow computer to practice collecting real performance data on my mini PC. The measurements below came from separate observations. I did not reproduce the reported slowdown.

## What I checked

I opened System Information with `msinfo32` and checked System Summary and Components > Problem Devices. Windows reported an Intel N95 processor with four cores, 16 GB of installed memory and no entries under Problem Devices.

I then used Task Manager to review running processes, performance graphs and startup applications.

| Check | Observation | Interpretation |
| --- | --- | --- |
| Central processing unit (CPU) | 8% usage at capture. The 60-second graph showed no sustained peak. | The processor had spare capacity during this sample. |
| Random access memory (RAM) | 9.1 of 15.8 GB in use (58%), 6.7 GB available. | The observed workload left memory available. |
| Solid-state drive (SSD) | 1% active time and 1.9 milliseconds average response time at capture. | Disk activity was low. This reading cannot establish drive health or maximum speed. |
| Startup apps | 7 enabled and 11 disabled. All enabled entries showed "Not measured." | Windows provided no impact ratings for ranking the enabled apps. |

## Recommendation

I found no evidence in these samples to justify buying hardware or disabling startup apps. For an intermittent slowdown, I would first identify the affected task and capture the busiest processes while the delay is happening. I would then compare those readings with this baseline before making a change.

[Return to portfolio](../README.md)
