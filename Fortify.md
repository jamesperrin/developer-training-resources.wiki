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
        1. Open a Windows command prompt as **Administrator**.
        1. Change directory to Fortify Java bin.
            1. `cd "%ProgramFiles%\Fortify\Fortify_SCA_and_Apps_X.X.X\jre\bin"`
        1. Add SSL proxy certificate to keystore.
            1. `keytool -import -trustcacerts -keystore ..\lib\security\cacerts -noprompt -storepass "changeit" -alias "Enterprise Proxy" -file "Folder\Path\To\Your\CertFile.cer"`
1. Reference article:
    1. [Error downloading security content](https://community.microfocus.com/t5/Fortify-User-Discussions/Error-downloading-security-content/td-p/1605486)
1. Script:
    1. [Windows PowerShell script file, fortify_install_proxy_cert.ps1](https://gist.github.com/jamesperrin/d599f778f11583f960f229553dfe1762)
    1. [Windows Bash script file, fortify_install_proxy_cert.sh](https://gist.github.com/jamesperrin/7f731d244b2757047c3875967c72b486)
