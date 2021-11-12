# Installation

Download and run the latest installer for CoPilot (setup.exe) from Github to all your test automation computers (including your own PC) from this location:

[https://github.com/seanhaydongriffin/CoPilot.Net/releases/latest](https://github.com/seanhaydongriffin/CoPilot.Net/releases/latest)

# Settings

The first time you use CoPilot you should open the Settings app and configure it's connections before use.

Run **C:\CoPilot.Net\Settings.exe**.

Set the Database to the MySQL instance you have already setup as a pre-requisite (see the [MySQL Prerequisite](https://github.com/seanhaydongriffin/CoPilot.Net/wiki/MySQL-Prerequisite) page if you have not already setup a MySQL instance) as follows ...
  
In the **Database** panel enter the hostname of the MySQL instance in the **Hostname** field.  If your MySQL instance is running on the same computer as CoPilot then set this to **localhost**.  
In the **Username** field enter the username of the DB Admin account you created in MySQL (see [MySQL Prerequisite](https://github.com/seanhaydongriffin/CoPilot.Net/wiki/MySQL-Prerequisite)).
In the **Password** field enter the password of the DB Admin account you created in MySQL (see [MySQL Prerequisite](https://github.com/seanhaydongriffin/CoPilot.Net/wiki/MySQL-Prerequisite)).

Close the Settings app to save your changes (above).

# Testing your Database Connection

Run **C:\CoPilot.Net\CoPilot.exe**.

The first time you run CoPilot the Main GUI should display with a blank list of Machines and no message (error) in the status bar as follows ...

![](https://github.com/seanhaydongriffin/CoPilot.Net/blob/main/wiki/image-20211112-130350.png)

Test your database connection by clicking the **Create** button.  A **Machine - Create** window should display.  Enter the following details...

* First Name = **Test**
* Host Type = **Runtime**
* Host Name = **localhost**
* Comment = _<leave blank>_

as follows ...

![](https://github.com/seanhaydongriffin/CoPilot.Net/blob/main/wiki/image-20211112-130842.png)

Click **OK**.  There should be a new entry in the Machines list with the details you entered.

Close the app and run **C:\CoPilot.Net\CoPilot.exe** again.  Confirm the same machine in the list is still displayed.

This confirms CoPilot has a successful database connection.
