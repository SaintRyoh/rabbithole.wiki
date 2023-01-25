## Overview:
Project RHXP is a graphical user interface (GUI) for the rabbithole window manager, which allows users to easily switch between workspaces and organize their windows. The application will communicate with the window manager via a command line interface (rhxp-cli) and will be written in Python using the QT library.

![rhxp drawio](https://user-images.githubusercontent.com/14931827/214705790-97cb1b72-571c-4a67-8cbc-841afc219d57.png)


## Functionality:

Switch between workspaces: Users will be able to switch between different workspaces, which are similar to virtual desktops in Windows and MacOS.
Rename workspaces: Users will be able to change the name of a workspace to better reflect its contents.
Remove workspaces: Users will be able to remove a workspace if they no longer need it.
Create workspaces: Users will be able to create new workspaces as needed.
Switch tags: Users will be able to switch between different tags, which are used to group windows together.
Create tags: Users will be able to create new tags to group windows together.
Rename tags: Users will be able to change the name of a tag to better reflect its contents.
Reorder tags: Users will be able to change the order of tags within a workspace.
Remove tags: Users will be able to remove a tag if they no longer need it.
Move tags into a global workspace: Users will be able to move a tag to a global workspace, which will be accessible from all workspaces.
Activate multiple tags at once: Users will be able to activate multiple tags at the same time.
Select from a pool of tags for each screen: Users will be able to assign a tag to a specific screen, but a tag can only be assigned to one screen at a time.
Move clients between tags: Users will be able to move windows between different tags.
## Recommended Features:

Save and load workspace configurations: Users will be able to save their current workspace configuration and load it later, making it easy to switch between different setups.
Keyboard shortcuts: Users will be able to use keyboard shortcuts to quickly switch between workspaces and tags.
Notification when a new window is opened: Users will be notified when a new window is opened, giving them the option to quickly assign it to a tag.
Option to automatically assign new windows to a tag: Users will be able to configure the application to automatically assign new windows to a specific tag.
Option to lock a tag: Users will be able to lock a tag, preventing any windows from being added or removed.
Option to hide a tag: Users will be able to hide a tag, making it invisible to the user.
Option to set a background image for a tag: Users will be able to set a background image for a tag, making it easy to visually identify it.
Option to set a color for a tag: Users will be able to set a color for a tag, making it easy to visually identify it.
Option to set a icon for a tag: Users will be able to set a icon for a tag, making it easy to visually identify it.
## User Interface:
The user interface will be a simple and intuitive menu that allows users to easily switch between workspaces and tags. The menu will display the current workspace and all available workspaces, as well as the tags within each workspace. Users will be able to access the menu through a keyboard shortcut or by clicking on a system tray icon. The interface will be designed to be minimalistic and easy to use.

## Implementation:
The application will be written in Python using the QT library, which provides a wide range of tools for creating user interfaces and allows for easy communication with the rhxp-cli command line interface. The application will also make use of other libraries such as PyQt5 for GUI elements and subprocess for running rhxp-cli commands.

A main class will be created to handle all the functionality and communication with rhxp-cli. It will have methods for creating, renaming, removing and switching workspaces, as well as methods for creating, renaming, reordering, removing and switching tags. These methods will make use of the subprocess library to run the relevant rhxp-cli commands.

The GUI will be created using QT Designer, a tool for designing user interfaces in QT. The interface will consist of a main menu with buttons for switching workspaces, a list view displaying all available workspaces, and a tab widget for displaying the tags within a selected workspace. The interface will also include buttons for creating, renaming, and removing workspaces, as well as buttons for creating, renaming, reordering, and removing tags.

Overall, the design and implementation of Project RHXP will be focused on providing a simple and intuitive solution for managing windows and workspaces, making it easy for users to switch between different setups and stay organized while working on multiple projects.

## User Stories for Project RHXP:
* As a user, I want to be able to switch between workspaces easily, so that I can access different projects without having to manually organize my windows.
* As a user, I want to be able to rename workspaces, so that I can give them more meaningful names that reflect their contents.
* As a user, I want to be able to remove workspaces, so that I can get rid of ones that I no longer need.
* As a user, I want to be able to create new workspaces, so that I can have multiple environments for different projects.
* As a user, I want to be able to switch between tags easily, so that I can organize my windows into different groups.
* As a user, I want to be able to create new tags, so that I can group windows together as needed.
* As a user, I want to be able to rename tags, so that I can give them more meaningful names that reflect their contents.
* As a user, I want to be able to reorder tags, so that I can change the order of the groups within a workspace.
* As a user, I want to be able to remove tags, so that I can get rid of ones that I no longer need.
* As a user, I want to be able to move tags into a global workspace, so that I can access them from all workspaces.
* As a user, I want to be able to activate multiple tags at once, so that I can have multiple groups of windows visible at the same time.
* As a user, I want to be able to assign a tag to a specific screen, but a tag can only be assigned to one screen at a time, so that I can organize my windows according to the screen.
* As a user, I want to be able to move windows between different tags, so that I can change their group association.
* As a user, I want to be able to save and load my workspace configurations, so that I can easily switch between different setups.
* As a user, I want to be able to use keyboard shortcuts to quickly switch between workspaces and tags, so that I can navigate quickly and efficiently.
* As a user, I want to be notified when a new window is opened, giving them the option to quickly assign it to a tag, so that I can stay organized and on top of my open windows.
* As a user, I want to be able to configure the application to automatically assign new windows to a specific tag, so that I can stay organized without having to manually assign every window.
* As a user, I want to be able to lock a tag, preventing any windows from being added or removed, so that I can keep certain groups of windows together.
* As a user, I want to be able to hide a tag, making it invisible to the user, so that I can declutter my view
* As a user, I want to be able to set a background image or color for a tag, making it easy to visually identify it, so that I can easily recognize my different groups of windows.
* As a user, I want to be able to set an icon for a tag, making it easy to visually identify it, so that I can easily recognize my different groups of windows.
* As a developer, I want to be able to communicate with the rabbithole window manager via a command line interface using rhxp-cli, so that I can control the window manager and implement the desired functionality.
* As a developer, I want to be able to use the QT library to create a graphical user interface for the application, so that users can easily interact with the window manager.
* As a developer, I want to be able to use other libraries such as PyQt5 for GUI elements and subprocess for running rhxp-cli commands, so that I can easily implement the desired functionality.
* As a developer, I want to create a main class to handle all the functionality and communication with rhxp-cli, so that the code is organized and easy to maintain.
* As a developer, I want to use QT Designer to design the user interface, so that it is visually appealing and easy to use.
* As a developer, I want to focus on providing a simple and intuitive solution for managing windows and workspaces, so that users can easily switch between different setups and stay organized while working on multiple projects.

## Use Cases for Project RHXP:

* Switching Workspaces: A user wants to switch between different workspaces to access different projects without having to manually organize their windows. They open the Project RHXP menu and select the desired workspace from the list. The windows from the previously active workspace are minimized and the windows from the selected workspace are restored.

* Renaming Workspaces: A user wants to give a more meaningful name to a workspace that reflects its contents. They open the Project RHXP menu and click on the "Rename" button next to the desired workspace. A dialog box appears where the user can enter the new name and click "OK". The name of the workspace is updated in the menu and in rhxp-cli.

* Removing Workspaces: A user wants to remove a workspace they no longer need. They open the Project RHXP menu and click on the "Remove" button next to the desired workspace. A dialog box appears asking the user to confirm the deletion. If the user confirms, the workspace is removed from the menu and in rhxp-cli.

* Creating Workspaces: A user wants to create a new workspace for a new project. They open the Project RHXP menu and click on the "Create" button. A dialog box appears where the user can enter the name of the new workspace and click "OK". The new workspace is created and added to the menu and in rhxp-cli.

* Switching Tags: A user wants to switch between different tags to organize their windows. They open the Project RHXP menu and click on the desired tag. The windows associated with the previously active tag are minimized and the windows associated with the selected tag are restored.

* Renaming Tags: A user wants to give a more meaningful name to a tag that reflects its contents. They open the Project RHXP menu and click on the "Rename" button next to the desired tag. A dialog box appears where the user can enter the new name and click "OK". The name of the tag is updated in the menu and in rhxp-cli.

* Reordering Tags: A user wants to change the order of the tags within a workspace. They open the Project RHXP menu and click on the "Reorder" button next to the desired tag. A dialog box appears where the user can select the new position for the tag and click "OK". The order of the tags is updated in the menu and in rhxp-cli.

* Removing Tags: A user wants to remove a tag they no longer need. They open the Project RHXP menu and click on the "Remove" button next to the desired tag. A dialog box appears asking the user to confirm the deletion. If the user confirms, the tag is removed from the menu and in rhxp-cli.

* Moving Tags into a Global Workspace: A user wants to move a tag to a global workspace, which will be accessible from all workspaces. They open the Project RHXP menu and click on the "Move to Global" button next to the desired tag. The tag is moved to the global workspace and is now accessible from all workspaces.

* Activating Multiple Tags at Once: A user wants to have multiple groups of windows visible at the same time. They open the Project RHXP menu and hold the "ctrl" key while clicking on multiple tags. All selected tags are activated and their associated windows are restored.

* Assigning a Tag to a Specific Screen: A user wants to organize their windows according to the screen they are using. They open the Project RHXP menu and click on the "Assign to Screen" button next to the desired tag. A dialog box appears where the user can select the screen to assign the tag to and click "OK". The tag is now only accessible on the selected screen and its associated windows will only be restored on that screen.

* Moving Windows Between Tags: A user wants to change the group association of a window. They open the Project RHXP menu and click on the "Move to Tag" button next to the desired window. A dialog box appears where the user can select the new tag for the window and click "OK". The window is now associated with the selected tag.

* Saving and Loading Workspace Configurations: A user wants to easily switch between different setups. They open the Project RHXP menu and click on the "Save Configuration" button. A dialog box appears where the user can enter a name for the configuration and click "OK". Later, the user wants to load the saved configuration, they open the Project RHXP menu and click on the "Load Configuration" button, select the desired configuration from the list and click "OK".

* Keyboard Shortcuts: A user wants to navigate quickly and efficiently. They press the "Windows + 1" key to switch to the first workspace, the "Windows + 2" key to switch to the second workspace, etc. They also can press "Windows + Shift + 1" to move the current window to the first workspace, "Windows + Shift + 2" to move the current window to the second workspace, etc.

* Notification when a new window is opened: A user wants to stay organized and on top of their open windows. When a new window is opened, a notification appears giving the user the option to quickly assign it to a tag. They can click on the notification and select the desired tag from the list.

* Option to automatically assign new windows to a tag: A user wants to stay organized without having to manually assign every window. They open the Project RHXP settings and enable the option to automatically assign new windows to a specific tag. Every new window will be automatically assigned to the selected tag.

* Option to lock a tag: A user wants to keep certain groups of windows together. They open the Project RHXP menu and click on the "Lock" button next to the desired tag. The tag is now locked and no windows can be added or removed from it.

* Option to hide a tag: A user wants to declutter their view. They open the Project RHXP menu and click on the "Hide" button next to the desired tag. The tag is now hidden and invisible to the user.

* Option to set a background image or color for a tag: A user wants to easily visually identify their tags. They open the Project RHXP settings and set a background image or color for the desired tag.

* Option to set an icon for a tag: A user wants to easily visually identify their tags. They open the Project RHXP settings and set an icon for the desired tag. The icon will be displayed next to the tag name in the menu and in the tab widget, making it easy for the user to quickly identify and distinguish between different tags.