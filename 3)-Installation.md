# Installation Parameters
The installer executable contains the x86 and the x64 WindowsInstaller package. All Parameters on the executable will be passed to the MSI.  

The following MSI Properties exists:
* **CONSOLEEXTENSION** (Default Value: TRUE= ; Regsiter the ConfigMgr Console Extension
* **LICENSEE** (Default Value: "Trial") ; Name of the Donator
* **LICENSEKEY** (Default Value: "") ; Donators Key

Example for a silent installation: `"Client Center for Configuration Manager_v1.0.3.7.exe" /q`

# Customization

## Plugins
Plugins are extensions stored in an external File (.dll). You can remove a such a plugin by removing the file.  
The following list shows all Default-Plugins and their requirements:

| File       | Comment           | Internet|CM Console|Donator|
| ------------- |:-------------| :--:|:--:|:--:|
| Plugin_AMTTools.dll | Intel vPro KVMViewer | (X) | - | - |
| Plugin_AppV46.dll | Show installed App-V 4.6 packages | - | - | X |
| Plugin_CMRemote.dll | ConfigMgr Remote Tools | - | X | X |
| Plugin_CMResourceExplorer.dll | ConfigMgr Resource Explorer | - | X | X |
| Plugin_CompMgmt.dll | start ComputerManager| - | - | X |
| Plugin_EnablePSRemoting.dll | enable PSRemoting over WMI| - | - | - |
| Plugin_Explorer.dll | Access some predefined Shares| - | - | X |
| Plugin_FEP.dll | Defender Actions ( Enable/Disable and Quick/Full Scan)| - | - | X |
| Plugin_MSInfo32.dll | start MSInfo32| - | - | X |
| Plugin_MSRA.dll | Remote Assistance| - | - | X |
| Plugin_PSScripts.dll | Run custom PowerShell script from the PSScripts Directory| - | - | - |
| Plugin_RDP.dll | start MSTSC| - | - | X |
| Plugin_Regedit.dll | start Regedit| - | - | X |
| Plugin_RuckZuck.dll | install Software from the RuckZuck.tool repository| X | - | - |
| Plugin_SelfUpdate.dll | Check for ClientCenter updates| X | - | - |
| Plugin_StatusMessageViewer.dll | ConfigMgr StatusMessage Viewer | - | X | X |

Example:
If you do not want that ClientCenter checks for updates over the internet, delete the File "Plugin_SelfUpdate.dll"

## SCCMCliCtrWPF.exe.config
The SCCMCliCtrWPF.exe.config (located in C:\Program Files\Client Center for Configuration Manager\ ) contains configuration Options in an XML format.
### AdhocInv
### AgentInstallPS
### ServicesHighlited
### RegisterDLLs
### WinRMPort
### AgentInstallSiteCode
### AgentInstallMP

