# GetHelpCmd OfficeScrubScenario

> Uninstall any version of Office from a device from the command line.
> Note: This scenario requires an elevated Command Prompt window.
> Part of `GetHelpCmd.exe`, formerly `SaRAcmd.exe` (Microsoft Support and Recovery Assistant).
> More information: <https://learn.microsoft.com/en-us/troubleshoot/microsoft-365/admin/miscellaneous/get-help-office-uninstall>.

- Uninstall the detected installed version of Office:

`GetHelpCmd.exe -S OfficeScrubScenario -AcceptEula`

- Uninstall Microsoft 365 only:

`GetHelpCmd.exe -S OfficeScrubScenario -AcceptEula -OfficeVersion M365`

- Uninstall a specific version of Office:

`GetHelpCmd.exe -S OfficeScrubScenario -AcceptEula -OfficeVersion {{2016}}`

- Uninstall all versions of Office:

`GetHelpCmd.exe -S OfficeScrubScenario -AcceptEula -OfficeVersion All`
