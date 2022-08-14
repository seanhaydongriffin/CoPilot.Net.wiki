> **Note**
> If you already have all your machines and artifacts defined (including execution groups) then skip this page.

## Defining Your Machines

Use the [Machines Panel](CoPilot#mainmachinespanel) to add the definitions of actual virtual or physical machines / computers (ie. Azure or Hyper-V VMs) on your network.  See [How to create and update Machines](CoPilot#how-to-create-and-update-machines) for more details.

These will later be linked to test scripts withing execution groups for the purposes of running them against these machines.

## Defining Your Projects

Defining a new project in CoPilot is an administration level activity.  Therefore this must be performed as either a root or DB Admin user in the MySQL DB itself.

Open **MySQL Workbench** and open the **DB**.

From the **Server** menu click **Data Import**.

Select **Import from Self-Contained File** and provide the path to [blank_release_1_se_project_StructureDump.sql](../blob/main/blank_release_1_se_project_StructureDump.sql) (this file will exist in your CoPilot installation folder). Set the **New** button next to **Default Target Schema** and provide the name of a new schema to represent your project.

The schema name should consist of only alphanumeric characters, underscores, no spaces, and all lower case, and exclude the prefix of "local".

For example, if your project name is **local ABC Release 1 Se project** then the associated schema name you should enter is **abc_release_1_se_project**.

Then click **Start Import**.

![image](https://user-images.githubusercontent.com/28795922/184494280-5457ef92-3bdf-4d11-820c-4d10a3e81b6e.png)

In the **Navigator - Schemas** panel click the **Refresh** button and the schema of this name should be displayed.

Open a new **SQL tab** and **Execute** the following statement...

```sql
SELECT * FROM control_automation_machine.project;
```

In a new record enter the following values...

| Field Name | Value |
| --- | --- |
| **schema_name** | the name of the schema you created above |
| **path** | the path to the automation project |
| **external_app** | the name of the external test management app (ie. **TestRail**, **RQM**), otherwise **null** |
| **external_id** | the identifier of the associated project in the external test management app, otherwise **null** |
| **external_name** | the name of the associated project in the external test management app, otherwise **null** |
| **archived** | **0** |
| **webhook_url** | the URL of a webhook (see xxx for more details), otherwise **null** |
| **run_reports_url** | the URL of a confluence page for reporting (see xxx for more details), otherwise **null** |

Click **Apply** to commit this new record.  The following is an example ...

![image](https://user-images.githubusercontent.com/28795922/184495328-d8cbf37f-aea2-4502-9813-f69743df02bd.png)

The new project is now defined in CoPilot DB.

To confirm the new project exists in Copilot, return to the CoPilot app, open the [Manage Test Artifacts](CoPilot#managetestartifacts) GUI, and select the new **Project** based on the **Path** you entered above.  The following is the example of **ABC Release 1 Se project** created above ...

![image](https://user-images.githubusercontent.com/28795922/184496202-539a0395-8260-42ca-9e90-6e2643dcdc7d.png)

## Defining Your Environments

In the [Manage Test Artifacts](CoPilot#managetestartifacts) GUI use the [Test Environments Panel](CoPilot#testenvironmentspanel) to add the definitions of actual environments you use for testing.  See [How to create and update Test Environments](CoPilot#how-to-create-and-update-test-environments) for more details.

These will later be linked to execution groups for the purposes of running test scripts against these environments.

## Defining Your Iterations


## Defining Your Scripts


## Creating Your Execution Groups

