# v2.3
- Added the "RA_Combination_keys" function, which can use L1 or R1 as the combination function of A+B or A+Y
- Added the "Theme_Manager" function to support the installation of custom themes
- Merge all H700 modification files
- Updated the default GB bezel file
- Modified the default display achievement settings of Retroarch
- Modify "Switch_font_size" functionality to fit custom themes
- Fixed the problem that the "RA hotkey" setting function disappeared
- Fixed the problem that the "RA_TurboKey" cancellation setting was invalid
- Fixed the problem of the "Arcade_Core_AUTO" function
- Fixed the transition effect of the music playback animation
- Fixed some bootlogo image problems
- Fixed the problem in the RA startup script
- Fixed other issues in APPS script

# v2.2
- Added first boot quick setup function
- Add more bootlogo
- Modify the music player animation effect
- Retroarch advanced menu mode is enabled by default
- Fix bug in startup script

# v2.1
- Added "Mirr._with_CLD_Lid" function (only supports 35xxSP)
- Added "Real_Time_Game_Guide" function
--Only supports Retroarch and strategy files in .txt or .epub format
--Place the Guide file in the directory where the corresponding game is located, and the file name must be the same as the corresponding game rom.
--After entering the game, press L2+R2, and then press the cross key ↓ to automatically display the corresponding guide content. Press the M key to return to the game.
- Added support for Japanese language in magic modification function
- Added APPS function name to automatically follow the system language switching function (only supports Chinese, English, and Japanese)
- Added "Backup_&_Restore_TF1_Save", giving priority to backing up to TF2: /anbernic/backup/savegame.dat
-Added "Switch_font_size" function (some text will go out of bounds under large fonts)
- Added the function of checking the remaining space of the magic modification upgrade package
- Modified "Quick_shutdown" to Standby & Shutdown Settings, adding support for screen timeout and cover closing (35xxSP) settings
- Modify "Show_info" to "Show_MOD_info" to display more content and allow manual control
- Fixed the problem of black screen in history after upgrading the upgrade package
- Fixed errors in some function scripts

# v2.0
- Upgrade to v2.0
- New "APPS" feature script interaction mode
- Add screen timeout action setting function
- Add "RA TurboKey" setting function
- Modify the "Quick shutdown, bezel, shader, arcade core auto" function to be ON by default
- Modify RA: "Increment Save State Index Automatically" to be disabled by default
- Modify some script content
- Fix errors in some feature scripts

# v1.6 - fix
- Fixed the problem of e-book crash after installation of upgrade package

# v1.6
- Add default L2 key as activation shortcut for continuous sending
- Add "Show Info" function to view system version and other information
- Add "Move APPS" feature
- Modify the "Random" function to support all games, collections, history and individual simulators
- Modify the "Random-bootlogo" to automatically restore the default startup logo when it is closed
- Modify the installation program and streamline the installation package volume
- Modify, complete, and merge partial masks
- Modify the sound effects of the default theme
- Fix mask display issue during HDMI output
- Other minor adjustments

# v1.5
- Adapt to the new stock os
- Modify the Bezels-AUTO function script
- Fixed issues in update script

# v1.4
- Add "Random Rom" function
- Add "Random Logo" function
- Add prboom core
- Add vibration prompt for "Quick Shutdown"
- Prioritize using tf2 to save files when modifying Backup and Restore functions
- Modify the default settings for bezels and shader to MANUAL
- Modify SSH and NTP installation scripts
- Remove duplicate settings from SSH installation files

# v1.3 - fix1
- Fix the issue of game crashes in the previous version of Retroarch
- Fix the issue with activating the soft keyboard in DOS simulator L2

# v1.3
- Add NTP online automatic synchronization function for date, time, and time zone
- Add SSH and NTP switch functions (Default Off)
- Add automatic recovery function for damaged retroarch.cfg file
- Add ppsspp Cheats file
- Fix the issue of some RA cores being unable to access files in real-time
- Fix partition display error issue after automatic expansion
- Fix the default bezel files to reduce brightness
- Fix upgrade the program to be suitable for both new and old versions of the system to be used simultaneously
- Fix n64 settings to improve simulation performance
- Upgrades can also be performed under the same version (equivalent to reinstallation)

# v1.2
- Add ssh feature: root/root
- Add mpv playback function (No executable method has been provided yet)
- Add APPS script prompt function
- Modify the automatic expansion partition script

# v1.1
- Add power led control function
- Add backup and restore system data function
- RG35xxH adds change RA hotkey function
- Update some feature icons
- Fix installation errors in the previous version
- Fix the issue of "Quick shutdown"
