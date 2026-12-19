---
title: Windows - Program Compatibility Assistant (PCA)
summary: 'The Program Compatibility Assistant (PCA), introduced in Windows Vista, is an application compatibility feature that aims to maintain support of existing desktop applications on new versions of the Windows operating system. Starting from Windows 11 22H2, the PCA stores information about program executions in text-based files.\n\nInformation of interest, only for programs executed as GUI programs: file full path and timestamp of execution. More information is available for executions resulting in a non-0x0 exit code.'
keywords: Program Compatibility Assistant, PCA, PcaAppLaunchDic, PcaGeneralDb0, PcaGeneralDb1
tags:
  - windows_program_execution
location: 'Files under <SYSTEMROOT>\appcompat\pca\:\nPcaAppLaunchDic.txt\nPcaGeneralDb0.txt\nPcaGeneralDb1.txt'
last_updated: 2024-01-01
sidebar: sidebar
permalink: windows_pca.html
folder: windows
---

### Overview

The `Program Compatibility Assistant (PCA)`, introduced in `Windows Vista`, is
an application compatibility feature that aims to maintain support of existing
desktop applications on new versions of the Windows operating system (like the
`Shimcache` and `Amcache` artefacts). `PCA` is linked to the `pcasvc` service.

Starting from `Windows 11` `22H2`, the `PCA` stores information about program
executions in text-based files.

`PCA` only holds information about executions of programs with a graphical
interface, installed or from a portable executable, or command line programs
executed as GUI programs (such as by double-clicking on the CLI executable
from `Windows Explorer`).

### Information of interest

The information stored by the `PCA` is split into 3 text-based files:
  - `PcaAppLaunchDic.txt`:

    - Most valuable file from a forensic standpoint and a reliable source of
      program execution.

    - One entry per line, containing the full path of the executable and the
      timestamp of execution in `UTC` (in a pipe-separated string).

    - Example: `%SystemRoot%\FOLDER\executable.exe|2023-05-25 01:20:30.123`.

  - `PcaGeneralDb0.txt` and `PcaGeneralDb1.txt`:

    - Fewer entries than in the `PcaAppLaunchDic.txt` file, with most entries
      seemingly related to non-zero (non-`0x0`) execution exit codes.

    - One entry per line, containing the following information in a
      pipe-delimited string:
      - Execution timestamp.
      - Execution status.
      - Full path of the executable.
      - Description of the executable and its vendor name.
      - File version.
      - `ProgramId` referenced in the `Amcache` registry hive
        (`InventoryApplicationFile` key).
      - Exit code of the execution.

### References

  - [AboutDFIR.com - Andrew Rathbun and Lucas Gonzalez - New Windows 11 Pro (22H2) Evidence of Execution Artifact!](https://aboutdfir.com/new-windows-11-pro-22h2-evidence-of-execution-artifact/)

  - [13Cubed - A New Program Execution Artifact - Windows 11 22H2 Update!](https://www.youtube.com/watch?v=rV8aErDj06A)

  - [Microsoft - Application Compatibility: Program Compatibility Assistant (PCA)](https://learn.microsoft.com/en-us/previous-versions/bb756937(v=msdn.10))
