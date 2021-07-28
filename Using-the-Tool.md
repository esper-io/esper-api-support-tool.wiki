# Adding An Endpoint
Upon starting the tool for the first time you will see a prompt asking for information required to run the tool. 

The required information you will need to fill out the form is:
* Name: The name of the given endpoint, a label for the Endpoint entry
* API Host: The host name of the api url e.g., https://{endpoint-name}-api.esper.cloud/api
* Enterprise ID: The enterprise Id, you can find this by visiting the “API Key Management” section within the Esper Dashboard
* API Key: A generated API key, you can create a key by visiting the “API Key Management” section within the Esper Dashboard. Should be a Bearer token.
     * For more information on how to generate an API Key, please see our documentation.

After all fields have been populated, the “Add” button will be enabled. Clicking on the “Add” button will create a new Endpoint Entry that the user can select through the “Configurations” menu.

You should see a prompt appear informing you whether or not the Endpoint has been added or not.

You can also add other Endpoints by selecting the menu option under the “File” menu or by using the keyboard shortcut, CTRL + O.


# Removing An Endpoint
To remove an Endpoint, select and load the desired endpoint from the “Configurations” menu. You can then click on the button with the trashcan icon to the right of the “Loaded Configuration” label (Coming Soon). Alternatively, you click on the Loaded Configuration box once the Endpoint’s configuration has been loaded in. Then hit the DELETE keyboard key.

A prompt will appear asking you to confirm your decision. Clicking yes will proceed in the removal of the Endpoint.

An Endpoint can only be re-added once it has been deleted.

# User Management
To add, modify, or delete Users in bulk navigate to the File menu and select the "Manage Users" menu item. Alternatively, you can use the keyboard shortcut CTRL + U. 

NOTE: Please ensure that you are on the Endpoint that you want to manage Users for.

A prompt should appear. Please select the action you wish to perform from the dropdown: Add, Modify, or Delete.

If you don’t have a CSV ready, please click the Download button for a CSV file that you can fill in. Once the CSV file is ready, you can upload it by clicking the “Upload” button.
NOTE: You can use Group names or their IDs. If you wish for a User to have access to multiple Groups, please separate each group entry with a comma. For example, an entry might look like: 
"Best","Test","test@best.com","besttest","!@#$@%","Group Admin","Test,Lab,Hotel d' Vine"
The available roles to a user are:
Enterprise Admin
Group Admin
Group Viewer
Viewer
Depending on the action, the tool will read in the valid entries in the file and display them in the preview grid.Once you have confirmed that all the entries in the Preview match press the “Execute” button located in the lower-right corner of the prompt. You will be prompted to confirm your decision.

A progress bar prompt will appear, once finished that prompt will be replaced with a summary of results based off that action.

# Toolbar Icons
* The following are the available options present in the Toolbar.
* The leftmost icon is a shortcut to quit the application.
* The circular icon with a plus is a shortcut to Adding a New Endpoint.
* THe folder icon is a shortcut to opening a CSV file to populate the grids with saved device information. (Coming Soon)
* The floppy disk icon is a shortcut to save both Device and Network information.
* The right-facing arrow icon is a shortcut to Run the selected Action.
* The refresh icon will manually refresh the information in the grids.
* The command prompt styled icon is a shortcut to Running a Command.


# Setting Preferences
To set your preferences, you will need to open the Preference window by selecting the “Preferences” menu item under the Edit menu option. You can also use the keyboard shortcut, CTRL + SHIFT + P. You should see the following window appear.

* Enable Device Selection
     * Allows the user to specify what device in a group they want to take action on.
* API Request Limit
     * The maximum amount of devices the API should return data about. E.g. If set to 5, it will only return info about 5 devices, even when there are more devices in a Group.
* API Request Offset
     * If the limit is below the amount of devices in a group, you can change this to set what page of information you get back from the API.
     * Recommended: 0
* Command Timeout (seconds)
     * How long should we wait for a Command to finish before timing out.
     * Min value: 0
* Enable Grid Refresh
     * Allow for the fetching of data to update the information within the Grids. Only for datasets of 500 devices or less.
* Grid Refresh Rate (seconds)
     * How often the Grid information update should occur, in seconds.
* Fetch All Installed Applications (COMING SOON)
     * Fetch all applications that are installed on the device, including those that are hidden.
* Show Application’s Package Name(COMING SOON)
     * Display an Application’s package name (e.g., In the Grids Tag column, or in the Application Input)

Modify and available Preferences and click on the Apply button to set and save those preferences.
Obtain Device Information From a Group
Once a configuration has been loaded, you should be able to select a Group under the “Choose a Group” dropdown.

Once a Group is selected, you are ready to perform an action on that Group. To display device and network information select the “Show - Device Info & Network Security Report” under the “Action to apply” dropdown.

Once the Action has been selected, click on the Run button. Depending on the number of devices in the group selected, you shall see the information displayed in the two grids on the right-hand side shortly. A progress bar located on the bottom right of the application should help indicate when the action is completed.

NOTE: The Configuration menu option will be disabled when executing certain operations, in order to prevent network request errors. These operations include: the actions in the Action Input, the Device Grid Action(s), and running Commands (Coming Soon). The menu option will be e-enabled once the operation has been completed.

# Obtain Device Information From a Group
Once a configuration has been loaded, you should be able to select a Group under the “Choose a Group” dropdown.

Once a Group is selected, you are ready to perform an action on that Group. To display device and network information select the “Show - Device Info & Network Security Report” under the “Action to apply” dropdown.

Once the Action has been selected, click on the Run button. Depending on the number of devices in the group selected, you shall see the information displayed in the two grids on the right-hand side shortly. A progress bar located on the bottom right of the application should help indicate when the action is completed.

NOTE: The Configuration menu option will be disabled when executing certain operations, in order to prevent network request errors. These operations include: the actions in the Action Input, the Device Grid Action(s), and running Commands (Coming Soon). The menu option will be e-enabled once the operation has been completed.


# Obtain Device Information From a Single Device
Obtaining Device Information for a single device follows the same procedure as when obtaining information from a Group. However, this time after selecting your Group, you will want to choose a Device from the “Choose a Specific Device (Optional)” dropdown. The dropdown should show the devices that belong to the chosen group.

NOTE: If the specific device dropdown is not selectable, you may have disabled the option to use specific devices. Check the Preferences pane and enable it if that is the case.
Obtain Device Information From External CSV File
If you have saved the Device Information, see the “Saving Device Information” section for details, from a previous run you can upload that data into the API Support Tool. 

To do this you will first need to make sure you have loaded a Configuration, see the “Loading the Configuration” section for details. 

NOTE: In order to apply an action for a device or a group you will need to select the appropriate Configuration, you cannot use another Configuration to apply an action to devices that don’t belong within that Enterprise’s Configuration. 

After a Configuration has been loaded, and selected, you will need to click on the File Menu and select the “Open Device CSV” menu item. You can also use the keyboard shortcut, CTRL + D. Then you will need to select your file.

You should see the Device Information Grid populate with the data from the CSV, assuming the file was valid in the first place. From there you can edit and apply actions to the listed devices.


# Obtain Device Information From External CSV File
If you have saved the Device Information, see the “Saving Device Information” section for details, from a previous run you can upload that data into the API Support Tool. 

To do this you will first need to make sure you have loaded a Configuration, see the “Loading the Configuration” section for details. 

NOTE: In order to apply an action for a device or a group you will need to select the appropriate Configuration, you cannot use another Configuration to apply an action to devices that don’t belong within that Enterprise’s Configuration. 

After a Configuration has been loaded, and selected, you will need to click on the File Menu and select the “Open Device CSV” menu item. You can also use the keyboard shortcut, CTRL + D. Then you will need to select your file.

You should see the Device Information Grid populate with the data from the CSV, assuming the file was valid in the first place. From there you can edit and apply actions to the listed devices.


# Saving Device and Network Information
Once the Device Information grid has been populated, you can save the information by selecting “Save Device and Network Info” from the File menu. You can also use the shortcut CTRL+S.

# Grid Searching
To search information within the two grids, first click on the Search input text field in the right-hand side of the toolbar.

Type in your query and then press the ENTER key to start the search. The rows that have a value that matches the submitted query will be highlighted with a yellow color.

To remove the highlights by clicking on the clear button in the Search input field (the circular icon with an “X” in the image above).


# Modifying Aliases and Tags
To give or modify an alias and or tags for a Device, you first must have loaded Device Information populated into the Device Information grid. One way to do this is to follow the steps provided in the “ Obtain Device Information From a Group” section.

NOTE: Modifying an alias will only be applied when the device is in an online state. If it is offline a command will be issued, for next time it comes online unless the command(s) expires beforehand.

Once the information has been loaded you can find a device you wish to provide or modify an Alias for within the grid. Under the Alias column you can fill in the cell with the Alias you wish to use for a particular device, listed in that row.

If you do not see the column, please check to see that the visibility of the column has been disabled by checking under the View menu and looking for the “Show Alias” menu item.

For tags you can edit the cell in the “Tags” column for a particular device. Each tag should be comma separated. Tags will be processed as comma separated entries. To include a comma within a tag, please surround the tag with double quotations.

You can enter each tag as follows:
* 1,2,3,”4,5”,”testers’”
* [1,2,3,”4,5”,”testers’”]
* [‘1’,’2’,’3’,”4,5”,”testers’”]
* [‘1’, 2,’3’, “4,5”,”testers’”]
* [‘1’, 2,’3’, “4,5”,”testers’”]

These will be processed as individual tags: 
* 1
* 2
* 3
* 4,5
* testers’

NOTE: Tags will be stripped of excess whitespace.

Rows that have their Tag or Alias cells modified will be highlighted in a light blue color, until the modification is reverted or the change has been pushed.

Once you have entered all aliases  and or tags to each device you want modified, we will need to apply those changes. To do this select “Action - > Set Device Alias & Tags” in the “Device Grid Actions” dropdown.

Once that action has been selected, click on the run button. On the first device action you should see a confirmation prompt like the one below.

Applying a Device Grid Action will attempt to apply the desired action to the devices listed within the grid. Group or Device choices should not have any effect. Press “OK” to continue the action.

Once the action has begun to run you can monitor the progress through the progress bar on the bottom right. 

NOTE: You will need to be on the same endpoint configuration that hosts those devices in order to apply changes.

The Device grid will update to show the tags that the device has been modified with and also highlight any device’s row should an action have failed on that device, in this case the rows will be highlighted in a red color, or the action’s status is uncertain in its completion, where the row will be highlighted in an orange color.


# Setting Kiosk Mode
To set a group or device to Kiosk Mode you will need to begin by selecting a Group and or device from the respective dropdown lists and select the “Action -> Set Kiosk Mode” from the action’s dropdown.

Then you will need to select an application to set as the main Kiosk from the “Application for Kiosk Mode” dropdown and then select the run button.

NOTE: If you have chosen a specific device, the application dropdown will show the applications that can be set on that device. Please make sure that the application you wish to set is installed on all devices in a Group before trying to set it to as the Kiosk app.

After the action has been completed, you should see a prompt alerting you to check the Esper Console for details on the progress of the Set Kiosk Command. You can also reload the Device Information Grid at a later point in time to check Mode each device is on.


# Setting Multi-App Mode
To set a group or device to Multi-App Mode you will need to select a Group, and or device, from their respective dropdown lists and then select the “Action -> Set Multi-App Mode” from the action dropdown list.

From there you can select the Run Button to apply the action. You should see a Progress Check prompt, similar to the one shown in the “Setting Kiosk Mode” section, once the action has been started. You can also reload the Device Information Grid at a later point in time to check Mode each device is on.


# Clear App Data
To clear a specific application’s data you will need to select a Group, and or device, from their respective dropdown lists and then select the “Action  -> Clear App Data” from the action dropdown list.

Once the action has been selected, the “Application” dropdown list will be enabled. Select an application from the dropdown.

After the action has been completed you will see a prompt appear alerting you that attempts to send the command has finished. The prompt will also inform you to check the status of the command in the event feed of the device(s).


# Running Commands
To run a command you must select a Group in the “Choose a Group” dropdown. You also have an option to run the command on a specific device within the chosen group as well. To do this select a device from the “Choose a specific device (optional)” dropdown.

In the Menu bar select “Run”, then the “Execute Command” menu item. You can also use the keyboard shortcut CTRL+SHIFT+C. You should see the following popup.

Select the type of Command you want to run. The currently available Commands are: 
* REBOOT
* UPDATE_HEARTBEAT
* UPDATE_DEVICE_CONFIG
* SET_NEW_POLICY
* ADD_WIFI_AP
* REMOVE_WIFI_AP
* SET_KIOSK_APP
* SET_DEVICE_LOCKDOWN_STATE
* SET_APP_STATE
* WIPE
* UPDATE_LATEST_DPC

Then if necessary fill in the JSON input into the text input box. Once you have filled in the necessary information, click on the “OK” button. You will be prompted to confirm the command you want to run, if the input looks correct, click the “OK” button once again.

You will be prompted with a dialog to check the Esper Console for detailed information on the command you executed.

NOTE: If the command you want to execute does not require any extra JSON, leave the JSON input as the default value, “{}”.

# Common Commands
## Setting Browser Restrictions
To set browser restrictions, for Google Chrome, you will need to use the command type UPDATE_DEVICE_CONFIG when trying to run a command.

The following JSON shows the configuration to set the browser restrictions and some other options you can set on the browser. Example JSON:

{
	"managedAppConfigurations": {
		"com.android.chrome": {
			"URLBlacklist": [
				"https://www.omegle.com/",
				"Facebook.com",
				"instagram.com"
			],
			"URLWhitelist": [
				"*"
			],
			"IncognitoModeAvailability": "1",
			"ForceGoogleSafeSearch": "true",
			"HomepageLocation": "https://esper.io"
		}
	}
}

# Cloning Templates Between Two Endpoints
In order to clone a template from the source endpoint to the destination endpoint, you will need to add both configurations to the Authentication CSV.

To start the cloning process, select the “Run” menu and then click on the “Clone Template” menu item. Alternatively, you can use the keyboard shortcut, CTRL + SHIFT + T

The following prompt will appear. Select the two endpoints using the Source Endpoint and Destination Endpoint choice selectors.

Once a Source Endpoint has been selected, templates will be loaded into the left pane under the Source Template section. Once a particular template has been selected, that template’s information will be populated in the right-hand pane of the same section.

Once you have confirmed which template you want to clone and its destination, the Clone button should be enabled. Click that to start the Cloning process. 

The Support Tool will attempt to go through the Source Template and prepare it to be cloned to its destination. This includes downloading any applications that may be missing from the destination endpoint and uploading them. Once that has been completed, a prompt will appear, unless disabled previously, to notify the user of any missing applications, should that application’s download or upload have failed.

Clicking the OK button will continue the cloning process, where it will then download any wallpapers from the source template and then upload them to the destination endpoint and then upload the converted source template to the destination endpoint.

Once the template’s upload request has finished a prompt will appear notifying the User whether or not the upload has failed or succeeded.

# Remove Non-Whitelisted Access Points

To remove saved networks, except for a select few, you can select the “Remote Non-Whitelisted Wifi Access Point” action from the “Select Action” dropdown and the Group and or Devices you wish to apply the action on.

You will be prompted to enter the SSIDs of the networks you don’t wish to be removed from the device, if present. If you want to whitelist multiple networks, please separate each SSID with a comma.

Once you finish listing the networks you want whitelisted, press the OK button. You should then be greeted with a prompt asking for confirmation of your decision.

If the list looks valid and you wish to proceed press the OK button. The action should run and once finished you should see a prompt that displays the last known statuses for the issued commands.

# Managing Groups
Start off by opening the Run menu, then look under the Group submenu. Click on the “Manage Groups” option.

## Managing a Single Group
If not already, click on the Single tab. A list of groups should be displayed in a tree layout. Below the tree list, there are three actions you can apply to a selected Group.

* Add - Add a Subgroup
* Rename - Rename the Group
* Delete - Delete the Group (Only available if it has no child groups)

When you apply Add or Rename you will be prompted to type in the new name for the Group/Subgroup.

## Managing Many Groups
If not already, click on the Bulk tab. You can upload a CSV file to edit many groups at one time. The data within that CSV will be presented in the grid. Which you can then further edit, if need be.

The CSV will need three fields at most:

* Group Name - The name of the Group you want to apply the change or the name of the group you want to create.
* Parent Group Identifier - The name or Id of the Parent Group
* New Group Name - The new name you wish to rename the group to. Only required for the Rename action.

**NOTE:** If there are multiple groups with the same name on your endpoint, the chosen action may not affect the correct group. We will apply the action on the first match. To avoid this you can try using the Group Id as the identifier for the Parent Group instead of its name. 

# Move Device(s)
To change the Group a device belongs to, select the Group and then the Device(s) from the selection prompts, as if you were generating a report for a select few devices.

Then either select the “Action - > Move Device to new Group” option under the Action dropdown and click the Run button or navigate to the Group submenu under the Run Menu and select the “Move Device(s)” option.

A familiar prompt should appear, it should look like the Group Selection prompt. Find and select the Group you wish to move the device to and select the OK button.

A message prompt should appear alerting you of the results of the action.