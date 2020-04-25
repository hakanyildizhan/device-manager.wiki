In order to use Device Manager, **Device Manager Server** application needs to be installed on a machine accessible by client machines.

Download latest version of the server application [here](https://code.siemens.com/hakan.yildizhan/device-manager/-/releases).

Installation requirements for Device Manager Server:
*  **.NET Framework 4.6.1** or later must be installed on the machine
*  **SQL Server** or **SQL Express** must be installed (ideally on the same machine that the server application will be running)
*  **Internet Information Services** must be enabled on the machine via "Turn Windows features on or off". Here is the recommended sub-features that need to be enabled:

    ![iis](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/0-requirements-iis.png)

**Installation steps:**

1. Start the installer by double clicking the .msi file.

2.  Click Next.
    ![1](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/1.png)

3.  Agree to the license agreement & click Next.
    ![2](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/2.png)

4.  Select Typical.
    ![3](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/3.png)

5.  Database settings dialog is displayed.
    ![4](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/4.png)

    In the **Server name** textbox, enter the server address of your SQL Server or SQL Express instance. Normally this is the same with what you enter on the login screen of SQL Server Management Studio. Here is an example for a named instance of SQLEXPRESS, installed on the local machine (the server machine):
    ![server-name](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/4-server-name.png)

    It is also visible on Object Explorer in SQL Server Management studio, after logging in:
    ![server-name-2](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/4-server-name-2.png)

    Finally, change **Authentication** mode to **SQL Server Authentication** and enter SQL credentials, if the current Windows User does not have access to the SQL instance. However, for maximum security it is best to stick with Windows authentication, as the setup application will save any entered SQL Server credentials in order to not prompt the user again in subsequent application updates.

    When you are done, press **Test Connection**. If you entered the login information correctly, Next button will be enabled. Click Next to continue.

6.  IIS settings dialog is displayed.
    ![5-default](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/5-default.png)

*  Select **Default Web Site**, if you want the web interface to be accessible via default HTTP port 80 via a URL similar to: http://[MachineName]/DeviceManager
*  Select **Separate Site**, if you want the web interface to be accessible via a port that is different than the default HTTP port, and the application to be installed as a separate site on IIS. In this scenario, type a port number and press **Test Port** to check if the port is available. If it is not already being used by another service, Next button will be enabled. Example:
    ![5-separate](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/5-separate.png)

    Click **Next** to continue.

7.  Finally, click **Install** to install the application.
    ![6](https://code.siemens.com/hakan.yildizhan/device-manager/-/tree/master/images/wiki/installation-of-server-application/6.png)