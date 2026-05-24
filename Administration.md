# Admin app
For administrative purposes, there is separate app called *admin.pyw*. This app allows administrators to scan available commands, create and edit device database and create custom command database. To run the administrative micoto app, run `py admin.pyw` in terminal or double click on the file.

Window simular to user app should open. There will be more options on the top.\
<img width="339" alt="Opened admin app" src="https://github.com/user-attachments/assets/a515c419-b12f-4b96-9936-ec82c008929a" />\
After clicking on *Admin* button, dropdown menu is revealed with available administrative tools.\
<img width="215" alt="Administrative options shown" src="https://github.com/user-attachments/assets/37f8ed9d-fe6f-498e-b931-3e75f8e69242" />

## Create new device db
This option allows you to create new database of devices. Adding and deleting of devices is done by respective buttons after choosing the right database is choosen.

## Command map
After clicking this option, a window will appear in which you need to select the command database for editing. After confirmation, a new *tree view* window will open with the available command tree structure.

<img width="830" alt="Command treeview window" src="https://github.com/user-attachments/assets/fa1277d6-7292-41b1-9519-0ca5c9293642" />

> [!NOTE]
> Note that displayed command tree is dependent on chosen source file.

By "checking" an item closer to the root also selects each branch that connects to it, using all available commands.


After selecting all desired commands, command database can be exported by clicking *Save as* button and entering database name.

## Command scan
Before clicking this button, you should select one device to scan available comands from. After clicking this button, please enter name of command databse in which all available commands will be saved.

> [!IMPORTANT]
> Scan in done in the background. It will not stop even if you close the admin app.

> [!CAUTION]
> If already existing database is selected, new content is added to this database. It is recommended to delete the existing database beforehand or create new database and rename it afterwords if needed.
