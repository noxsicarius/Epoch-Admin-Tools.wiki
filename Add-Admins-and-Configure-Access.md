1. Get the [PID](http://i48.tinypic.com/2isxjkz.png) of the admin.
1. Pick what access you want your admin to have - Admin or Moderator (Mod). You can view/edit commands and access in **admintools/AdminToolsMain.sqf**.
1. Place the PID in the chosen section of your **admintools/AdminList.sqf**.
1. To disable access to certain commands for Admins (including yourself) or Mods, simply comment out the command you want to disable by placing // at the beginning of the line.

> Important: Take note of how the array's commas are used in the AdminList.sqf. The last string in the array should not have a comma. Noncompliance will cause the Admin Menu to break.