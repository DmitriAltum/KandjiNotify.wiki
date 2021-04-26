# KandjiNotify by Dmitri Altum

Created on 4/23/2021 - The purpose of these scripts & LaunchDaemon is to monitor a file path and alert the end-user of a device when Kandji is done with enrollment actions on their device.

v1.0 - Original

v1.1 - Added LaunchDaemon pre-install script to account for already enrolled devices.


## Details

There are 4 pieces to this workflow, an Alert script, and a LaunchDaemon, each with a post-install script of its own. The LaunchDaemon watches for modification of the specified file path in order to then call the Alert script and notify the end-user. It is important to note that Kandji downloads & installs auto-apps in alphanumeric order, however, any application that begins with a lowercase letter comes _**after**_ those that start with an uppercase letter. For example, iTerm2 downloads after Zoom. 

## File Links:
User Alert script - https://github.com/DmitriAltum/KandjiNotify/blob/main/kandjinotify.sh

User Alert post-install script - https://github.com/DmitriAltum/KandjiNotify/blob/main/ScriptPostInstall

LaunchDaemon pre-install script - https://github.com/DmitriAltum/KandjiNotify/blob/main/LaunchDaemonPreInstall

LaunchDaemon - https://github.com/DmitriAltum/KandjiNotify/blob/main/com.dmitri.KandjiNotify.plist

LaunchDaemon post-install script - https://github.com/DmitriAltum/KandjiNotify/blob/main/LaunchDaemonPostInstall

## Instructions for setting workflow up in Kandji

1. Zip the [kandjinotify.sh](https://github.com/DmitriAltum/KandjiNotify/blob/main/kandjinotify.sh) file and upload it into Kandji as a Custom App. Set the unzip location to `/tmp/` and add the [post-install script](https://github.com/DmitriAltum/KandjiNotify/blob/main/ScriptPostInstall).

![](https://drive.google.com/file/d/1CyZzqkX_b85vtoBgUtSm1h634qKlcYco/view?usp=sharing)

2. Zip the [com.dmitri.KandjiNotify.plist](https://github.com/DmitriAltum/KandjiNotify/blob/main/com.dmitri.KandjiNotify.plist) file and upload it into Kandji as a Custom App. Set the unzip location to `/tmp/` and add both the [pre-install script](https://github.com/DmitriAltum/KandjiNotify/blob/main/LaunchDaemonPreInstall) and [post-install script](https://github.com/DmitriAltum/KandjiNotify/blob/main/LaunchDaemonPostInstall).

**Please note that you can freely change the names, however, you will also need to modify the scripts to account for the new names.**

## Workflow logic

The notification script makes use of the built-in Kandji Agent `Alert` function to inform users when the last auto-app has been installed. You can adjust what the alert says in the `kandjinotify.sh` file. After alerting the user, the script self-destructs in order to prevent additional alerts from being created anytime that auto-app is modified.

The pre-install script for the LaunchDaemon checks for the existence of the specified auto app. If it exists then the kandjinotify.sh script is deleted as it is assumed the machine is an already enrolled user and not a new enrollment. The LaunchDaemon (com.dmitri.KandjiNotify.plist) takes advantage of the `WatchPaths` functionality to watch for modifications to a set path. You will want to edit this file to make it watch for the last auto-app that will be installed by Kandji.