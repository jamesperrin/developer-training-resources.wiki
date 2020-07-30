These are the instructions to create and configuration a new IIS Application.

## Table of Contents

- [Create Application Pool](#create-application-pool)
- [Create Default Applications Folder](#create-default-applications-folder)
- [Create Application Folder](#create-application-folder)
- [Create New Application](#create-new-application)

### Create Application Pool

1. Click on the **Windows Start Menu** button.
1. Scroll down and click on **Windows Administration Tools** to expand.
    1. Scroll down, then click on **Internet Information Services (IIS) Manager**.
1. In the left menu, under **Connections**, click on the **Application Pools**.
1. In the right menu, under **Actions**, click on **Add Application Pool**.
    1. The **Add Application Pool** dialogue will be displayed.
        1. Enter the name of the application. Note appended the words **AppPool**.
            - Example: `ExampleAppPool`
        1. Click **OK**
    1. Click on the new Application Pool **ExampleAppPool**
        1. In the right menu, under **Actions**, click on **Advanced Settings**.
        1. The **Advanced Settings** dialogue will be displayed.
            1. Under **General** section
            1. Click next to the **Start Mode** setting.
                - You will be presented with two options **OnDemand** and **AlwaysRunning**.
                1. Use **OnDemand** for low usage appplications.
                1. Use **AlwaysRunning** for high usage applications.
             1. Scroll down to the **Process Model** section.
             1. Click next to the **Identity** setting.
                1. Click on the Ellipsis icon ***[...]***.
                1. The **Advanced Settings** dialogue will be displayed.
                    1. For **Default** identity.
                        1. Click on the **Built-in account** DropDownList.
                        1. Select **NetworkService**.
                    1. For **Custom** identity
                        1. Click on the radio button next to **Custom account**.
                        1. Click on the **Set** button.
                        1. The **Advanced Settings** dialogue will be displayed.
                         1. Provide the following information.
                            1. User Name: `SERVICE\ACCOUNT\USERANME`
                            1. Password: `PASSWORD`
                            1. Confirm Password:  `PASSWORD`
                        1. Click **OK**
                    1. Click **OK**
             1. Scroll down to the **Recycling** section.
             1. Click next to the **Specific Times** setting.
                1. Click on the Ellipsis icon ***[...]*** next to **TimeSpan[] Array**.
                1. The **TimeSpan Collection Editor** dialogue will be displayed.
                    - Note: The IIS Application Pools recycle by default every 29-hours.
                    1. Click on the **Add** button.
                    1. Under **TimeSpan**, enter a value between `23:00:00` and `03:00:00`.
                    1. Click **OK**
                1. Click **OK**



### Create Default Applications Folder

1. Navigate to the data drive.
1. Create a new folder named `webapps`.
    - The **webapps** folder will be the default location to create new application folders.
1. Right click on the **webapps** folder.
    1. From the context menu, click on **Properties**.
1. The **webapps Properties** dialogue will be displayed.
    1. Click on the **Security** tab.
    1. Click on the **Edit** button.
    1. The **Permissons for webapps** dialogue will be displayed.
        1. Click on the **Add** button.
        1. The **Select Users or Groups** dialogue will be displayed.
            1. Click on the **Locations** button.
                1. The **Locations** dialogue will be displayed.
                1. Under **Locations**, scroll to the top and select the server's name.
                1. Click **OK**.
            1. Click the **Advanced** button.
            1. Click the **Find Now** button.
            1. Scroll down and double-click on **IIS_IUSERS**.
            1. Click **OK**.
    1. Click on the **Add** button.
        1. The **Select Users or Groups** dialogue will be displayed.
        1. Click the **Advanced** button.
            1. Click the **Find Now** button.
            1. Scroll down and double-click on **IUSR**.
            1. Click **OK**.
    1. Click on the **Add** button.
        1. The **Select Users or Groups** dialogue will be displayed.
        1. Click the **Advanced** button.
        1. Click the **Find Now** button.
        1. Scroll down and double-click on **USERS**.
        1. Click **OK**.
    1. Click **OK**.
1. Click **OK**.

### Create Application Folder

1. Navigate to the data drive.
1. Under the default location where applications folders are stored.
    - Example: `webapps`
1. Create a new folder store the new application contents.
    - Example: `ExampleApp`
1. Right click on the **ExampleApp** folder.
    1. From the context menu, click on **Properties**.
1. The **ExampleApp Properties** dialogue will be displayed.
    1. Click on the **Security** tab.
    1. Click on the **Edit** button.
    1. The **Permissons for ExampleApp** dialogue will be displayed.
        1. Click on the **Add** button.
        1. The **Select Users or Groups** dialogue will be displayed.
            1. Click on the **Locations** button.
                1. The **Locations** dialogue will be displayed.
                1. Under **Locations**, scroll to the top and select the server's name.
                1. Click **OK**.
            1. In the input field **Enter the object names to select (examples)**.
                - Enter the information for the associated applications pool.
                1. Example: `IIS AppPool\ExampleAppPool`
            1. Click the **Check Names** button.
            1. Click **OK**.
    1. Click **OK**.
1. Click **OK**.

### Create New Application

1. Click on the Windows Start Menu button.
1. Scroll down and click on **Windows Administration Tools** to expand.
1. Select and Open **Internet Information Services (IIS) Manager**
1. In the left menu, under **Connections**, click next to the **server's name** to expand the items.
1. In the left menu, under **Connections**, click next to **Sites** to expand the items.
1. In the left menu, under **Connections**, right click on **Default Web Site**.
    1. From the context menu, click on **Add Application**.
1. The **Add Application** dialogue will be displayed.
    1. In the Alias field, type the name of the application.
        - Example: `ExampleApp`
    1. Application pool.
        1. Click on the **Select** button.
        1. The **Select Application Pool** dialogue will be displayed.
            1. Under **Application Pool**, click on the DropDownList.
            1. Select the associated application pool.
                - Example: `ExampleAppPool`
            1. Click **OK**
    1. Physical path.
        1. Click on the Ellipsis icon ***[...]*** .
        1. The **Browse For Folder** dialogue will be displayed.
            1. Navigate to the location where application contents are stored.
                - Example: `E:\webapps\ExampleApp`
            1. Click **OK**
    1. Click **OK**
