# Getting Started

# User Interface

## Main GUI

![image](https://user-images.githubusercontent.com/28795922/183586692-808569d2-63bf-4ea0-801c-306b6846d685.png)

### Machines panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Column | The identifier of the host machine |
| **First Name** | Column | The label / nickname of the host machine |
| **Host Type** | Column | The type of host |
| **Name** | Column | The (computer) name of the host machine |
| **Last Boot Time** | Column | The last time the machine was booted |
| **Comment** | Column | A comment regarding this host machine |
| **Create** | Button | Add the details of an existing machine to CoPilot |
| **Update** | Button | Update the details of the selected machine |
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

## Manage Test Artifacts GUI

![image](https://user-images.githubusercontent.com/28795922/183586916-1e7237dc-12c6-464a-b569-241d24c6ecf8.png)

### Project panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Textbox | The identifier of the project |
| **Path** | Combobox | The local path to the project |
| **Ext App** | Textbox | The name of the external application associated with CoPilot |

### External Project panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Textbox | The identifier of the associated project within the external application |
| **Name** | Textbox | The name of the associated project within the external application |
| **Update** | Button | Update the associated project within the external application |

### Test Environments panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Column | The identifier of the test environment |
| **Name** | Column | The name of the test environment |
| **Description** | Column | A description for the test environment |
| **Create** | Button | Add the details of a test environment to CoPilot |
| **Update** | Button | Update the details of the selected test environment |
| **Archive** | Button | Archive (soft delete) the selected test environment from CoPilot |

### Iterations panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Column | The identifier of the iteration |
| **Name** | Column | The name of the iteration |
| **Description** | Column | A description for the iteration |
| **Create** | Button | Add the details of an iteration to CoPilot |
| **Update** | Button | Update the details of the selected iteration |
| **Archive** | Button | Archive (soft delete) the selected iteration from CoPilot |
| **Filter Name** | Textbox | Text to filter the list of iterations |
| **Filter** | Button | Filter the list of iterations based on **Filter Name** |

### Test Scripts panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Column | The identifier of the test script |
| **Name** | Column | The name of the test script |
| **Description** | Column | A description for the test script |
| **Import** | Button | Import (Add) the details of a test script to CoPilot |
| **Archive** | Button | Archive (soft delete) the selected test script from CoPilot |
| **Edit** | Button | Update the details of the selected test script |
| **Filter Name** | Textbox | Text to filter the list of test scripts |
| **Filter** | Button | Filter the list of test scripts based on **Filter Name** |

### Global Filters panel

| Widget | Type | Description |
| --- | --- | --- |
| **Archived** | Checkbox | If checked all panels (Test Environment, Iterations, Test Scripts) will display only archived entries |

## Manage Execution Groups GUI

![image](https://user-images.githubusercontent.com/28795922/183588691-1e7be46d-95e3-4389-bec2-db8b1a67c517.png)

### Project panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Textbox | The identifier of the project |
| **Path** | Combobox | The local path to the project |

### Filters panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Textbox | A (full or partial) execution group identifier to filter the list of execution groups |
| **Name** | Textbox | A (full or partial) execution group name to filter the list of execution groups |
| **Iteration** | Textbox | A (full or partial) iteration name to filter the list of execution groups |
| **Test Env** | Textbox | A (full or partial) test environment name to filter the list of execution groups |
| **Apply Filter** | Button | Filter the list of execution groups based on the filter criteria above |
| **Archived** | Checkbox | If checked the list of execution groups will display only archived entries |

### Execution Groups panel

| Widget | Type | Description |
| --- | --- | --- |
| **ID** | Column | The identifier of the execution group |
| **Name** | Column | The name of the execution group |
| **Iteration** | Column | The iteration assigned to the execution group |
| **Test Env** | Column | The test environment assigned to the execution group |
| **Start Date Time** | Column | The starting date and time of the last run of the execution group |
| **End Date Time** | Column | The ending date and time of the last run of the execution group |
| **Result** | Column | The test result of the last run of the execution group |

### Pre-Run panel

| Widget | Type | Description |
| --- | --- | --- |
| **Create** | Button | Create (add) the details of a new execution group to CoPilot |
| **Update** | Button | Update (edit) the details of the selected execution group |
| **Archive** | Button | Archive (soft delete) the selected execution group from CoPilot |
| **Copy** | Button | Copy the details of the selected execution group to a new execution group |
| **Refresh** | Button | Refresh the list of execution groups |
| **Deploy and Build Execution Group** | Button | Deploys the selected execution group to the assigned machines and builds the scripts (on those machines) for execution |

### Run panel

| Widget | Type | Description |
| --- | --- | --- |
| **Build Deploy and Run Execution Group** | Button | Builds the selected execution group (locally) for execution, then deploys this executable build to the assigned machines, and runs the execution group |
| **Deploy Build and Run Execution Group** | Button | Deploys the selected execution group to the assigned machines, builds the scripts remotely (on those machines) for execution, and runs the execution group |
| **Run Execution Group** | Button | Runs the execution group (assumes the scripts are already built on each machine in the execution group) |
| **Path** | Textbox | _Deprecated_ |
| **Change** | Button | _Deprecated_ |
| **Delete** | Button | _Deprecated_ |

### Post-Run panel

| Widget | Type | Description |
| --- | --- | --- |
| **Upload Results** | Button | Sends the last result for the selected execution group to the external test mgt tool |

### Create Execution Group GUI

![image](https://user-images.githubusercontent.com/28795922/183589122-b4d3ab34-fe7d-4a83-951d-bf985602559c.png)

### Header (top) panel

| Widget | Type | Description |
| --- | --- | --- |
| Project ID | Textbox | The identifier of the project |
| Project Path / Name | Textbox | The local path of the project |
| Exe Grp ID | Textbox | The identifier of the execution group |
| Exe Grp Path / Name | Textbox | The name of the execution group |
| Iteration ID | Textbox | The identifier of the iteration |
| Iteration Path / Name | Textbox | The name of the iteration |
| Iteration Select | Button | Select the iteration (see xxx for managing iterations) |
| Test Env ID | Textbox | The identifier of the test environment |
| Test Env Path / Name | Textbox | The name of the test environment |
| Test Env Select | Button | Select the test environment (see xxx for managing iterations) |

| Environment Name | Textbox | The name of the (test) environment |
| External Project ID | Textbox | The identifier of the external (test) project |
| External Project Name | Textbox | The name of the external (test) project |
| External Plan ID | Textbox | The identifier of the external (test) plan |
| External Plan Name | Textbox | The name of the external (test) plan |
| External Exe Rec / Run ID | Textbox | The identifier of the associated execution record / (test) run in the external test mgt tool |
| External Exe Rec / Run Name | Textbox | The name of the associated external execution record / (test) run in the external test mgt tool |
| Auto Send Results | Checkbox | When checked will send the results of the run to the external test mgt tool based on the external fields above |
| Auto Stop Tests | Checkbox | When checked will abort (fail) the entire run should any single script fail |
| Device Notification | Checkbox | When checked will send a notification of the results of the run to a given device (see xxx for more details) |

### Update Execution Group GUI

![image](https://user-images.githubusercontent.com/28795922/183589427-96e593f8-af4d-48cf-b3af-bcc5016e8b3e.png)



