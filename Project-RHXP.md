# Project RHXP Design Document

## Overview:
Project RHXP is a graphical user interface (GUI) for the rabbithole window manager, which allows users to easily switch between workspaces and organize their windows. The application will communicate with the window manager via a command line interface (rhxp-cli) and will be written in Python using the QT library.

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
