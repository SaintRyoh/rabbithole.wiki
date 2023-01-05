# Overview

![rabbitholediagram drawio](https://user-images.githubusercontent.com/14931827/208043639-2de010a1-7edf-408f-ad88-e09226cbdc91.png)

# Background
Post lockdown I found myself working from multiple locations with my laptop: from home and from cafes. While at Home I had two external monitors that I could hook up to my laptop, but when traveling, I naturally only had my laptop screen. If I began a project at home, then decided I needed a change of scenery I'd have to prepare myself to restore all my windows into a mobile workflow. Likewise once I returned home and reconnected my external monitors I'd have to reposition everything back into a workflow that worked for me. This process was very tedious, and added to it was that I'm sometimes working on multiple things asynchronously and projects might get mixed up. 

I needed a way to pack up and work from anywhere without the cost of interrupting my workflow. So I came up with this project. It combines concepts from multiple window managers like Xmonad and AwesomeWM into one solution that will keep you organized while moving between docked and mobile setups.

Like AwesomeWM there's still the concept of "tags" to group together windows into a user-defined layout. But these tags are now distributed across all usable screens into an Xmonad-like workspace to keep you organized between screen configurations. Finally, you're able to have many of these workspaces that you can switch based on the task. It's like if Xmonad workspaces were nested into MATE workspaces.

# Existing solutions
On Windows, when connecting additional monitors, your desktop is stretched across the new monitors effectively creating one big desktop. Likewise, when disconnecting monitors your desktop shrinks and the windows from the disconnected monitor will merge into one of the primary screens. When reconnecting monitors the desktop is stretched again, and the user will have to manually move his applications to the new screen.

On the latest version of macOS, virtual desktops are called "Spaces." Spaces allow you to create multiple virtual desktops and switch between them easily. You can use Spaces to organize your work by grouping related windows together on a single virtual desktop, or by separating work and personal windows onto different virtual desktops.

## macOS
On the latest version of macOS, virtual desktops are called "Spaces." Spaces allow you to create multiple virtual desktops and switch between them easily. You can use Spaces to organize your work by grouping related windows together on a single virtual desktop, or by separating work and personal windows onto different virtual desktops.

On macOS, you can use multiple monitors with Spaces to create a more immersive and organized computing experience. When using multiple monitors with Spaces, each monitor can display a different Space, or you can span a single Space across multiple monitors.

Once your monitors are set up, you can use the Mission Control preferences to specify how you want your Spaces to be displayed on the monitors. You can choose to have each monitor display a different Space, or you can span a single Space across all of your monitors.

# Design Elements (proposed solution)
(Here we start explaining the overall design of the workspaces)

## What are workspaces
(Here we descibe the overarching idea of a workspace/global workspace)

## How are tags leveraged
Existing Solutions
Alternative Solutions

# Looking Ahead (milestones
(what features are not in this release but are planned)
(how do tags link to workspaces etc etc)

# Open Questions