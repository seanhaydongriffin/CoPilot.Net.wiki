# About the app

The Settings app contains the main configuration that applies globally to the whole application suite.

# How to run the app

The first time you use CoPilot you should open the Settings app and configure it's connections before use.

Run **C:\CoPilot.Net\Settings.exe**.

Set the Database to the MySQL instance you have already setup as a pre-requisite (see the [MySQL Prerequisite](https://github.com/seanhaydongriffin/CoPilot.Net/wiki/MySQL-Prerequisite) page if you have not already setup a MySQL instance) as follows ...
  
In the **Database** panel enter the hostname of the MySQL instance in the **Hostname** field.  If your MySQL instance is running on the same computer as CoPilot then set this to **localhost**.  
In the **Username** field enter the username of the DB Admin account you created in MySQL (see [MySQL Prerequisite](https://github.com/seanhaydongriffin/CoPilot.Net/wiki/MySQL-Prerequisite)).
In the **Password** field enter the password of the DB Admin account you created in MySQL (see [MySQL Prerequisite](https://github.com/seanhaydongriffin/CoPilot.Net/wiki/MySQL-Prerequisite)).

Close the Settings app to save your changes (above).

# User Interface

## Main GUI

![image](https://user-images.githubusercontent.com/28795922/183586232-94b112f2-5b7c-4eb4-b207-9b5b6cfb3544.png)

### Database panel

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Hostname** | Textbox | The name of the computer (server) hosting the CoPilot database |
| **Username** | Textbox | The name of the user (DB admin) to connect to the CoPilot database |
| **Password** | Textbox | The password of the user (DB admin) to connect to the CoPilot database |

### Machine panel

_Deprecated. Superseded by other products on the market (see xxx)._

### RDP panel

_Deprecated. Superseded by other products on the market (see xxx)._

### Source Control panel

See xxx for more details on deployments (and the relationship to the source control product).

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Username** | Textbox | The name of the user to connect to the source control product |
| **Password** | Textbox | The password of the user to connect to the source control product |
| **URL** | Textbox | The URL of the source control repository |
| **Product** | Combobox | The source control product used by CoPilot |
| **Deployment Branch** | Textbox | The name of the source control branch to deploy from |

### Device Notifications panel

See xxx for more details on device notifications.

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Prowl API key** | Textbox | The API key connect to Prowl |

### RFT panel

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **App Path** | Textbox | The path to the RFT application used by CoPilot |
| **JRE Path** | Textbox | The path to the JRE (Java Runtime Environment) for RFT |
| **Clean** | Checkbox | If checked RFT will be run with a clean configuration |

### Selenium panel

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **App Path** | Textbox | The path to the Selenium tools used by CoPilot |
| **JRE Path** | Textbox | The path to the JRE (Java Runtime Environment) for Selenium |
| **Clean** | Checkbox | If checked Selenium will be run with a clean configuration |

_**Debug Mode** is Deprecated. Superseded by other logging features (see xxx)._
