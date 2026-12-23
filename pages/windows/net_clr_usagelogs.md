---
title: Windows - .NET CLR UsageLogs
summary: 'Following the execution (or in-memory injection) of a .NET assembly, the Common Language Runtime (CLR) creates a Usage Log file whose name is based on the name of the executed assembly.\n\nInformation of interest: the filename of the log file matches the name of the assembly/binary executed.\nThe file creation timestamp corresponds to the first time the associated assembly was executed. Depending on the system, the file is either not rewritten upon subsequent executions, or rewritten upon each execution (the file last modification timestamp then corresponding to the last execution).'
keywords: .NET, CLR, Common Language Runtime, UsageLogs, Usage Log, assembly, ConvertUsageLogsTo-CSV
tags:
  - windows_program_execution
location: '<SYSTEMDRIVE>\Users\<USERNAME>\AppData\Local\Microsoft\CLR_v<VERSION>\<BINARY_NAME>.exe.log\n<SYSTEMDRIVE>\Users\<USERNAME>\AppData\Local\Microsoft\CLR_v<VERSION>\UsageLogs\<BINARY_NAME>.exe.log\n\n<SYSTEMROOT>\<System32 | SysWOW64>\config\systemprofile\AppData\Local\Microsoft\CLR_v<VERSION>\<BINARY_NAME>.exe.log\n<SYSTEMROOT>\<System32 | SysWOW64>\config\systemprofile\AppData\Local\Microsoft\CLR_v<VERSION>\UsageLogs\<BINARY_NAME>.exe.log'
last_updated: 2024-01-06
sidebar: sidebar
permalink: windows_net_clr_usagelogs.html
folder: windows
---

### Overview

**Following the execution (or in-memory injection) of a `.NET` assembly**, the
`Common Language Runtime (CLR)` creates **a `Usage Log` file whose name is
based on the name of the executed assembly**.

The `Usage Log` files are stored in `CLR_v<VERSION>` folders, with a `_32`
suffix for 32-bit processes (for example, `CLR_v4.0` and `CLR_v4.0_32`). For
processes running under the `systemprofile`, the 64-bit and 32-bit `Usage Log`
files are respectively stored under `System32` and `SysWOW64`.

The file is written just before the assembly's process terminates, and will
thus not be written if the process does not exit gracefully. Depending on the
system, the file is either only written if a `Usage Log` file does not already
exist for the assembly in the target folder (behavior observed on `Windows 11`
`21H2`/`.NET Framework` `4.8.1`), or truncated and rewritten upon
each termination of the process (behavior observed on
`Windows 8.1`/`.NET Framework` `4.8` and on
`Windows 10` `1507`/`.NET Framework` `4.6`).

### Information of interest

**The filename of the log file matches the name of the assembly/binary
executed.**

The **file creation timestamp corresponds to the first time the associated
assembly was executed** (with its process exiting gracefully). On the systems
where the file is not written again if it already exists, the file last
modification timestamp does not indicate the last execution time of the
assembly. On the systems where the file is rewritten upon each termination of
the process, the file last modification timestamp corresponds to the last
(graceful) execution of the assembly.

The content of the file itself does not appear to hold forensic value.

### Tool(s)

The [`ConvertUsageLogsTo-CSV.ps1`](https://gist.github.com/Qazeer/6c655627962f034aa2b6e92594770ee2)
PowerShell script (associated `KAPE` module
`PowerShell_ConvertUsageLogsTo-CSV`) can be used to recursively process the
specified directory to aggregate the `Usage Log` file names in a single CSV
output (grouping filenames by user).

### References

  - [BOHOPS - INVESTIGATING .NET CLR USAGE LOG TAMPERING TECHNIQUES FOR EDR EVASION](https://bohops.com/2021/03/16/investigating-net-clr-usage-log-tampering-techniques-for-edr-evasion/)

  - [BOHOPS - INVESTIGATING .NET CLR USAGE LOG TAMPERING TECHNIQUES FOR EDR EVASION (PART 2)](https://bohops.com/2022/08/22/investigating-net-clr-usage-log-tampering-techniques-for-edr-evasion-part-2/)

  - [MENASEC - Interesting DFIR traces of .NET CLR Usage Logs](https://web.archive.org/web/20210923050818/https://blog.menasec.net/2019/07/interesting-difr-traces-of-net-clr.html)
