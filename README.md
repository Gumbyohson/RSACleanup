# RSA and HP WXP Insights Cleanup

This repository contains two PowerShell utilities for RSA MachineKeys files and
HP WXP Insights / Touchpoint components, plus a legacy combined command file.
These operations can affect machine services and cryptographic keys; review
each script and its output before making changes.

## `Clear-MachineKeys.ps1`

Finds old files in an RSA MachineKeys directory (90 days by default), while
excluding keys found in certificate stores and other known exclusions. By
default, eligible files are moved to a `_saved` folder so they can be restored.
Use `-Delete` only when permanent deletion is intended.

```bat
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Clear-MachineKeys.ps1" -WhatIf
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\Clear-MachineKeys.ps1" -LimitFiles 100
```

The first command previews the operation; the second moves at most 100 eligible
files. For permanent deletion, the script provides a `-Delete` parameter; read
its help and verify the target path before using it. Run elevated.

## `HPLHAgent-Cleanup.ps1`

Reports HP WXP Insights / Touchpoint services, tasks, processes, and installed
applications by default. `-Remove` disables and removes those components.
It does not clean RSA key files; use the separate MachineKeys script for that.

```bat
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\HPLHAgent-Cleanup.ps1"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\HPLHAgent-Cleanup.ps1" -Remove
```

Run elevated or as SYSTEM. Review the report-only output before using
`-Remove`; the removal stops services and processes and uninstalls applications.

## Other file

`QuickCleanupHPLHAgent.txt` contains a legacy combined command that removes the
HP components and deletes eligible RSA key files. It is not a preview-only
alternative: inspect the full command and validate its behavior before use.
