Pre-requisite software:
* Windows Management Framework 4.0 (PowerShell 4) is required since Version 1.0.2!
* .NET Framework 4.5 is required since Version 1.0.2.5!

Required permissions:
* You must have local Admin rights on the target systems.

Required minimum configuration:
* Enable and Configure WinRM (Command: winrm quickconfig). Check out: "Installation and Configuration for Windows Remote Management" for more information.
* Test if you can manually connect to the target computer with PowerShell remoting (open PowerShell and enter: Enter-PSSession computername)

Potential further configuration in some environments:
* (future note to enter info about maxtokensize and HTTP Parameters reg config - will come back to this - SCCMAdmin)