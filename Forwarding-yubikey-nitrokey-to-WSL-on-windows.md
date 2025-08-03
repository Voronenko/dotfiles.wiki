## Theory

[Connect USB devices to WSL, by microsoft](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)

Note, that you should have wsl session active first.

## Tooling 

[https://github.com/dorssel/usbipd-win](https://github.com/dorssel/usbipd-win)

## Detecting VID:PID 

In powershell - detect VID:PID of your device

```ps
PS C:\Users\avisb> usbipd.exe list
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
3-3    20a0:42b2  Microsoft Usbccid Smartcard Reader (WUDF), USB Input Device   Not shared
```

## Connect device to WSL

```ps
usbipd attach --wsl -a --hardware-id 20a0:42b2
```

If you have changed port since last time, you might be asked to share bus first

```ps
usbipd attach --wsl -a --hardware-id 20a0:42b2
usbipd: info: Device with hardware-id '20a0:42b2' found at busid '3-3'.
usbipd: error: Device is not shared; run 'usbipd bind --busid 3-3' as administrator first.
```
so you have to bind bus per instructions. Successful scenario looks like below

```ps
usbipd attach --wsl -a --hardware-id 20a0:42b2
usbipd: info: Device with hardware-id '20a0:42b2' found at busid '3-3'.
usbipd: info: Using WSL distribution 'Ubuntu' to attach; the device will be available in all WSL 2 distributions.
usbipd: info: Using IP address 172.28.192.1 to reach the host.
usbipd: info: Starting endless attach loop; press Ctrl+C to quit.
WSL Attached
```

If you have error about vhci_hcd can't be initialized, ensure that it works with manual mod probing. If yes, add this module for automatic activation

```sh
sudo modprobe vhci_hcd
```

Validate in linux with `lsusb`

```sh
 lsusb
Bus 001 Device 002: ID 20a0:42b2 Clay Logic Nitrokey 3
```

Check also  [First steps for Yubikey / Nitrokey](https://github.com/Voronenko/dotfiles/wiki/First-steps-for-yubikey---nitrokey) if you are doing that for the first time