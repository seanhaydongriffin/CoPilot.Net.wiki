# Installation

Check if MySQL is already installed. Go to the Windows Start -> All Programs menu, and if MySQL already exists then you don't need to continue.

Install MySQL Community version.  The following link installs MySQL v5.7 which is known to be compatible with all versions of CoPilot …

 

Accept the license terms.

Select the Developer Default Setup Type, continue to install with the Execute and Next buttons.

In Type and Networking select an appropriate Config Type.  If you are installing on a computer to be used for other testing related activities (ie. automated test development, dry runs and test runs), or on your own PC (localhost), select Development Computer.  If instead installing on a centralised server select Server Computer.

Click Next. In Accounts and Roles specify a root password (that won't be forgotten and used by admins of this server). For an internal TestRight setup simply use the password testright (all lowercase).

Add one User Account, as a DB Admin, to become the administrator of the server. For example, for an internal TestRight setup use:

    Username = auto

    Host = do not change

    Role = DB Admin

    Authentication = MySQL

    Password = testright

    Confirm Password = testright

Click OK and Next.

In Windows Service keep the defaults (Configure MySQL Server as a Windows Service, Start the MySQL Server at System Startup and Run Windows Service as Standard System Account all selected).

Click Next. Continue installation with defaults until complete. Allow MySQL Workbench to start after installation.

In MySQL Workbench, test the connection by double-clicking on Local instance MySQLXX. You will be prompted for the root password. Enter the password you set for root above. If successful you should see a window like this ...

The following is optional and only needed for greater security.  For an internal TestRight setup skip the following.

We now need to create the standard user with read + write access that Control Selenium Machine requires.

Click Users and Privileges. Click Add Account. Type NPAUTO01 for Login Name and the same for Password and Confirm Password. In the Administrative Roles tab, under Global Privileges select only the following:

    DELETE

    INSERT

    SELECT

    UPDATE

Click Apply. You should see the NPAUTO01 user now in the User Accounts as per following screenshot.
Configuration for CoPilot