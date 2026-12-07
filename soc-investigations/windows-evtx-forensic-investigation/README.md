# Windows Event Log (EVTX) Forensic Investigation

> **[Open Full Original Report (PDF)](./Windows_EVTX_Forensic_Investigation_Report.pdf)** *(Arabic — original screenshots, timelines, XML evidence, and Sigma rules preserved)*

## Overview & Scenario
Forensic and security investigation of nine Windows `.evtx` log extracts (`626,688` bytes, `123` events) spanning six hosts (`IEWIN7`, `2016dc.hqcorp.local`, `DC1.insecurebank.local`, `01566s-win16-ir.threebeesco.com`, `LAPTOP-JU4M3I0E`, and `rootdc1.offsec.lan`) across Sysmon, Windows Security, System, and WinRM channels.

## Investigation Objectives
- Verify log integrity and normalize non-contiguous EVTX excerpts into an accurate timeline (`UTC+03:00`).
- Correlate process, service, network, and Active Directory events manually beyond automated detection output.
- Extract command-line and payload artifacts, map behaviors to MITRE ATT&CK, and draft targeted Sigma rules.

## Tools Used
- `EvtxECmd`, `Timeline Explorer`, `LogViewPlus`, `PowerShell` (`Get-WinEvent`)
- `Hayabusa`, `Chainsaw` (with Sigma rules), hash verification (`MD5` / `SHA-256`)

## Brief Methodology
1. Verified MD5/SHA-256 hashes of extracted EVTX files and worked exclusively on verified copies.
2. Converted logs with `EvtxECmd` (`0` dropped events) and triaged `256` `Hayabusa` / `120` `Chainsaw` hits against raw XML `EventData`.
3. Correlated `Sysmon` `ProcessGuid` chains and `Record ID` sequences across each independent host scenario.

## Key Findings
- **PowerShell-to-Notepad Injection (`IEWIN7`):** `powershell.exe` accessed `notepad.exe` (`0x1F1FFF`, `EID 10`), spawned `82` `CreateRemoteThread` events (`EID 8`), and loaded `System.Management.Automation.ni.dll` (`EID 7`).
- **Privileged Execution & LOLBins (`IEWIN7`):** Installed `WinPwnage` service under `LocalSystem` (`EID 7045`), invoked `WinPwnage` + `rundll32.exe` (`RouteTheCall`), and observed `mshta.exe -Embedding` with an internal TCP connection.
- **WinRM, MS-BKRP & MSBuild:** Decoded UTF-16LE `WinRM` `EventPayload` (`WSMan` cmd shell on `DC1`), flagged `IPC$\protected_storage` SMB access (`EID 5145`), and traced `devenv.exe -> MSBuild -> cmd -> PowerShell`.
- **Active Directory Account Changes:** Detected a 4-second `Use DES Key Only` UAC toggle (`EID 4738`, `0x210 -> 0x8210 -> 0x210`) and a successful `DSRM` password change (`EID 4794`, `0x0`).
