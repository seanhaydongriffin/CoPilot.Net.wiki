# About the app

The **Run Execution Group** app is a program that runs a single execution group from CoPilot.

# How to run the app

The app can be initiated from either CoPilot itself or the CLI.

## Running the app from CoPilot

From the **Manage Execution Groups** GUI in CoPilot select a single execution group you wish to run.

Click one of the following three buttons in the Run panel according to how you want to run the execution group.

<table align="center">
    <tr>
        <td align="center" width="10%"><img src="https://user-images.githubusercontent.com/28795922/184266742-35802f31-406b-4a91-b8ff-391e24ffe558.png"></td>
        <td align="left" width="90%">Click the <b>Build Deploy and Run Execution Group</b> button to first build the project locally, then deploy the build to the slave machines via robust file copy over UNC (\\hostname\shared folder) and then begin running the execution group</td>
    </tr>
    <tr>
        <td align="center" width="10%"><img src="https://user-images.githubusercontent.com/28795922/184266880-55b53c0d-49fb-4439-b290-dd4457044072.png"></td>
        <td align="left" width="90%">Click the <b>Deploy Build and Run Execution Group</b> button to first deploy the project to the slave machines via source control, then build the project remotely on each slave machine and then begin running the execution group</td>
    </tr>
    <tr>
        <td align="center" width="10%"><img src="https://user-images.githubusercontent.com/28795922/184266919-e8afcd79-4302-4996-b67d-837c7cc8aca4.png"></td>
        <td align="left" width="90%">Click the <b>Run Execution Group</b> button to begin running the execution group (using whatever build of the project already exists on the slave machines)</td>
    </tr>
</table>

## Running the app from CLI



# User Interface

## Main GUI

![image](https://user-images.githubusercontent.com/28795922/183589927-5dc8e10d-80a0-42ef-8b9c-0563b3fce24e.png)

### Header (top) panel

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Project ID** | Textbox | The identifier of the project |
| **Project Schema** | Textbox | The name of the schema for the project |
| **Exe Group ID** | Textbox | The identifier of the execution group |
| **Exe Group Name** | Textbox | The name of the execution group |
| **Iteration Name** | Textbox | The name of the iteration |
| **Environment Name** | Textbox | The name of the (test) environment |
| **External Project ID** | Textbox | The identifier of the external (test) project |
| **External Project Name** | Textbox | The name of the external (test) project |
| **External Plan ID** | Textbox | The identifier of the external (test) plan |
| **External Plan Name** | Textbox | The name of the external (test) plan |
| **External Exe Rec / Run ID** | Textbox | The identifier of the associated execution record / (test) run in the external test mgt tool |
| **External Exe Rec / Run Name** | Textbox | The name of the associated external execution record / (test) run in the external test mgt tool |
| **Auto Send Results** | Checkbox | When checked will send the results of the run to the external test mgt tool based on the external fields above |
| **Auto Stop Tests** | Checkbox | When checked will abort (fail) the entire run should any single script fail |
| **Device Notification** | Checkbox | When checked will send a notification of the results of the run to a given device (see xxx for more details) |

### Scripts panel

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **ID** | Column | The identifier of the script within the execution group |
| **Host Name** | Column | The name of the host assigned to run the script |
| **Script ID** | Column | The identifier of the script |
| **Script Name** | Column | The full (qualified) name of the script |
| **Sel** | Column | the selector |
| **Pre Run Delay** | Column | an optional delay (in mm:ss) prior to running the script |
| **State** | Column | The current state of the script in this run - ie. Not Run / In Progress / Failed / Passed |
| **Excl** | Column | Indicates if the script if excluded from the run |
| **Date** | Column | The date associated with the state of the script in this run |

### Overall panel

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Status** | Textbox | The current status of the run overall |
| **Progress** | Progress Bar | The percentage of the run completed so far |

### Script State panel

| Widget &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Type | Description |
| :--- | :--- | :--- |
| **Not Run** | Button | Change the state of the selected script(s) to Not Run |
| **Passed** | Button | Change the state of the selected script(s) to Passed |
| **Failed** | Button | Change the state of the selected script(s) to Failed |
| **Excluded** | Button | Change the state of the selected script(s) to Excluded |

# Troubleshooting

If you find issues in a test run (ie. the app runs a script but the target machine does not respond) then the app logs can help investigate the problem.

A log is captured in realtime when the app is run.  Logs are stored in the same folder as the CoPilot app.  The log file will have the following name convention:

**RunExecutionGroup-P\<project id>-EG\<execution group id>.log**

<table align="center">
    <tr>
        <td align="left">&lt;project id&gt;</td>
        <td align="left">is the identifier of the project</td>
    </tr>
    <tr>
        <td align="left">&lt;execution group id&gt;</td>
        <td align="left">is the identifier of the execution group within that project</td>
    </tr>
</table>  

The log comprises of messages with date time stamps.

Any message containing **UPDATE machine SET run_ids** is an instruction to the CoPilot DB for a machine to run a script.

Take the following example:

```csharp
DBConnect.Update("UPDATE machine SET run_ids = '[{"p":"18","eg":"398","egFst":1,"egs":14869,"egsDel":""}]', run_auto_archive_script_logs = 0 WHERE host_name = 'azureauto57';"
```

The JSON string above can be read as follows.

<table align="center">
    <tr>
        <td align="left">p</td>
        <td align="left">is the identifier of the project containing the script to run</td>
    </tr>
    <tr>
        <td align="left">eg</td>
        <td align="left">is the identifier of the execution group containing the script to run</td>
    </tr>
    <tr>
        <td align="left">egFst</td>
        <td align="left">is this the first script run in the execution group (I think) - not important</td>
    </tr>
    <tr>
        <td align="left">egs</td>
        <td align="left">execution group script ID (of the script to run)</td>
    </tr>
    <tr>
        <td align="left">egsDel</td>
        <td align="left">post run delay (of the script to run)</td>
    </tr>
</table>

The example above therefore means ... instruct machine named **azureauto57** to run the script with ID **14869** from the execution group **398** of project **18**.  All these IDs can be found in the associated Execution Group GUI in Copilot.

Subsequently the Adapter app running on the machine (in the message above) should then log a message that it has received this JSON string.  See xxx for more detail.