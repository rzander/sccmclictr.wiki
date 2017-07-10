# Pre-requisite software
* Windows Management Framework 4.0 (PowerShell 4) on the Host and on the target System.
* .NET Framework 4.5

# Required permissions:
* You must have local Admin rights on the target systems.

# Required minimum configuration:
* Enable and Configure WinRM (Command: winrm quickconfig). Check out: "Installation and Configuration for Windows Remote Management" for more information.
* Test if you can manually connect to the target computer with PowerShell remoting (open PowerShell and enter: Enter-PSSession computername)

## WinRM Troubleshooting
* [Authentication for Remote Connections (WinRM)](http://msdn.microsoft.com/en-us/library/windows/desktop/aa384295(v=vs.85).aspx)
* [Unable to Connect WinRM because authentication packets are over 16k](https://sccmclictr.codeplex.com/workitem/1124)
* [Use Configuration Manager 2012 Compliance Settings to Enable WinRM](http://mnscug.org/blogs/sherry-kissinger/307-compliance-setting-to-enable-winrm-updated)

Potential further configuration in some environments:
* (future note to enter info about maxtokensize and HTTP Parameters reg config - will come back to this - SCCMAdmin)