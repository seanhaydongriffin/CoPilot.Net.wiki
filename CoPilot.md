## About the app

This is the main CoPilot application which is responsible for managing all the test artifacts relating to the execution of automated tests.

This includes:

* [Machines](Glossary#machine)
* [Projects](Glossary#project)
* [Test Environments](Glossary#testenvironment)
* [Iterations](Glossary#iteration)
* [Test Scripts](Glossary#testscript)
* [Execution Groups](Glossary#executiongroup)
* [Script Logs](Glossary#scriptlog)

## How to run the app

Run CoPilot from the Windows Start menu shortcut ...

**Start -> Programs -> CoPilot.Net -> CoPilot**

or from the installation folder with the default location ...

**C:\CoPilot.Net\CoPilot.exe**

## How to create and update Machines

Using the [Create](#maincreate) and [Update](#mainupdate) buttons in the Main GUI you can enter or update the details of machines that you have in your test lab:

* [First Name](#mainfirstname) = any free text name that is a meaningful / recognisable name for the machine
* [Host Type](#mainhosttype) = enter **Runtime** to indicate the machine is for test execution purposes
* [Host Name](#mainhostname) = the real host name of the machine
* [Comment](#maincomment) = a free text comment or more verbose description of the machine 

Your machines will be displayed in the [Machines Panel](#mainmachinespanel) for you to manage anytime.

## How to create and update Test Environments

In the [Manage Test Artifacts GUI](#Manage-Test-Artifacts-GUI) and the [Test Environments panel](#testenvironmentspanel) use the [Create](#testenvironmentscreate) and [Update](#testenvironmentsupdate) buttons to enter or update the details of test environments that you use for testing:

* [Name](#testenvironmentsname) = any name, preferably abbreviation like **ST** or **SIT** or **UAT**, for the test environment
* [Description](#testenvironmentsdescription) = an optional description to further describe the environment

Your environments will be displayed in the [Test Environments panel](#testenvironmentspanel) for you to manage anytime.

## User Interface

### Main GUI

The Main GUI is both a location to manage Machines and a launchpad for the management of other test artifacts.

![image](https://user-images.githubusercontent.com/28795922/183586692-808569d2-63bf-4ea0-801c-306b6846d685.png)

**<a name="mainmachinespanel">Machines Panel</a>**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Column | The identifier of the host machine |
| **<a name="mainfirstname">First Name</a>** | Column | The label / nickname of the host machine |
| **<a name="mainhosttype">Host Type</a>** | Column | The type of host |
| **<a name="mainhostname">Host Name</a>** | Column | The (computer) name of the host machine |
| **Last Boot Time** | Column | The last time the machine was booted |
| **<a name="maincomment">Comment</a>** | Column | A comment regarding this host machine |
| **<a name="maincreate">Create</a>** | Button | Add the details of an existing machine to CoPilot |
| **<a name="mainupdate">Update</a>** | Button | Update the details of the selected machine |
| **Archive** | Button | Archive (soft delete) the selected machine from CoPilot |
| **Refresh** | Button | Refresh the list of machines |
| **Ping** | Button | Ping the selected machine |
| **Refresh Last Boot Time** | Button | Refresh the last boot time of the selected machine |
| **Start** | Button | Start the selected machine (see xxx for more details) |
| **Save** | Button | Save (the state of) the selected machine (see xxx for more details) |
| **Stop** | Button | Stop the selected machine (see xxx for more details) |
| **Restart** | Button | Restart the selected machine (see xxx for more details) |
| **Interact via Citrix Receiver** | Button | _Deprecated_ |
| **Interact via Remote Desktop** | Button | _Deprecated_ |
| **View via VNC** | Button | _Deprecated_ |
| **Interact via VNC** | Button | _Deprecated_ |

**Footer (bottom) panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **(Re)create R drive** | Button | _Deprecated_ |
| **Start RFT** | Button | _Deprecated_ |
| **Start Selenium** | Button | _Deprecated_ |
| **<a name="managetestartifacts">Manage Test Artifacts</a>** | Button | Open the [Manage Test Artifacts GUI](#Manage-Test-Artifacts-GUI) |
| **Manage Execution Groups** | Button | Open the [Manage Execution Groups GUI](#Manage-Execution-Groups-GUI) |
| **Manage Automation Projects** | Button | Open the [Manage Automation Projects GUI](#Manage-Automation-Projects-GUI) |
| **Execution Scheduler** | Button | Open the [Execution Scheduler](#Execution-Scheduler) |
| **Execution Reporter** | Button | Open the [Execution Reporter](#Execution-Reporter) |
| **Execution Monitor** | Button | Open the [Execution Monitor](#Execution-Monitor) |
| **Settings** | Button | Open the [Settings](Settings#about-the-app) app |

### Manage Test Artifacts GUI

![image](https://user-images.githubusercontent.com/28795922/183586916-1e7237dc-12c6-464a-b569-241d24c6ecf8.png)

**Project panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Textbox | The identifier of the project |
| **Path** | Combobox | The local path to the project |
| **Ext App** | Textbox | The name of the external application associated with CoPilot |

**External Project panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Textbox | The identifier of the associated project within the external application |
| **Name** | Textbox | The name of the associated project within the external application |
| **Update** | Button | Update the associated project within the external application |

**<a name="testenvironmentspanel">Test Environments panel</a>**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Column | The identifier of the test environment |
| **<a name="testenvironmentsname">Name</a>** | Column | The name of the test environment |
| **<a name="testenvironmentsdescription">Description</a>** | Column | A description for the test environment |
| **<a name="testenvironmentscreate">Create</a>** | Button | Add the details of a test environment to CoPilot |
| **<a name="testenvironmentsupdate">Update</a>** | Button | Update the details of the selected test environment |
| **Archive** | Button | Archive (soft delete) the selected test environment from CoPilot |

**Iterations panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Column | The identifier of the iteration |
| **Name** | Column | The name of the iteration |
| **Description** | Column | A description for the iteration |
| **Create** | Button | Add the details of an iteration to CoPilot |
| **Update** | Button | Update the details of the selected iteration |
| **Archive** | Button | Archive (soft delete) the selected iteration from CoPilot |
| **Filter Name** | Textbox | Text to filter the list of iterations |
| **Filter** | Button | Filter the list of iterations based on **Filter Name** |

**Test Scripts panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Column | The identifier of the test script |
| **Name** | Column | The name of the test script |
| **Description** | Column | A description for the test script |
| **Import** | Button | Import (Add) the details of a test script to CoPilot |
| **Archive** | Button | Archive (soft delete) the selected test script from CoPilot |
| **Edit** | Button | Update the details of the selected test script |
| **Filter Name** | Textbox | Text to filter the list of test scripts |
| **Filter** | Button | Filter the list of test scripts based on **Filter Name** |

**Global Filters panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Archived** | Checkbox | If checked all panels (Test Environment, Iterations, Test Scripts) will display only archived entries |

### Manage Execution Groups GUI

![image](https://user-images.githubusercontent.com/28795922/183588691-1e7be46d-95e3-4389-bec2-db8b1a67c517.png)

**Project panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Textbox | The identifier of the project |
| **Path** | Combobox | The local path to the project |

**Filters panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Textbox | A (full or partial) execution group identifier to filter the list of execution groups |
| **Name** | Textbox | A (full or partial) execution group name to filter the list of execution groups |
| **Iteration** | Textbox | A (full or partial) iteration name to filter the list of execution groups |
| **Test Env** | Textbox | A (full or partial) test environment name to filter the list of execution groups |
| **Apply Filter** | Button | Filter the list of execution groups based on the filter criteria above |
| **Archived** | Checkbox | If checked the list of execution groups will display only archived entries |

**Execution Groups panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Column | The identifier of the execution group |
| **Name** | Column | The name of the execution group |
| **Iteration** | Column | The iteration assigned to the execution group |
| **Test Env** | Column | The test environment assigned to the execution group |
| **Start Date Time** | Column | The starting date and time of the last run of the execution group |
| **End Date Time** | Column | The ending date and time of the last run of the execution group |
| **Result** | Column | The test result of the last run of the execution group |

**Pre-Run panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Create** | Button | Create (add) the details of a new execution group to CoPilot |
| **Update** | Button | Update (edit) the details of the selected execution group |
| **Archive** | Button | Archive (soft delete) the selected execution group from CoPilot |
| **Copy** | Button | Copy the details of the selected execution group to a new execution group |
| **Refresh** | Button | Refresh the list of execution groups |
| **Deploy and Build Execution Group** | Button | Deploys the selected execution group to the assigned machines and builds the scripts (on those machines) for execution |

**Run panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Build Deploy and Run Execution Group** | Button | Builds the selected execution group (locally) for execution, then deploys this executable build to the assigned machines, and runs the execution group |
| **Deploy Build and Run Execution Group** | Button | Deploys the selected execution group to the assigned machines, builds the scripts remotely (on those machines) for execution, and runs the execution group |
| **Run Execution Group** | Button | Runs the execution group (assumes the scripts are already built on each machine in the execution group) |
| **Path** | Textbox | _Deprecated_ |
| **Change** | Button | _Deprecated_ |
| **Delete** | Button | _Deprecated_ |

**Post-Run panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Upload Results** | Button | Sends the last result for the selected execution group to the external test mgt tool |

#### Create Execution Group GUI

![image](https://user-images.githubusercontent.com/28795922/183589122-b4d3ab34-fe7d-4a83-951d-bf985602559c.png)

**Header (top) panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Project ID** | Textbox | The identifier of the project |
| **Project Path / Name** | Textbox | The local path of the project |
| **Exe Grp ID** | Textbox | The identifier of the execution group |
| **Exe Grp Path / Name** | Textbox | The name of the execution group |
| **Iteration ID** | Textbox | The identifier of the iteration |
| **Iteration Path / Name** | Textbox | The name of the iteration |
| **Iteration Select** | Button | Select the iteration (see xxx for managing iterations) |
| **Test Env ID** | Textbox | The identifier of the test environment |
| **Test Env Path / Name** | Textbox | The name of the test environment |
| **Test Env Select** | Button | Select the test environment (see xxx for managing iterations) |
| **Auto Stop Tests** | Checkbox | If checked then the execution group overall will abort (fail) should any script fail during the run |
| **Auto Archive Script Logs** | Checkbox | If checked then script logs will be automatically archived offline (to local disk) |
| **External Project ID | Textbox** | The identifier of the associated (test) project in the external test mgt tool |
| **External Project Path / Name** | Textbox | The name of the associated (test) project in the external test mgt tool |
| **External Plan ID | Textbox** | The identifier of the associated (test) plan in the external test mgt tool |
| **External Plan Path / Name** | Textbox | The name of the associated (test) plan in the external test mgt tool |
| **External Exe Rec / Run ID** | Textbox | The identifier of the associated execution record / (test) run in the external test mgt tool |
| **External Exe Rec / Run Path / Name** | Textbox | The name of the associated external execution record / (test) run in the external test mgt tool |
| **Auto Send Results** | Checkbox | If checked then the execution group will send the results of the tests to the external test mgt tool |
| **Device Notifications** | Checkbox | If checked then test result notifications will be sent a pre-configured device |

**Scripts panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Column | The identifier of the test script within the execution group |
| **Host Name** | Column | The name of the host assigned to run the test script |
| **Script ID** | Column | The identifier of the test script |
| **Script Name** | Column | The name of the test script |
| **Sel** | Column | The selector for running the test script |
| **Pre Run Delay** | Column | An optional delay (in mm:ss) prior to running the script |
| **State** | Column | The current state of the script in this run - ie. Not Run / In Progress / Failed / Passed |
| **Excl** | Column | Indicates if the script if excluded from the run |
| **Date** | Column | The date associated with the state of the script in this run |
| **EM Comment** | Column | _Deprecated_ |
| **Shared Folder 1** | Column | The UNC path assigned to the shared data folder during the run of this script |
| **Elev** | Column | Indicates if the script is run with elevated user access |

**Host Name panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Host Name** | Combobox | Select the name of the host (machine) to assign to the selected scripts in the Scripts panel (above) |

**Selectors panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Selector** | Combobox | Select the selector to assign to the selected scripts in the Scripts panel (above) |
| **CPU %** | Textbox | Assign the maximum (throttled) CPU the selected scripts can utilise when run |
| **Pre Run Delay** | Textbox | An optional pre run delay (in mm:ss) to assign to the selected scripts in the Scripts panel (above) |
| **Delete** | Button | Remove the existing pre run delay on the selected scripts in the Scripts panel (above) |

**Exclude panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Exclude** | Button | Toggle the selected scripts to be excluded / included in the run |

**EM Comment**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Edit** | Button | _Deprecated_ |

**Shared Folder 1**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Shared Folder 1** | Textbox | The UNC path of the shared folder to allocate to the selected scripts in the Scripts panel (above) |
| **Delete** | Button | Remove the shared folder from the selected scripts in the Scripts panel (above) |

**Elevate panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Elevate** | Button | Toggle the selected script(s) to be elevated / not elevated in the run |

**Footer (bottom) panel**

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Add** | Button | Add a script to the execution group |
| **Remove** | Button | Remove the selected script(s) from the execution group |
| **Script Log** | Button | Open the log(s) for the selected script(s) |
| **Video Log** | Button | _Deprecated_ |
| **Video Log Download** | Button | Download the video log for the selected script(s) |
| **RDP Video Log Upload** | Button | Upload the video log via current RDP connection (with local R drive device) |
| **Archive Logs** | Button | Archive (download) the logs for the selected script(s) from CoPilot |
| **Send Results** | Button | Send the latest results of the selected script(s) to the External Test Mgt Tool |

#### Update Execution Group GUI

![image](https://user-images.githubusercontent.com/28795922/183589427-96e593f8-af4d-48cf-b3af-bcc5016e8b3e.png)

See [Create Execution Group GUI](#create-execution-group-gui) above.


