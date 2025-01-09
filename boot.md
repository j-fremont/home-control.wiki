

MBR = Master Boot Record
First 512 bytes 
Sur Raspberry.

Dans /boot.
+ bootcode.bin
+ *.elf (Executable and Linkable Format)

```
readelf start.elf
```

+ Swicth on.
+ 1st stage = firmware in SoC.
+ 2nd stage = bootcode.bin lance start.elf ou un autre bootloader

Firmware = very first program executed
+ BIOS = Basic Input Output System.
 + Stored in flash memory.
 + Run bootcode from MBR.
+ UEFI = 
 + Can read partition table, GPT GNU Partition Table (fs FAT)
 + Don't run MBR.
 + NVRAM

Bootloader = load the kernel
GRUB
+ Load kernel
+ initramfs
+ dans la partition /boot

start.elf lance le kernel, se base sur les .dtb

# Device tree





# Démarrage

## Monter un disque

Dans /etc/fstab

## Lancer un programme

Dans /etc/init.d

```
sudo touch /etc/init.d/MyProg
sudo chmod +x /etc/init.d/MyProg
```

Dans /etc/init.d/MyProg

```
#!/bin/bash
/home/.../MyProg &
```

# Sources
