CoPilot requires MySQL as its Test Management Repository.

# MySQL

Check if MySQL is already installed. Go to the Windows Start -> All Programs menu, and if MySQL already exists then you don't need to continue.

Download and Run the MySQL installer from this location:

https://dev.mysql.com/downloads/windows/installer/5.7.html

Note that at this time CoPilot is only supporting MySQL Server v5.7.

Accept the license terms, select the **Developer Default** Setup Type, continue to install with the **Execute** and **Next** buttons.

In **Type and Networking** select a **Config Type** of **Server Computer**, and leave all other settings as default. Click **Next**. In **Accounts and Roles** specify a root password (that won't be forgotten and used by admins of this server). Add one User Account, as a **DB Admin**, to become the administrator of the server. For example, someone's T number in the team. **_Don't use a generic Spark user like NPAUTO01 (we'll use that later as a regular user)_**. For example:

* Username = **T958974**
* Host = _do not change_
* Role = **DB Admin**
* Authentication = **MySQL**
* Password = _provide a password_ (that won't be forgotten and can be shared with the team)
* Confirm Password = _as above_

Click **Next**.

In **Windows Service** keep the defaults (**Configure MySQL Server as a Windows Service**, **Start the MySQL Server at System Startup** and **Run Windows Service as Standard System Account** all selected).

Click **Next**. Ignore **Plugins and Extensions** and click **Next**. Continue installation with defaults until complete. Allow MySQL Workbench to start after installation.

In **MySQL Workbench**, test the connection by double-clicking on **Local instance MySQLXX**. You will be prompted for the root password. Enter the password you set for root above. If successful you should see a window like this ...

We now need to create the standard user with read + write access that Control Selenium Machine requires.

Click **Users and Privileges**. Click **Add Account**. Type **NPAUTO01** for Login Name and the same for **Password** and **Confirm Password**. In the **Administrative Roles** tab, under **Global Privileges** select only the following:

* DELETE
* INSERT
* SELECT
* UPDATE

Click **Apply**. You should see the **NPAUTO01** user now in the **User Accounts** as per following screenshot.

# CoPilot

Download and run the latest installer for CoPilot (setup.exe) from Github to all your test automation computers (including your own PC) from this location:

[https://github.com/seanhaydongriffin/CoPilot.Net/releases/latest](https://github.com/seanhaydongriffin/CoPilot.Net/releases/latest)
