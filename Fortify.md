## Error Solutions

### Error 6368: No valid SSL certificate available for authentication.

1. Troubleshooting:
    1. Attempted to update Micro Focus Fortify rulepacks and received an Error 6368: No valid SSL certificate available for authentication.
1. Cause of error:
    1. SSL proxy certificate not trusted by the Java that fortifyclient uses.
1. Recommended solution steps (Windows):
    1. Download and save SSL proxy certificate as **`.cer`** file.
        1. Using browser, visit [https://update.fortify.com](https://update.fortify.com).
        1. Click on the SSL certificate padlock icon.
        1. Click **`Certificate`**.
        1. Click on the **`Certificate Path`** Tab.
        1. Chose the SSL proxy certificate, usually the 2nd certificate listed.
        1. Click **`View Certificate`**.
        1. Click on the **`Details`** Tab.
        1. Click the **`Copy to File...`** button.
        1. Click **`Next`**.
        1. Click on **`Base-64 encoded X.509 (.CER)`** radio button.
        1. Click **`Next`**.
        1. Click on the **`Browse...`** button.
            1. Navigate to desired location to save .CER file.
            1. Enter File name.
            1. Click **`Save`**.
        1. Click **`Next`**.
        1. Click **`Finish`**.
        1. Click **`OK`**.
        1. Click **`OK`**.
        1. Close the browser.
    1. Add SSL proxy certificate to Fortify keystore.
        1. Open a Windows command prompt as Administrator.
        1. Change directory to Fortify Java bin.
            1. **`cd "%ProgramFiles%\Fortify\Fortify_SCA_and_Apps_19.2.1\jre\bin"`**
        1. Add SSL proxy certificate to keystore.
            1. **`keytool -import -alias "Enterprise Proxy" -keystore ..\lib\security\cacerts -file "Folder\Path\To\Your\CertFile.cer" -trustcacerts`**
        1. When prompted for keystore password, type **`changeit`**
        1. When prompted **Do you want to add it**, type **`yes`**
1. Reference article:
    1. [Error downloading security content](https://community.microfocus.com/t5/Fortify-User-Discussions/Error-downloading-security-content/td-p/1605486)
1. Script:
    1. [Windows Batch script file, install_proxy_cert_fortify.bat](https://gist.github.com/jamesperrin/7f731d244b2757047c3875967c72b486)