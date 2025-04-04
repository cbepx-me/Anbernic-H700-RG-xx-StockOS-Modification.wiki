# `APPS` Functions

Description
* `APPS` is located within the `APP Center` group
* `APPS` folder is located in the `Roms` folder of the TF1 and TF ROMS partitions
* `APPS` folder supports running shell scripts, which can add additional features to the system

Functional Description
***
## SAMBA Temporary Server

### Overview
This script automates the setup and management of a temporary Samba file-sharing server on Linux-based devices. It dynamically displays the device’s IP address and login credentials on-screen, allowing users to connect via Samba. The service can be controlled using physical input devices (e.g., buttons or controllers).

### Usage Instructions
1. Running the Script
Go to 'APP Center', find 'APPS', and run the ‘Temporary_SAMBA_Server’
Display an image with the IP overlay using mpv.

2. On-Screen Display
A full-screen image will show:
IP address for Samba access.
Default credentials: User: root, Password: root.

3. Controlling the Service
To Exit:
Press the configured function key (M/F).

***

## SSH Temporary Server

### What It Does
This script sets up a temporary SSH server on your device, displays the IP address and login details on-screen, and lets you control the service using physical inputs (e.g., buttons).

### How to Use
1.Run the Script:
Go to 'APP Center', find 'APPS', and run the 'Temporary_SSH_Server'.
Start SSH if inactive.

2.Show a full-screen image with the device’s IP, port (22), and credentials (User: root, Pass: root).

3.Connect via SSH:
Use the displayed IP and port to access your device:
ssh root@[IP_ADDRESS]

4.Exit the Service:
Press the configured function key (M/F button).

The script stops SSH (if global.ssh=0 is set) and closes the display.

### Notes
Security: Change the default password (root) using passwd.

***