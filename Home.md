Welcome to the esper-api-support-tool wiki!

The Esper API Support Tool makes use of Esper’s API to programmatically take control and monitor your Enterprise’s Android-based Dedicated Devices providing features that may not currently available on the Esper Console Dashboard.

OS: Mac, Windows

[Terms and Conditions](https://github.com/esper-io/esper-api-support-tool/wiki/Terms-and-Conditions)

| Table of Contents |
|------|
|[Tool Preparation](https://github.com/esper-io/esper-api-support-tool/wiki/Tool-Preparation)|
|[Code Enviroment](https://github.com/esper-io/esper-api-support-tool/wiki/Tool-Preparation#code-environment)
|------|
|[Using the Tool](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool)|
|[Adding An Tenant](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#adding-a-tenant)|
|[Removing An Tenant](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#removing-a-tenant)|
|[Switching Tenants](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#switching-tenants)|
|[Toolbar Icons](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#toolbar-icons)|
|[Setting Preferences](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#setting-preferences)|
|[Device Report Generation](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#device-report-generation)|
|[Group Selection](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#group-selection)|
|[Selecting Specific Device(s)](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#selecting-specific-devices)|
|[Obtaining Device Information](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#obtaining-device-information)|
|[Performing Actions on Devices in Grid](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#performing-actions-on-devices-in-grid)|
|[Uploading Device Information](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#uploading-device-information)|
|[Modifying Aliases and Tags](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#modifying-aliases-and-tags)|
|[Set App State for All Apps on Device](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#set-app-state-for-all-apps-on-device)|
|[Move a Devices From an Uploaded Device Information CSV File](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#move-a-devices-from-an-uploaded-device-information-csv-file)|
|[App Installation](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#app-installation)|
|[App Uninstallation](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#app-uninstallation)|
|[Applying an Action to Targets](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#applying-an-action-to-targets)|
|[Setting Device Mode](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#setting-device-mode)|
|[Clear App Data](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#clear-app-data)|
|[Set App State for Particular App](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#set-app-state-for-particular-app)|
|[Remove Non-Whitelisted Access Points](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#remove-non-whitelisted-access-points)|
|[Running Commands](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#running-commands)|
|[Move a Selection of Devices](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#move-a-selection-of-devices)|
|[Install An Application](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#install-an-application)|
|[Uninstall An Application](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#uninstall-an-application)|
|[Grid Operations](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#grid-operations)|
|[Toggle Column Visibility](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#toggle-column-visibility)|
|[Searching](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#searching)|
|[Sorting](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#sorting)|
|[Cloning & Conversion](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#cloning--conversion)|
|[Cloning Templates Between Two Tenants](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#cloning-templates-between-two-tenants)|
|[Cloning Blueprint Between Tenants](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#cloning-blueprint-between-tenants)|
|[Converting Template to Blueprint](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#converting-template-to-blueprint)|
|[Collections](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#collections)|
|[EQL Search](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#eql-search)|
|[Collection Actions](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#collection-actions)|
|[Manage Groups](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#managing-groups)|
|[Managing a Single Group](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#managing-a-single-group)|
|[Managing Many Groups](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#managing-many-groups)|
|[Obtain a Report of Groups](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#obtain-a-report-of-groups)|
|[Managing Users](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#managing-users)|
|[Manage Users](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#manage-users)|
|[Obtain a Report of User Accounts](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#obtain-a-report-of-user-accounts)|
|[Get Installed Devices](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#get-installed-devices)|
|[Push New App to Blueprint](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#push-new-app-to-blueprint)|
|[Upload An Enterprise Application](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#upload-an-enterprise-application)|
|[Geofence Creation](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#geofence-creation)|
|[Scheduling A Report](https://github.com/esper-io/esper-api-support-tool/wiki/Using-the-Tool#scheduling-a-report)|
|------|
|[Keyboard Shortcut](https://github.com/esper-io/esper-api-support-tool/wiki/Keyboard-Shortcuts)|
|------|
|[Tool Support](https://github.com/esper-io/esper-api-support-tool/wiki/Tool-Support)|
