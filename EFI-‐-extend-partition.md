Source: [https://sysguides.com/dual-boot-windows-11-and-ubuntu](https://sysguides.com/dual-boot-windows-11-and-ubuntu)

TLDR:

0. Enlarge partition with partition magic, consider size ~1G

1. Enlarge

So, before you enlarge the EFI System Partition, make a backup of its contents.

Right-click on the EFI System Partition (for me, it is /dev/vda1) and click on the 'Information' option.

Take note of the UUID and write it down somewhere. You'll need this UUID later when you enlarge the FAT32 file system. If you didn't provide the same UUID when enlarging the FAT32 file system, a different UUID will be assigned

On the desktop, double-click on the terminal icon to open the terminal window.

```sh
$ lsblk -pf
NAME        FSTYPE   FSVER            LABEL        UUID
...
/dev/vda                                                                                               
├─/dev/vda1 vfat     FAT32                         2EC4-E9ED                                           
├─/dev/vda2                                                                                            
├─/dev/vda3 ntfs                                   BA2EC7192EC6CE17                                    
└─/dev/vda4 ntfs                                   60C438D2C438AC62
```

For me, the EFI System Partition is the first partition, /dev/vda1. Yours will be different. The same UUID is visible here as well.

Mount your EFI System Partition to /mnt.

```sh
$ sudo mount -v /dev/vda1 /mnt
```

reate a temporary directory for the ESP backup.

```sh
$ sudo mkdir -v /esp
```

Backup your ESP files to the newly created directory.

```sh
$ sudo rsync -av /mnt/ /esp/
```
Unmount your EFI System Partition from /mnt.

```sh
$ sudo umount -v /mnt
```

Return to the GParted GUI manager.

Right-click on the EFI System Partition (for me, it is /dev/vda1) and click on the 'Resize/Move' option.

Change the 'New size' value to 1024 and press [Enter].

Then, press the 'Resize/Move' button and finally press the 'Apply' button to start the resizing process.
Return to the GParted GUI manager.


Now, go back to the terminal window.

Re-format the ESP (for me, it is /dev/vda1) using the FAT32 file system. Use the same UUID that you wrote down earlier. For me, the UUID is '2EC4-E9ED'. Replace the UUID with your own. You also need to remove the dash (-) from the UUID.

```sh
$ sudo mkfs.fat -F 32 -i 2EC4E9ED /dev/vda1
```

Mount your newly formatted EFI System Partition to /mnt.

```sh
$ sudo mount -v /dev/vda1 /mnt
```
Restore your previous backup from the /esp directory to the /mnt directory.

```sh
$ sudo rsync -av /esp/ /mnt/
```
Un mount your EFI System Partition from /mnt.

```sh
$ sudo umount -v /mnt
```

Return to the GParted GUI manager again.

Click the GParted Menu, then Refresh Devices. You should now see a properly enlarged EFI System Partition of 1 GiB, with enough free space to accommodate multiple Linux operating systems.