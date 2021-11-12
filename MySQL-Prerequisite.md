# Installation

MySQL is the database used by CoPilot.  It should be installed on a computer / server on the same network running CoPilot as a pre-requisite and the TCP/IP port 3306 for MySQL should be open.  If setting up CoPilot on a local LAN or single computer then your local PC may be used.

Check if MySQL is already installed. Go to the Windows **Start** -> **All Programs** menu, and if **MySQL** already exists then you don't need to continue.

Install MySQL Community version.  The following link installs MySQL v5.7 which is known to be compatible with all versions of CoPilot …

[https://dev.mysql.com/downloads/windows/installer/5.7.html](https://dev.mysql.com/downloads/windows/installer/5.7.html)

Accept the license terms.

Select the **Developer Default** Setup Type, continue to install with the **Execute** and **Next** buttons.

In **Type and Networking** select an appropriate **Config Type**.  If you are installing on a computer to be used for other testing related activities (ie. automated test development, dry runs and test runs), or on your own PC (localhost), select **Development Computer**.  If instead installing on a centralised server select **Server Computer**.

Click **Next**. In **Accounts and Roles** specify a root password (that won't be forgotten and used by admins of this server).

Add one User Account, as a **DB Admin**, to become the administrator of the server. For example:

* Username = **auto**
* Host = do not change
* Role = DB Admin
* Authentication = MySQL
* Password = **_the password for this user_**
* Confirm Password = **_the password for this user_**

Click **OK** and **Next**.

In **Windows Service** keep the defaults (**Configure MySQL Server as a Windows Service**, **Start the MySQL Server at System Startup** and **Run Windows Service as Standard System Account** all selected).

Click **Next**. Continue installation with defaults until complete. Allow MySQL Workbench to start after installation.

In **MySQL Workbench**, test the connection by double-clicking on **Local instance MySQLXX**. You will be prompted for the root password. Enter the password you set for root above. If successful you should see a window like this ...

![](https://github.com/seanhaydongriffin/CoPilot.Net/blob/main/wiki/image-20211112-102250.png)

The following is optional and only needed for greater security.

We now need to create the standard user with read + write access that Control Selenium Machine requires.

Click **Users and Privileges**. Click **Add Account**. Type **NPAUTO01** for **Login Name** and the same for Password and Confirm Password. In the **Administrative Roles** tab, under **Global Privileges** select only the following:

* DELETE
* INSERT
* SELECT
* UPDATE

Click **Apply**. You should see the NPAUTO01 user now in the User Accounts as per following screenshot.

# First Time Configuration for CoPilot

Download the MySQL dumps named **control_automation_machine_Dumpxxxxxxxx.sql** and **dummy_release_1_se_project_Dumpxxxxxxxx.sql** for the release of CoPilot you are using.  For example see the link below for latest CoPilot release ...

[https://github.com/seanhaydongriffin/CoPilot.Net/releases/latest](https://github.com/seanhaydongriffin/CoPilot.Net/releases/latest)

In the MySQL Workbench (should be open following the Installation section above) select **Server** -> **Data Import**.  
Select **Import from Self-Contained File** and browse and select the **control_automation_machine_Dumpxxxxxxxx.sql** file you downloaded above.
Click **New...** to create a new target schema for this import.  Enter the name **control_automation_machine** and click **OK**.  
Click **Start Import**.

Repeat the steps above for the **dummy_release_1_se_project_Dumpxxxxxxxx.sql** file and using the name **dummy_release_1_se_project** for the new target schema.

Visit the **Schemas** tab in the **Navigator** panel (on the left) and click the small **Refresh** button at the top.  The schemas named **control_automation_machine** and **dummy_release_1_se_project** should be displayed as follows...

![](https://github.com/seanhaydongriffin/CoPilot.Net/blob/main/wiki/image-20211112-113235.png)

