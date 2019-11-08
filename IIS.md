## IIS Configurations

### Basic NTFS Folder Permissions

These are the groups needed for general access to an IIS folder. They should have Read, List and Execute permissions.

1. IUSER
1. USERS (SERVER_NAME\Users)
1. IIS_IUSRS (SERVER_NAME\IIS_IUSRS)

### Configure MachineKey

1. Open **IIS Manager**.
1. Under **IIS** > Select **Machine Key**
1. Under Validation method > Select **HMACSHA256**
1. Click **Apply**.
1. Restart server

## Error Solutions

### HTTP Error 503 Service Unavailable - McAfee Host IPS 8.0

1. Troubleshooting: 
    1. Attempt to access ULR and received HTTP Error 503 Service Unavailable.
    1. Log onto server and review Event log which indicate an error related to **“The Module DLL C:\Windows\System32\inetsrv\HipIISEngineStub.dll failed to load.  The data is the error.”**.

1. Recommended solution steps:
    1. Navigate to **`%windir%\system32\inetsrv\config\`**
    1. Open **`applicationHost.config`** as Administrator.
    1. In the **`<globalModules>`** section, remove the following line:
        1. **`<add name=”MfeEngine” image=”%windir%\System32\inetsrv\HipIISEngineStub.dll” />`**
    1. In the **`<modules>`** section, remove the following line:
        1. **`<add name=”MfeEngine” />`**
    1. Save the file.
    1. Restart the IIS server using the command iisreset or by restarting the system.

1. Reference article:
    1. [Removing Host Intrusion Prevention 8.0 from a server running IIS 7.0 does not remove the ISAPI references](https://kc.mcafee.com/corporate/index?page=content&id=KB72677&actp=LIST)