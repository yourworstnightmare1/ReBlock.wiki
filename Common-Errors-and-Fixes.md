> [!IMPORTANT]
> This page is still a work in progress!

# ReBlock
| Error Name | Occurs on | Description | Fix |
| - | - | - | - |
| OUT_OF_MEMORY_01 | Random/undefined | ReBlock cannot continue running: Out of system memory. Please close background processes and other apps. Fix may be available at https://github.com/yourworstnightmare1/ReBlock/wiki/Common_Errors_and_Fixes/ or our website at https://sites.google.com/view/reblock | Occurs when there is less than 128 MB of memory (RAM) left. Close background applications or processes that may be taking up memory. |
| OUT_OF_MEMORY_02 | Startup | ReBlock cannot continue running: System doesn't have the minimum required memory (128 MB) to continue running. | Use a device with enough memory (RAM) to run ReBlock. |
| FILE_NOT_FOUND | Random/undefined | ReBlock failed to open `$filename` [`$filedir`] : File doesn't exist or is corrupt. Consider reinstalling ReBlock. Fix may be available at https://github.com/yourworstnightmare1/ReBlock/wiki/Common_Errors_and_Fixes/ or our website at https://sites.google.com/view/reblock | You may have to reinstall ReBlock. |
| UPDATE_SERVER_FAILED_01 | Startup | Failed to start auto-updater: The server at `$serverurl` couldn't be reached. The server may be down. Press OK to continue to ReBlock. Fix may be available at https://github.com/yourworstnightmare1/ReBlock/wiki/Common_Errors_and_Fixes/ or our website at https://sites.google.com/view/reblock | If you have set a custom server, check if there is typos or if the server is down. If the server is the official server (https://yourworstnightmare1.github.io), the server may be down. This error won't close the app but will appear every time the server can't be reached. |