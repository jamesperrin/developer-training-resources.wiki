## Installing IIS Webserver Feature

These instructions are for installing the Web Server (IIS) feature on Windows Server 2016.

1. Click on the **Windows Start Menu** button.
1. Scroll down, then Select and Open the **Server Manager**.
1. In the upper right corner, click on **Manage**
    1. Select **Add Roles and Features**
1. The **Add Roles ad Features Wizard** will be displayed.
1. Section: **Before You Begin**
    1. Click **Next**, to accept the default settings.
1. Section: **Installation Type**
    1. Click **Next**, to accept the default settings.
1. Section: **Server Selection**
    1. Click **Next**, to accept the default settings.
1. Section: **Server Roles**
    1. Under **Roles**, scroll down and select **Web Server (IIS)**.
	    - A dialogue maybe displayed, click **Add features**.
	1. Click **Next**
1. Section: **Features**, select the following features.
    1. .NET Framework 4.6 Features
		1. .NET Framework 4.6
		1. `ASP.Net` 4.6
		    - A dialogue maybe displayed, click **Add features**.
	1. WCF Services
		1. HTTP Activation
			- A dialogue maybe displayed, click **Add features**.
		1. Message Queuing (MSMQ) Activation
			- A dialogue maybe displayed, click **Add features**.
		1. Names Piped Activation
		1. TCP Activation
		1. TCP Port Sharing
	1. Click **Next**
1. Section: **Web Server Role (IIS)**
	1. Click **Next**
1. Section: **Role Services**
	1. Under **Roles Services**
		- _**Note: These items should never be installed.**_
			- Common HTTP Features > WebDAV Publishing
			- Security > Centralized SSL Certificate Support
		1. **Web Server**, select the following services.
			1. _Common HTTP Features_
				1. Default Document
				1. Directory Browsing
				1. HTTP Errors
				1. Static Content
				1. HTTP Redirection
			1. _Health and Diagnostics_
				1. HTTP Logging
				1. Custom Logging
				1. Logging Tools
				1. ODBC Logging
				1. Request Monitor
				1. Tracing
			1. _Performance_
				1. Static Content Compression
				1. Dynamic Content Compression
			1. _Security_
				1. Requesting Filtering
				1. Basic Authentication
				1. Client Certificate Mapping Authentication
				1. Digest Authentication
				1. IIS Client Certificate Mapping authentication
				1. IP and Domain Restrictions
				1. URL Authorization
				1. Windows Authentication
			1. _Application Development_
				1. .Net Extensibility 4.6
				1. Application Initialization
				1. ASP
					- A dialogue maybe displayed, click **Add features**.
				1. `ASP.NET` 4.6
					- A dialogue maybe displayed, click **Add features**.
				1. CGI
				1. ISAPI Extensions
				1. ISAPI Filters
				1. Server Side Includes
				1. WebSocket Protocol
		1. _**Management Tools**_
			1. IIS Management Console
			1. IIS Management Scripts and Tools
			1. Management Service
	1. Click **Next**
1. Click **Install**
1. After the installation has completed, reset the server.