
These are the minimum configurations to hardening Windows Server and IIS Web Server.

## Table of Contents

- [Configure MachineKey](#configure-machineKey)
- [Disable SSL and TLS protocols](#disable-ssl-and-tls-protocols)
    - [PowerShell Script Process](#powershell-script-process)
    - [Using IISCrypto Tool Process](#using-iiscrypto-tool-process)
    - [Manual Process](#manual-process)

### Configure MachineKey

1. Click on the **Windows Start Menu** button.
1. Scroll down and click on **Windows Administration Tools** to expand.
    1. Scroll down, then click on **Internet Information Services (IIS) Manager**.
1. Click on the **Server's name**.
1. In the displayed **Features View**, under the **`ASP.NET`** section, double-click on **Machine Key**.
1. Under **Validation** method, Select **HMACSHA256**
1. In the right menu, under **Actions**, click on **Apply**.
1. Restart server

### Disable SSL and TLS protocols

#### PowerShell Script Process

1. Download a copy of the [WindowsServerHTTPSecurity.ps1](https://gist.github.com/jamesperrin/828bb07781bf11c2a4095353e62b7efb) PowerShell script from the below link.
    -  https://gist.github.com/jamesperrin/828bb07781bf11c2a4095353e62b7efb
1. Click on the **Windows Start Menu** button.
1. Scroll down, then Select and Open the **IIS Manager**.
1. Scroll down and click on **Windows PowerShell** to expand.
    1. Scroll down, then right click on **Windows PowerShell**.
    1. Select **Run as Administrator**.
    1. In the opened **Administrator: Windows PowerShell** command-line window.
        1. Navigate to the folder location where you saved the [WindowsServerHTTPSecurity.ps1](https://gist.github.com/jamesperrin/828bb07781bf11c2a4095353e62b7efb) PowerShell script.
    1. Type `./WindowsServerHTTPSecurity` in the command-line window.
    1. Then, press the **Enter** key to execute the command.
    1. Close the PowerShell command-line window.
    1. Restart the server.

#### Using IISCrypto Tool Process

1. Download a copy of the [IISCrypto Tool](https://www.nartac.com/Products/IISCrypto/).
    -  https://www.nartac.com/Products/IISCrypto/
1. Navigate to the folder location where you saved the [IISCrypto Tool](https://www.nartac.com/Products/IISCrypto/).
1. Right click on **IISCrypto.exe**, then select **Run as Administrator**.
1. The **License Agreement** dialogue will be displayed.
    1. Click **Accept**
1. The **IIS Crypto** program be opened.
    - **WARNING: Don't click on the _Best Practices_ button**.
1. You should be in the **Schannel** options.
    1. Under **Server Protocols**.
        1. Unchecked the checkboxes next to:
            1. **SSL 2.0**
            1. **SSL 3.0**
            1. **TLS 1.0**
    1. Under **Client Protocols**.
        1. Unchecked the checkboxes next to:
            1. **SSL 2.0**
            1. **SSL 3.0**
            1. **TLS 1.0**
    1. Click **Apply**
1. Close the **IIS Crypto** program.
1. Restart the server.

#### Manual Process

1. Click on the **Windows Start Menu** button.
1. Scroll down and click on **Windows System** to expand.
1. Scroll down and click on **Run**
1. The **Run** dialog will be displayed.
    1. In the **Open** field, type **regedit**.
    1. Click **OK**
1. The **Registry Editor** dialog will be displayed.
    - You can now make whatever changes you need to make to the registry, **_which probably shouldn't be done unless you are versed in how to safely add, change, or delete registry keys and values_**. Make sure, whatever you do, that you only affect the narrow registry areas that you intend to.
1. Navigate to the following registry branch
    - `/HKEY_LOCAL_MACHINE/SYSTEM/CurrentControlSet/Control/SecurityProviders/SCHANNEL`
1. Create backup of selected registry branch
    1. Click on the key `/HKEY_LOCAL_MACHINE/SYSTEM/CurrentControlSet/Control/SecurityProviders/SCHANNEL`
    1. On menu, click **File**.
	1. Click **Export**
        1. Navigate to the data drive.
        1. Create a new folder named **regs**.
        1. Navigate to the new folder named **regs**.
        1. For File name recommended to use `reg_SCHANNEL_YYYYMMDD.reg`.
	    1. Then, click **Save**
1. Navigate to the following registry branch
    1. `/HKEY_LOCAL_MACHINE/SYSTEM/CurrentControlSet/Control/SecurityProviders/SCHANNEL/Protocols`
1. Right click on the key **Protocols**.
	1. Select **New**, then **Key**.
        1. Set the **Name** to `SSL 3.0`.
        1. Right click on the key **SSL 3.0**.
            1. Select **New**, then **Key**.
            1. Set the **Name** to `Client`.
                1. Right Click on the key **Client**.
                    1. Select **New**, then **DWORD (32-bit) Value**.
                    1. Set the **Name** to `DisabledByDefault`.
                        1. Press the **Enter** key.
                    1. Double-click on the **REG_DWORD** **DisabledByDefault**.
                    1. Set the **Value data** to `1`.
                    1. Click **OK**.
                1. Right Click on key **Client**
                    1. Select **New**, then **DWORD (32-bit) Value**.
                    1. Set the **Name** to `Enabled`.
                        1. Press the **Enter** key.
                    1. Double-click on the **REG_DWORD** **Enabled**.
                    1. Ensure Set the **Value data** to `0`.
                    1. Click **OK**.
        1. Right click on the key **SSL 3.0**
            1. Select **New**, then **Key**.
            1. Set the **Name** to `Server`.
                1. Right Click on the key **Server**.
                    1. Select **New**, then **DWORD (32-bit) Value**.
                    1. Set the **Name** to `DisabledByDefault`.
                        1. Press the **Enter** key.
                    1. Double-click on the **REG_DWORD** **DisabledByDefault**.
                    1. Set the **Value data** to `1`.
                    1. Click **OK**.
                1. Right Click on key **Server**
                    1. Select **New**, then **DWORD (32-bit) Value**.
                    1. Set the **Name** to `Enabled`.
                        1. Press the **Enter** key.
                    1. Double-click on the **REG_DWORD** **Enabled**.
                    1. Ensure Set the **Value data** to `0`.
                    1. Click **OK**.
1. Right click on the key **Protocols**.
	1. Select **New**, then **Key**.
        1. Set the **Name** to `TLS 1.0`.
        1. Right click on the key **TLS 1.0**.
            1. Select **New**, then **Key**.
            1. Set the **Name** to `Client`.
                1. Right Click on the key **Client**.
                    1. Select **New**, then **DWORD (32-bit) Value**.
                    1. Set the **Name** to `DisabledByDefault`.
                        1. Press the **Enter** key.
                    1. Double-click on the **REG_DWORD** **DisabledByDefault**.
                    1. Set the **Value data** to `1`.
                    1. Click **OK**.
                1. Right Click on key **Client**
                    1. Select **New**, then **DWORD (32-bit) Value**.
                    1. Set the **Name** to `Enabled`.
                        1. Press the **Enter** key.
                    1. Double-click on the **REG_DWORD** **Enabled**.
                    1. Ensure Set the **Value data** to `0`.
                    1. Click **OK**.
        1. Right click on the key **TLS 1.0**
            1. Select **New**, then **Key**.
            1. Set the **Name** to `Server`.
                1. Right Click on the key **Server**.
                    1. Select **New**, then **DWORD (32-bit) Value**.
                    1. Set the **Name** to `DisabledByDefault`.
                        1. Press the **Enter** key.
                    1. Double-click on the **REG_DWORD** **DisabledByDefault**.
                    1. Set the **Value data** to `1`.
                    1. Click **OK**.
                1. Right Click on key **Server**
                    1. Select **New**, then **DWORD (32-bit) Value**.
                    1. Set the **Name** to `Enabled`.
                        1. Press the **Enter** key.
                    1. Double-click on the **REG_DWORD** **Enabled**.
                    1. Ensure Set the **Value data** to `0`.
                    1. Click **OK**.
1. Restart Server
