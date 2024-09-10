# Enabling FIDO support

**Note:** These steps are only necessary if your udev version is lower than 244 or your Linux distribution does not include the updated udev rules. If you do not know your udev version, you can check by running the following command in Terminal:

```sh
sudo udevadm --version
```

**If your udev version is lower than 244, to set up your Linux system:**

1. Verify that libu2f-udev (or equivalent for your distribution) is installed on your system.
    - On Debian and its derivatives (Ubuntu, Linux Mint, etc.), check whether libu2f-udev is installed by running the following command in Terminal:  

```sh        
dpkg -s libu2f-udev
```
        
Install (if not already installed) by running the following command in Terminal:  

```sh        
sudo apt install libu2f-udev
```
        
2. Go to [https://github.com/Yubico/libfido2/blob/main/udev/70-u2f.rules](https://github.com/Yubico/libfido2/blob/main/udev/70-u2f.rules) and download or create a copy of the file named **70-u2f.rules** into the Linux directory: **/etc/udev/rules.d/**. If this file is already there, ensure that the content looks like the one provided on github.com/Yubico (link above). 
    - Note: If your version of UDEV is lower than 188, use the rules at [https://github.com/Yubico/libu2f-host/blob/6408e222adf4260c164d833667094d1ee18de542/70-old-u2f.rules](https://github.com/Yubico/libu2f-host/blob/6408e222adf4260c164d833667094d1ee18de542/70-old-u2f.rules)  instead. If you do not know your udev version, you can check by running the following command in Terminal:  
        
        sudo udevadm --version
        
3. Save your file, and then reboot your system.


Same for nitrokey:

### Setting up The udev Rules[#](https://docs.nitrokey.com/software/nitropy/linux/udev#setting-up-the-udev-rules "Permalink to this heading")

To be able to access your devices without root privileges, nitropy requires the Nitrokey udev rules. If they are not shipped with your distribution, you can install the rules manually:

```sh
wget https://raw.githubusercontent.com/Nitrokey/nitrokey-udev-rules/main/41-nitrokey.rules
sudo mv 41-nitrokey.rules /etc/udev/rules.d/
```


The legacy rules are also shipped with [libnitrokey](https://github.com/Nitrokey/libnitrokey).

You most likely want to change the owner and the permissions of this file:

```sh
sudo chown root:root /etc/udev/rules.d/41-nitrokey.rules
sudo chmod 644 /etc/udev/rules.d/41-nitrokey.rules
```


After installing the rules, you need to reload them:

```sh
sudo udevadm control --reload-rules && sudo udevadm trigger
```

If you still cannot access your device, try again after rebooting your system. If you encouter issues, look at this [github comment](https://github.com/Nitrokey/pynitrokey/issues/167#issuecomment-1024921046) for some debugging hints.