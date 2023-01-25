## Overview:
rhxp-cli is a command line interface for the rabbithole window manager. It allows users to control and manipulate the window manager through a command line interface, making it easy to automate tasks and customize the window manager to fit their needs.

## Objectives:

Provide an easy-to-use command line interface for controlling the rabbithole window manager
Allow users to create, rename, remove and switch workspaces
Allow users to create, rename, reorder, remove and switch tags
Allow users to move tags into a global workspace
Allow users to move clients between tags
Allow users to assign tags to specific screens
Allow users to activate multiple tags at once
Allow users to save and load their workspace configurations
## Commands:

create-workspace <name> : Create a new workspace with the specified name
rename-workspace <old_name> <new_name> : Rename the specified workspace
remove-workspace <name> : Remove the specified workspace
switch-workspace <name> : Switch to the specified workspace
create-tag <name> : Create a new tag with the specified name
rename-tag <old_name> <new_name> : Rename the specified tag
reorder-tag <name> <index> : Reorder the specified tag to the specified index
remove-tag <name> : Remove the specified tag
move-tag-global <name> : Move the specified tag to the global workspace
move-client-tag <client_id> <tag_name> : Move the specified client to the specified tag
assign-tag-screen <tag_name> <screen_id> : Assign the specified tag to the specified screen
activate-tag <tag_name1> <tag_name2> ... : Activate the specified tags
save-config <name> : Save the current workspace configuration with the specified name
load-config <name> : Load the specified workspace configuration
## Implementation:
rhxp-cli will be implemented in Python and will make use of the subprocess library to run the relevant commands for the rabbithole window manager. A main class will be created to handle all the functionality and provide a simple and easy-to-use interface for the commands. The class will have methods for each command, which will use the subprocess library to run the relevant commands.

## Testing:
Testing of rhxp-cli will include functional testing of the commands to ensure they are working as expected and integration testing to ensure that the commands are working properly with the rabbithole window manager.

## MAN PAGE
`NAME`
`rhxp-cli - Command line interface for controlling the rabbithole window manager`

`SYNOPSIS`
`rhxp-cli [command] [options]`

`DESCRIPTION`
`rhxp-cli is a command line interface for the rabbithole window manager. It allows users to control and manipulate the window manager through a command line interface, making it easy to automate tasks and customize the window manager to fit their needs.`

`COMMANDS`
`create-workspace <name>`
`Create a new workspace with the specified name.`

`rename-workspace <old_name> <new_name>`
    `Rename the specified workspace.`

`remove-workspace <name>`
    `Remove the specified workspace.`

`switch-workspace <name>`
    `Switch to the specified workspace.`

`create-tag <name>`
    `Create a new tag with the specified name.`

`rename-tag <old_name> <new_name>`
    `Rename the specified tag.`

`reorder-tag <name> <index>`
    `Reorder the specified tag to the specified index.`

`remove-tag <name>`
    `Remove the specified tag.`

`move-tag-global <name>`
    `Move the specified tag to the global workspace.`

`move-client-tag <client_id> <tag_name>`
    `Move the specified client to the specified tag.`

`assign-tag-screen <tag_name> <screen_id>`
    `Assign the specified tag to the specified screen.`

`activate-tag <tag_name1> <tag_name2> ...`
    `Activate the specified tags.`

`save-config <name>`
    `Save the current workspace configuration with the specified name.`

`load-config <name>`
    `Load the specified workspace configuration.`
`EXAMPLES`
`Create a new workspace named "Project A":`
`$ rhxp-cli create-workspace "Project A"`

`Rename the workspace "Project A" to "Project B":`
`$ rhxp-cli rename-workspace "Project A" "Project B"`

`Remove the workspace "Project B":`
`$ rhxp-cli remove-workspace "Project B"`

`Switch to the workspace "Project C":`
`$ rhxp-cli switch-workspace "Project C"`

`Create a new tag named "Development":`
`$ rhxp-cli create-tag "Development"`

`Rename the tag "Development" to "Coding":`
`$ rhxp-cli rename-tag "Development" "Coding"`

`Reorder the tag "Coding" to the first position:`
`$ rhxp-cli reorder-tag "Coding" 1`

`Remove the tag "Coding":`
`$ rhxp-cli remove-tag "Coding"`

`Move the tag "Design" to the global workspace:`
`$ rhxp-cli move-tag-global "Design"`

`Move the client with id 1 to the tag "Research":`
`$ rhxp-cli move-client-tag 1 "Research"`

`Assign the tag "Writing" to the second screen:`
`$ rhxp-cli assign-tag-screen "Writing" 2`

`Activate the tags "Research " and "Writing" at once:`
`$ rhxp-cli activate-tag "Research" "Writing"`

`Save the current workspace configuration as "Work Setup":`
`$ rhxp-cli save-config "Work Setup"`

`Load the workspace configuration "Home Setup":`
`$ rhxp-cli load-config "Home Setup"`