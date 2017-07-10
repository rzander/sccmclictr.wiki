# Installation Parameters
The installer executable contains the x86 and the x64 WindowsInstaller package. All Parameters on the executable will be passed to the MSI. The following MSI Properties exists:
* **CONSOLEEXTENSION** (Default Value: TRUE= ; Regsiter the ConfigMgr Console Extension
* **LICENSEE** (Default Value: "Trial") ; Name of the Donator
* **LICENSEKEY** (Default Value: "") ; Donators Key

Example for a Silent installation: `"Client Center for Configuration Manager_v1.0.3.7.exe" /q`

# Customization

## Plugins
Plugins are extensions stored in an external File (.dll). You can remove a such a plugin by removing the file.
* Plugin_AMTTools.dll ; Intel vPro KVMViewer ; This plugin will download additional Files from the Internet.
* Plugin_AppV46.dll ; Show installed App-V 4.6 packages
* Plugin_CMRemote.dll ; ConfigMgr Remote Tools ; ConfigMgr Console is reqired
* Plugin_CMResourceExplorer.dll ; ConfigMgr Resource Explorer ; ConfigMgr Console is reqired
* Plugin_CompMgmt.dll ; start ComputerManager
* Plugin_EnablePSRemoting.dll ; enable PSRemoting over WMI
* Plugin_Explorer.dll ; Access some predefined Shares
* Plugin_FEP.dll ; Defender Actions ( Enable/Disable and Quick/Full Scan)
* Plugin_MSInfo32.dll ; start MSInfo32
* Plugin_MSRA.dll ; Remote Assistance
* Plugin_PSScripts.dll ; Run custom PowerShell script from the PSScripts directory
* Plugin_RDP.dll ; start MSTSC
* Plugin_Regedit.dll ; start Regedit
* Plugin_RuckZuck.dll ; install Software from the RuckZuck.tool repository
* Plugin_SelfUpdate.dll ; Check for ClientCenter updates
* Plugin_StatusMessageViewer.dll ; ConfigMgr StatusMessage Viewer ; ConfigMgr Console is reqired
