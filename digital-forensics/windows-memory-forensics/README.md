# Windows Memory Forensics Investigation (`MemoryDump_Lab2.raw`)

> **[Open Full Original Report (PDF)](./Memory_Forensics_Writeup.pdf)** *(Arabic — original screenshots, Volatility 3 outputs, and step-by-step artifacts preserved)*

## Overview & Scenario
Volatile memory forensics investigation of a `1,073,676,288`-byte Windows 7 SP1 (`64-bit`, Build `7601`) RAM capture (`MemoryDump_Lab2.raw`, host `SMARTNET-PC`, SHA-256 `33d76b29683b38875d7a49bf91c23c58a72d0e1772e89f1b5ce19c25eccb9809`) to reconstruct user activity and recover staged artifacts across three investigation stages.

## Investigation Objectives
- Profile the memory image and enumerate running processes, command lines, network sockets, and environment variables.
- Locate and extract cached files (`DataSectionObject`) and credential stores directly from physical memory.
- Reconstruct browser navigation history to trace externally downloaded archives.

## Tools Used
- `Volatility 3` (`windows.info`, `windows.pstree`, `windows.cmdline`, `windows.envars`, `windows.filescan`, `windows.dumpfiles`, `windows.netstat`)
- `Artifact Engine`, `sqlite3`, `base64`, `unzip`, `grep`

## Brief Methodology
1. Ran `Artifact Engine` for structured memory triage alongside `Volatility 3` direct plugin inspection.
2. Pivoted from process command lines (`KeePass.exe` PID `3008`, `notepad.exe` PID `3260`) and `windows.envars` (`NEW_TMP`) to physical memory offsets.
3. Extracted cached database, image, and Chrome SQLite `History` files using `windows.filescan` and `windows.dumpfiles`.

## Key Findings
- **Environment Variable Artifact:** `windows.envars` revealed `NEW_TMP` containing a Base64-encoded string appended to a Windows path.
- **KeePass & Embedded Password Recovery:** Extracted `Hidden.kdbx` (`0x3fb112a0`) and `Password.png` (`0x3fce1c70`) from physical memory, recovering the passphrase to unlock the KeePass database.
- **Chrome SQLite History Reconstruction:** Extracted Chrome `History` (`0x3fcfb1d0`), queried `urls` via `sqlite3`, traced the `MemLabs_Lab2_Stage3` download (`Important.zip`), and decrypted the archive using the SHA-1 digest specified in the archive comment.
