# `APPS`

## Description
* `APPS` is located within the `RA Game` group
* `APPS` folder is located in the `Roms` folder of the TF1 and TF ROMS partitions
* `APPS` folder supports running shell scripts, which can add additional features to the system

## Usage

### 1. Arcade_Core_AUTO
#### Description
Arcade game core automatic testing function, at present, only arcade games are supported. If the current set core fails to run the game, it will automatically test whether other cores can run. Successful runs will be recorded, and the next time the game fails, the record will be automatically read and the successful core will be used to run the game
#### Usage
* Arcade_Core_AUTO-ON - Enable automatic testing
* Arcade_Core_AUTO-OFF - Disable automatic testing

### 2. Backup_System_Data & Restore_System_Data
#### Description
Important data files for backup and recovery of the system, content included:
* Retroarch related settings file (retroarch.cfg)
* Drastic related settings file
* ppsspp related settings file
* Retroarch Original settings file
* Retroarch button mapping custom file
* Front end settings file
* Favorites and History Files
* Wifi settings file

Backup files:
* The `anbernic/backup/system.dat` file located in ROMS partition of TF1