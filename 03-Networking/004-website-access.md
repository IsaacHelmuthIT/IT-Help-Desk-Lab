# Project 004 | Investigating a website access report

**December 30, 2026 | Windows 11 Pro | Jira IHDL-3**

I tested a simulated report that a website would not load. I ran the checks on my own computer over Wi-Fi and could not reproduce the issue.

## Evidence

| Local time | Check | Observation |
| --- | --- | --- |
| 5:12 PM | Opened example.com and microsoft.com in Chrome | Both pages displayed without a browser error. |
| 5:16 to 5:17 PM | Ran `ipconfig /all` in PowerShell | The Wi-Fi adapter had an Internet Protocol version 4 (IPv4) address, a default gateway and an active Dynamic Host Configuration Protocol (DHCP) lease. |
| 5:21 PM | Used `ping` to check the Wi-Fi default gateway | All four replies arrived in 5 to 8 milliseconds. Windows reported a 6 millisecond average and 0% packet loss. |
| 5:23 PM | Ran `nslookup example.com` | The Domain Name System (DNS) resolver returned two IPv4 addresses and two IPv6 addresses. |

## How I interpreted the results

I focused on the Wi-Fi adapter because the wired connections were disconnected and the virtual adapters had no default gateway. The ping confirmed local reachability during the sample. The DNS lookup confirmed that the name resolved. Opening the pages separately checked whether the browser could display them.

## Decision

I left the network settings unchanged. These short checks cannot rule out an intermittent issue. If the problem returns, I would capture the exact error and time, then try the same page on a second device using the same Wi-Fi connection.

[Return to portfolio](../README.md)
