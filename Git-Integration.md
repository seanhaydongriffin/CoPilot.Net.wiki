## Configuring CoPilot for Git

Git support in CoPilot is available from v0.5.

If you have a version of CoPilot prior to v0.5 then you need to upgrade first.  To do so visit the URL below, locate a release of v0.5 or greater, and download and run **CoPilot.DotNet.setup.exe** ...

https://github.com/seanhaydongriffin/CoPilot.Net/releases

Open the CoPilot **Settings** app.

In the Source Control panel change **Product** to **Git** then **URL** to the URL of your test automation repository in Github (ie. **https://github.com/<<organisation>>/test-automation.git**).

Set **Username** to your Github username.  Password needs to be set to a **Personal Access Token** from Github.  Login to your Github account in a browser.  Go to **Settings** (under your profile in Github) ...

![image](https://user-images.githubusercontent.com/28795922/175851104-f7bcac19-34b1-4775-a495-e9b3b327f107.png)

Go to **Developer Settings** and **Personal access tokens** ...

![image](https://user-images.githubusercontent.com/28795922/175851228-2af3a556-d353-43dc-95db-a05898035de8.png)

Create a new token for use with CoPilot.  Once created click **Configure SSO** and Authorise it's use in the Janison organisation.

Put this token into the **Password** field in the CoPilot Settings GUI.  The Settings GUI should now look something like this ...

![image](https://user-images.githubusercontent.com/28795922/175850914-e157947e-94aa-44ef-ad9d-15a6a87ff4a5.png)

This will instruct CoPilot (Automation Adapter) to use Git.  It will also remap the R drive to the Git default repo folder of **%USERPROFILE%\\source\\repos** (when you close / exit this Settings GUI) such that projects from Github will be used in the runs of execution groups.

Close the Settings app (to save the above changes).  R drive will be remapped to **%USERPROFILE%\\source\\repos**.

To verify CoPilot is now using Git open **Automation Adapter** (or close and reopen if already running).

![image](https://user-images.githubusercontent.com/28795922/175851627-4ae1f099-6773-4c4a-a219-a289c71ee6e5.png)

In the Automation Adapter GUI the following text should display ...

**source control "Git"**
