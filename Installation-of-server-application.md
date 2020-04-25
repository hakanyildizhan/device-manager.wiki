In order to use Device Manager, **Device Manager Server** application needs to be installed on a machine accessible by client machines.

Download latest version of the server application [here](https://code.siemens.com/hakan.yildizhan/device-manager/-/releases).

Installation requirements for Device Manager Server:
*  **.NET Framework 4.6.1** or later must be installed on the machine
*  **SQL Server** or **SQL Express** must be installed (ideally on the same machine that the server application will be running)
*  **Internet Information Services** must be enabled on the machine via "Turn Windows features on or off". Here is the recommended sub-features that need to be enabled:

    ![0-requirements-iis](uploads/dd5aed454c72d9e33b3cb1a79d06f284/0-requirements-iis.png)

**Installation steps:**

1. Start the installer by double clicking the .msi file.

2.  Click Next.

    ![1](uploads/571423c9bf6b883f73d45d0d51a9b2a5/1.PNG)

3.  Agree to the license agreement & click Next.

    ![2](uploads/0c13572c283b1811f69201718fec6297/2.png)

4.  Select Typical.

    ![3](uploads/0dc788ae2db590887ed68a71ccd76c94/3.png)

5.  Database settings dialog is displayed.

    ![4](uploads/cbeb212464e08a11b85005eb4eaaeedd/4.png)

    In the **Server name** textbox, enter the server address of your SQL Server or SQL Express instance. Normally this is the same with what you enter on the login screen of SQL Server Management Studio. Here is an example for a named instance of SQLEXPRESS, installed on the local machine (the server machine):

    ![4-server-name](uploads/6ca337d406cf94e936d3084c2659f911/4-server-name.png)

    It is also visible on Object Explorer in SQL Server Management studio, after logging in:

    ![4-server-name-2](uploads/e0c8624523d7c20561529661ce9a3731/4-server-name-2.png)

    Finally, change **Authentication** mode to **SQL Server Authentication** and enter SQL credentials, if the current Windows User does not have access to the SQL instance. However, for maximum security it is best to stick with Windows authentication, as the setup application will save any entered SQL Server credentials in order to not prompt the user again in subsequent application updates.

    When you are done, press **Test Connection**. If you entered the login information correctly, Next button will be enabled. Click Next to continue.

6.  IIS settings dialog is displayed.

    ![5-default](uploads/2914975a238e8970f35eae190dab1676/5-default.png)

*  Select **Default Web Site**, if you want the web interface to be accessible via default HTTP port 80 via a URL similar to: **http://[PCNAME]/DeviceManager**.
*  Select **Separate Site**, if you want the web interface to be accessible via a port that is different than the default HTTP port, and the application to be installed as a separate site on IIS. In this scenario, type a port number and press **Test Port** to check if the port is available. If it is not already being used by another service, Next button will be enabled. Example:

    ![5-separate](uploads/2f2b0d3852623309777d72578444e6ac/5-separate.png)

    In this mode, web interface will be accessible via **http://[PCNAME]:[PORT]**.

    Click **Next** to continue.

7.  Finally, click **Install** to install the application.

    ![6](uploads/69d89e7db5aeb76a83c6935e679d22ef/6.png)