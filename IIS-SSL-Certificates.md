## Table of Contents

- [Generating SSL Certificate Signing Request](#generating-ssl-certificate-signing-request-csr)
- [Installing SSL Certificate](#installing-ssl-certificate)

## Generating SSL Certificate Signing Request (CSR)

1. Login into the Windows Server.
1. Click on the Windows Start Menu button.
1. Scroll down and click on **Windows Administration Tools** to expand.
1. Select and Open **Internet Information Services (IIS) Manager**
1. In the left menu, under **Connections**, click on the server's name.
1. In the displayed **Features View**, under the **IIS** section, double-click on **Server Certificates**.
1. In the right menu, under **Actions**, click on **Create Certificate Request**.
1. Provide the following information for the **Distinguished Name Properties**.
    1. Common name: **www.example.com**
    1. Organization: **Your Company, Inc**
    1. Organization Unit: **IT**
    1. City/Locality: **Seattle**
    1. State/Province: **WA**
    1. Country/Region: **US**
1. Click **Next**
1. Update the information for the **Cryptograhic Service Provider Properties**
    1. Cryptographic service provider: **Microsoft RSA SChannel Cryptographic Provider**
    1. Bit length: **2048**
1. Click **Next**
1. Save the CSR to a file.
	1. Click on the Ellipsis icon ***[...]***.
    1. Select a location to save the CSR file.
        - Example: `E:\certs`
    1. For file name: **www.example.com_YYYYMMDD.txt**
1. Click **Finish**

## Installing SSL Certificate

1. Login into the Windows Server.
1. Navigate to a working folder location.
    - Example: `E:\certs`
1. Create and Open a file called `www.example.com_YYYYMMDD.cer`
1. Paste in the contents from a Base64 encoded X.509 digital certificate `.cer` file into the file `www.example.com_YYYYMMDD.cer`.
1. Save and close the file  `www.example.com_YYYYMMDD.cer`.
1. Click on the Windows Start Menu button.
1. Scroll down to **Windows Administration Tools**, expand **Windows Administration Tools**
1. Select **Internet Information Services (IIS) Manager**
1. In the left menu, under **Connections**, click on the server's name.
1. In the displayed Features View, under the **IIS** section, double-click on **Server Certificates**.
1. In the right menu, under **Actions**, click on **Complete Certificate Request**.
    1. The **Specify Certificate Authority Response** dialogue will be displayed.
        1. File name containing the certification authority's response:
            <ol>
                <li>Click on the Ellipsis icon <strong>[...]</strong>.
                    <ol>
                        <li>Navigate to the location of the new CER file.</li>
                        <li>Select the new CER file. <strong>E:\certs\www.example.com_YYYYMMDD.cer</strong></li>
                        <li>Click <strong>Open</strong>.</li>
                    </ol>
                </li>
            </ol>
        1. Friendly name:  **www.example.com_YYYYMMDD**
        1. Select a certificate store for the new certificate: **Personal**
        1. Click **OK**
1. In the left menu, under **Connections**, click on **Sites**
1. In the listed Features View, click on **Default Web Site**.
1. In the right menu, under **Actions**, click on **Bindings**.
1. The **Site Bindings** dialogue will be displayed.
    1. Click on the **https** type.
        <ol type="a">
            <li>
                <em><strong>If adding a new SSL Certificate</strong></em>
                <ol>
                    <li>Click <strong>Add</strong></li>
                    <li>Click on the <strong>Type</strong> DropDownList</li>
                    <li>Select <strong>HTTPS</strong></li>
                    <li>
                        Click on the SSL Certificate DropDownList
                        <ol type="a">
                            <li>Select the desired SSL certificate</li>
                            <li>Click <strong>OK</strong></li>
                        </ol>
                    </li>
                </ol>
            </li>
            <li>
                <em><strong>If updating a SSL Certificate</strong></em>
                <ol>
                    <li>Click <strong>Edit</strong></li>
                    <li>
                        Click on the SSL Certificate DropDownList
                        <ol type="a">
                            <li>Select the desired SSL certificate</li>
                            <li>Click <strong>OK</strong></li>
                        </ol>
                    </li>
                </ol>
            </li>
        </ol>
    1. Click **Close**