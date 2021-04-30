# Introduction
I was always annoyed that I could not pre-configure my Raspberry Pi images. I don't mean the individual packages but the specific Pi configurations. I know you can setup SSH and wifi, but I needed more. This image creation script does just that. It is the original Raspbian image creation script with a minor tweak. It will run a script after the first boot is complete and perform anything you need.

## How To
After you put you image on the SD card, drop a shell script name *`firstrun.sh`* on the Boot partition. Do this at the same time as you add the `ssh` and `wpa_supplicant.conf` files. When the Raspberry Pi start for the first time, the `firstrun.sh` script will be run.

## Example
The following example will change the password for the pi user and change the hostname. 

    #!/bin/sh
    echo "pi:raspi" | chpasswd
    echo "rpi3" > /etc/hostname

## Technical Details
A new service is created /etc/systemd/system/startup-script.service that looks for the `firstrun.sh` file on the boot partition. If found, it runs the file, then deletes the files and then reboots.

