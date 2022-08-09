# Getting Started

# User Interface

## Main GUI

![image](https://user-images.githubusercontent.com/28795922/183589927-5dc8e10d-80a0-42ef-8b9c-0563b3fce24e.png)

### Header (top) panel

| Widget | Description |
| --- | --- |
| Project ID | The identifier of the project |
| Project Schema | The name of the schema for the project |
| Exe Group ID | The identifier of the execution group |
| Exe Group Name | The name of the execution group |
| Iteration Name | The name of the iteration |
| Environment Name | The name of the (test) environment |
| External Project ID | The identifier of the external (test) project |
| External Project Name | The name of the external (test) project |
| External Plan ID | The identifier of the external (test) plan |
| External Plan Name | The name of the external (test) plan |
| External Exe Rec / Run ID | The identifier of the associated execution record / (test) run in the external test mgt tool |
| External Exe Rec / Run Name | The name of the associated external execution record / (test) run in the external test mgt tool |
| Auto Send Results | When checked will send the results of the run to the external test mgt tool based on the external fields above |
| Auto Stop Tests | When checked will abort (fail) the entire run should any single script fail |
| Device Notification | When checked will send a notification of the results of the run to a given device (see xxx for more details) |

### Scripts panel

| Widget | Description |
| --- | --- |
| ID (column) | The identifier of the script within the execution group |
| Host Name (column) | The name of the host assigned to run the script |
| Script ID (column) | The identifier of the script |
| Script Name (column) | The full (qualified) name of the script |
| Sel (column) | the selector |
| Pre Run Delay (column) | an optional delay (in mm:ss) prior to running the script |
| State (column) | The current state of the script in this run - ie. Not Run / In Progress / Failed / Passed |
| Excl (column) | Indicates if the script if excluded from the run |
| Date (column) | The date associated with the state of the script in this run |

### Overall panel

| Widget | Description |
| --- | --- |
| Status | The current status of the run overall |
| Progress | The percentage of the run completed so far |

### Script State panel

| Widget | Description |
| --- | --- |
| Status | The current status of the run overall |
| Not Run | Change the state of the selected script(s) to Not Run |
| Passed | Change the state of the selected script(s) to Passed |
| Failed | Change the state of the selected script(s) to Failed |
| Excluded | Change the state of the selected script(s) to Excluded |

