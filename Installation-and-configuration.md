CoPilot requires MySQL as its Test Management Repository.

## MySQL

### Installation

Check if MySQL is already installed. Go to the Windows Start -> All Programs menu, and if MySQL already exists then you don't need to continue.

Download and Run the MySQL installer from this location:

https://dev.mysql.com/downloads/windows/installer/5.7.html

Note that at this time CoPilot is only supporting MySQL Server v5.7.

Accept the license terms, select the **Developer Default** Setup Type, continue to install with the **Execute** and **Next** buttons.

In **Type and Networking** select a **Config Type** of **Server Computer**, and leave all other settings as default. Click **Next**. In **Accounts and Roles** specify a root password (that won't be forgotten and used by admins of this server). Add one User Account, as a **DB Admin**, to become the administrator of the server. For example:

* Username = **auto**
* Host = _do not change_
* Role = **DB Admin**
* Authentication = **MySQL**
* Password = _provide a password_ (that won't be forgotten and can be shared with the team)
* Confirm Password = _as above_

Click **Next**.

In **Windows Service** keep the defaults (**Configure MySQL Server as a Windows Service**, **Start the MySQL Server at System Startup** and **Run Windows Service as Standard System Account** all selected).

Click **Next**. Ignore **Plugins and Extensions** and click **Next**. Continue installation with defaults until complete. Allow MySQL Workbench to start after installation.

In **MySQL Workbench**, test the connection by double-clicking on **Local instance MySQLXX**. You will be prompted for the root password. Enter the password you set for root above. If successful you should see a window like this ...

### Configuration

We now need to create the standard user with read + write access that Control Selenium Machine requires.

Click **Users and Privileges**. Click **Add Account**. Type **auto** for Login Name and the same for **Password** and **Confirm Password**. In the **Administrative Roles** tab, under **Global Privileges** select only the following:

* DELETE
* INSERT
* SELECT
* UPDATE

Click **Apply**. You should see the **auto** user now in the **User Accounts** as per following screenshot.

From the **Server** menu click **Data Import**.

Select **Import from Self-Contained File** and provide the path to [control_automation_machine_StructureDump.sql](../blob/main/control_automation_machine_StructureDump.sql) (this file will exist in your CoPilot installation folder).  Set the **Default Target Schema** to **control_automation_machine** (if it does not already exist then click the **New** button and create it).  Click **Start Import**.

![image](https://user-images.githubusercontent.com/28795922/184493907-ee6c36a3-cd3c-4072-8fc5-2a4536878f00.png)

In the **Navigator - Schemas** panel click the **Refresh** button and the schema named **control_automation_machine** should be displayed.

## CoPilot

### Installation

Download and run the latest installer for CoPilot (setup.exe) from Github to all your test automation computers (including your own PC) from this location:

[https://github.com/seanhaydongriffin/CoPilot.Net/releases/latest](https://github.com/seanhaydongriffin/CoPilot.Net/releases/latest)

### Configuration


### Testing your database connection


