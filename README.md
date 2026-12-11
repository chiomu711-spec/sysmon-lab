# sysmon-lab
Windows endpoint monitoring and security event investigation using Sysmon and PowerShell.
# Windows Endpoint Investigation Using Sysmon

## Overview
A hands-on cybersecurity project focused on Windows endpoint monitoring and security event investigation using Microsoft Sysmon.

## Tools Used
- Windows OS
- Microsoft Sysmon
- Windows Event Viewer
- PowerShell

## Objectives
- Monitor Windows endpoint activity.
- Investigate process creation and execution.
- Analyse file creation and network connections.
- Investigate encoded PowerShell commands.
- Understand how endpoint telemetry supports threat detection.

## Investigation Activities

| Event ID | Event Type | Investigation |
|---|---|---|
| 1 | Process Creation | Investigated process execution events, including Notepad. |
| 3 | Network Connection | Examined network connection activity. |
| 11 | File Creation | Investigated file creation events. |

Additional investigation involved generating, locating, decoding, and analysing encoded PowerShell commands.

## Skills Demonstrated
- Windows endpoint monitoring
- Sysmon event analysis
- Windows Event Viewer
- PowerShell investigation
- Process and network activity analysis
- Host-based threat detection
- Basic incident investigation

## Environment
The investigation was conducted on a Windows host operating system using Sysmon.

## Conclusion
This project provided practical experience in collecting and analysing Windows endpoint telemetry and understanding how security analysts use host-based events to investigate potentially suspicious activity.
